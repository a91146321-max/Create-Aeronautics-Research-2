# 01. Create 회전 동력 시스템

**상태:** 기초 메모만 존재. 정확한 버전 소스 재검증 및 계산 경로 조사 필요.

## 과거 조사에서 언급된 내용
이전 대화에서는 Create 6.0.10 계열의 `RotationPropagator.java`, `TorquePropagator.java`, `KineticBlockEntity.java`를 확인했다고 보고했습니다. 다만 현재 저장소에 남기는 이 요약은 과거 분석 결과의 재검증을 대체하지 않습니다.

- 회전 전달은 장치 간 연결 가능성, 회전 속도 배율, 방향 충돌, 속도 제한 및 네트워크 재구성과 관련된 로직을 포함한다고 설명된 바 있습니다.
- 작은 톱니바퀴끼리의 속도 배율, 큰 톱니바퀴와 작은 톱니바퀴 사이의 속도 배율이 과거 답변에서 제시된 바 있으나, 배치 방향 및 정확한 버전별 조건을 포함해 원본 코드로 다시 확인해야 합니다.
- `KineticBlockEntity`에는 speed, stress, capacity, overStressed 등의 상태가 관여한다고 과거 분석에서 언급했습니다. 실제 스트레스 계산·전파·과부하 처리 경로는 다시 추적해야 합니다.

## 다음 조사
1. Create 6.0.10의 실제 소스 태그/커밋 확정
2. `RotationPropagator`의 연결 판정과 속도 배율 전체 분기 분석
3. 동력 네트워크 구성 및 분리 경로 분석
4. Stress / Capacity / overstress 계산과 적용 흐름 분석
5. 장치별 부하가 네트워크에 반영되는 방식 조사
6. Aeronautics 물리 구조물 안팎에서 동력망이 어떻게 동작하는지 대조

## 주의
기어 배율 등 숫자 규칙은 정확한 배치와 구현 조건을 확인하기 전 최종 사실로 사용하지 않습니다.


## 2026-12-08 심화 조사: 회전 속도 전달과 Stress 네트워크의 실제 분리

### 조사 기준
Create 공식 저장소의 `mc1.21.1-6.0.10` 태그 소스를 기준으로 `RotationPropagator`, `KineticBlockEntity`, `KineticNetwork`, `TorquePropagator`, `api.stress.BlockStressValues`를 대조했다.

### 1. 회전 속도 전달과 Stress 계산은 별개의 처리다
- `RotationPropagator`는 인접한 `KineticBlockEntity`를 탐색하고, 연결 조건 및 연결 종류에 따른 속도 배율을 계산한다.
- `getRotationSpeedModifier`는 축 연결, 체인 구동, 큰 톱니바퀴끼리의 맞물림, 큰 톱니바퀴-작은 톱니바퀴, 작은 톱니바퀴끼리의 연결 등을 판정한다.
- `getConveyedSpeed`는 전달 배율을 원본의 이론 속도(`getTheoreticalSpeed()`)에 곱해 전달 속도를 계산한다. 회전 속도 전달은 네트워크의 총 Stress를 단순 분배하는 방식이 아니다.
- `TorquePropagator`는 회전 배율을 계산하는 클래스가 아니다. 월드(LevelAccessor)별 `KineticNetwork` 맵을 보관하고, KineticBlockEntity가 가진 네트워크 ID에 해당하는 네트워크 객체를 찾아 주는 역할이 핵심이다.

### 2. Stress와 Capacity의 속도 의존 계산
- `KineticBlockEntity.calculateStressApplied()`는 블록의 기본 Stress Impact 값을 읽는다. `calculateAddedStressCapacity()`는 블록의 기본 Stress Capacity 값을 읽는다.
- `KineticNetwork.getActualStressOf(be)`는 등록된 기본 Stress Impact에 `abs(be.getTheoreticalSpeed())`를 곱한다.
- `KineticNetwork.getActualCapacityOf(be)`는 등록된 기본 Stress Capacity에 `abs(be.getGeneratedSpeed())`를 곱한다.
- 따라서 네트워크의 총 Stress는 구성 장치별 기본 부하 × 해당 장치의 이론 RPM 절댓값을 합산하고, 총 Capacity는 동력원별 기본 용량 × 생성 RPM 절댓값을 합산한다. 미로드 상태 구성원의 저장된 합계도 별도 누적값으로 포함된다.
- `KineticBlockEntity.updateFromNetwork`는 `maxStress < currentStress`이고 Stress Impact 기능이 켜져 있으면 `overStressed=true`로 만든다.
- `KineticBlockEntity.getSpeed()`는 과부하 상태이면 0을 반환한다. 다만 `getTheoreticalSpeed()`는 저장된 speed 값을 그대로 반환하므로, 내부 계산과 실제 장치 작동 속도 표시를 구분해야 한다.

### 3. 네트워크 합산과 업데이트
- `KineticNetwork`는 동력원(`sources`)과 부하 구성원(`members`)을 별도 맵으로 관리한다.
- 구성원이 추가/제거되거나 각 구성원의 Stress/Capacity 값이 바뀌면 네트워크 합계를 갱신하고, 값이 변하면 구성원들에게 결과를 동기화한다.
- `KineticBlockEntity.tick()`은 서버 측에서 속도 갱신이 필요할 때 `attachKinetics()`를 호출하고, 네트워크가 dirty 상태이면 `updateNetwork()`를 실행한다.
- `TorquePropagator.networks`의 자료구조는 `Map<LevelAccessor, Map<Long, KineticNetwork>>`다. 즉 네트워크 저장 공간은 LevelAccessor를 키로 분리하고, 각 공간 안에서 네트워크 ID를 사용한다.

### 4. 이번 단계의 핵심 결론
- 회전 전달망(어떤 장치가 누구에게 몇 RPM을 전달하는가)과 Stress 네트워크(총 부하와 총 용량을 어떻게 합산하는가)는 서로 연결되어 있지만 다른 처리다.
- Stress는 단순히 장치 개수를 세는 값이 아니다. 장치별 기본 Impact/Capacity에 RPM 절댓값을 곱해 합산한다.
- 과부하는 네트워크 총 Stress가 총 Capacity보다 클 때 발생하고, 그 네트워크 구성원의 `getSpeed()`는 0이 된다.
- TorquePropagator가 LevelAccessor별 네트워크 맵을 사용한다는 사실만으로 Aeronautics의 두 물리 엔티티가 반드시 동력을 공유하지 못한다고 단정할 수는 없다. 핵심은 두 구조물이 실제로 동일한 LevelAccessor 인스턴스에서 Create의 회전 이웃 탐색을 수행하는지, SubLevel에서 이웃 조회와 네트워크 생성이 어떻게 연결되는지다. 이 부분은 Sable 2.0.6과 Aeronautics 1.3.3의 실행 경로를 추가 확인해야 한다.

### 미확인 / 후속 조사
1. Aeronautics 물리 구조물의 SubLevel이 Create KineticBlockEntity에 전달되는 실제 LevelAccessor 인스턴스와 수명 주기.
2. 서로 다른 SubLevel 간 `RotationPropagator.getConnectedNeighbours`가 이웃 블록을 조회할 수 있는지.
3. 물리 구조물의 이동/회전 후 KineticBlockEntity의 네트워크가 재구성되는 시점과 `wasMoved` 처리.
4. 서로 다른 물리 엔티티 간 동력 공유 가능 여부를 소스 호출 경로와 GameTest로 판정.

### 관련 소스
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/kinetics/RotationPropagator.java
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/kinetics/KineticNetwork.java
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/kinetics/TorquePropagator.java
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/kinetics/base/KineticBlockEntity.java
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/api/stress/BlockStressValues.java


## Create 6.0.10 일반 Contraption 내부와 회전 동력망의 구분

**조사 기준:** Minecraft 1.21.1 / Create 6.0.10, 소스 커밋 `ac0c444d9828da3453ae8cc65338e8de063286fb`.

- 일반 Create Contraption은 `Contraption.blocks`에 로컬 좌표별 `StructureBlockInfo`를 보관한다. 조립 때 원래 월드 위치의 BlockEntity를 제거하고 블록을 공기로 바꾼다. 각 구조물 블록의 NBT는 구조물 데이터에 보존된다.
- `ContraptionWorld`는 Contraption 블록 맵을 조회해 `getBlockState`를 제공하는 래퍼다. 구조물에 포함된 블록 상태를 제공하지만, 이것을 실제 월드에 배치된 모든 BlockEntity가 평상시처럼 존재하고 틱하는 별도 Level로 간주하면 안 된다.
- 일반 회전 동력망은 `KineticBlockEntity.attachKinetics()` → `RotationPropagator.handleAdded(level, pos, this)`를 통해 Level과 BlockPos 주변의 실제 KineticBlockEntity를 탐색한다. 동력 전파는 인접 BE, 축/기어 연결, 사용자 정의 연결 조건을 기준으로 이뤄진다.
- 따라서 일반 Contraption 안에 캡처된 기어·축의 외형이 있다고 해서 그 기어들이 원래 월드의 KineticBlockEntity처럼 자동으로 하나의 동력망을 구성한다고 결론 내릴 수 없다. 이동 중 특수 기능은 `MovementBehaviour`, 특수 BlockEntity 변환/이동 처리 등 별도 구현을 확인해야 한다.
- 반대로 구조물이 분해되어 블록과 BlockEntity가 월드에 복원되면, 복원된 BE의 `initialize`/틱/동력 재부착 경로가 다시 작동할 수 있다. 구체적 재연결 시점은 장치별 구현과 월드 갱신 순서에 달려 있다.

### 실용적 구분
- **회전 구조물의 기계적 움직임:** Contraption 엔티티가 회전 각도/위치를 갱신한다.
- **구조물에 실린 Actor의 작동:** AbstractContraptionEntity가 MovementBehaviour 콜백을 호출한다.
- **Create 회전 동력 전달:** 실제 KineticBlockEntity들이 RotationPropagator를 통해 네트워크를 구성한다.
이 세 가지는 서로 다른 기능 층이며 하나가 작동한다고 나머지 둘도 작동한다고 가정하지 않는다.

### 관련 소스
- `Contraption.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/Contraption.java
- `ContraptionWorld.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/ContraptionWorld.java
- `KineticBlockEntity.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/kinetics/base/KineticBlockEntity.java
- `RotationPropagator.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/kinetics/RotationPropagator.java
