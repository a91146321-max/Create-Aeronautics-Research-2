# 04. Aeronautics 물리 구조와 상호작용

**상태:** 과거 조사 요약 및 재검증 대기.

## 물리 조립기
과거 대화에서는 Physics Assembler(한국어 명칭 기록: 물리 조립기)가 접착제로 연결된 블록 구조를 물리 구조물로 전환하고, 성공 시 Sable의 SubLevel에 구조물을 배치한다고 설명했습니다.

이전 답변에서는 플레이어가 물리 조립기를 사용하는 동안 조립 동작을 진행한다고 정정한 바 있습니다. 과거의 "레버를 당겨 조립" 설명은 부정확할 수 있으므로, 1.3.3 소스 코드로 실제 입력 동작을 재확인해야 합니다.

## 과거 코드에서 언급된 물리 요소
- SubLevel
- RigidBodyHandle
- MassData
- PhysicsPipeline
- FreeConstraintHandle

이 요소들이 Aeronautics 1.3.3에서 어떻게 생성·갱신·해제되는지 호출 경로를 확인해야 합니다.

## 미해결 핵심 질문
1. 두 물리 엔티티가 Create 회전 동력망을 공유할 수 있는가?
2. 물리 구조물 안쪽의 Create 기계 장치는 일반 월드와 같은 방식으로 동작하는가?
3. 물리 구조물 안쪽과 바깥쪽의 동력 전달은 가능한가?
4. 물리 구조물 경계를 넘어 피스톤이 블록을 움직일 수 있는가?
5. 조립 및 분해 과정에서 블록 위치, 방향, 제약 조건은 어떻게 처리되는가?

## 사용자 관찰
물리 구조물 내부의 물은 일반 월드처럼 흐르거나 갱신되지 않는 현상을 관찰했고, 그 결과 물레바퀴가 회전하지 않는다고 보고했습니다. 물 흐름 자체는 사용자가 조사 우선순위에서 제외했으므로 별도 요청 전까지 깊게 파고들지 않습니다.

## 다음 조사 우선순위
1. Create 동력망과 Sable SubLevel의 관계
2. 물리 구조물 내부 Create 기계 장치의 작동
3. 물리 구조물 경계를 넘는 피스톤 이동 가능 여부
4. 물리 엔티티 간 동력 공유 가능 여부


## 2026-12-08 연구: Create Contraption과 Aeronautics 물리 구조의 역할 구분

### 조사 목적
두 모드의 구조물 이동 시스템을 하나의 기능처럼 취급하지 않고, 각각 어떤 방식으로 블록과 기계 동작을 관리하는지 구분하기 위한 기초 조사입니다.

### 확인된 내용
- Create의 Contraption은 기계적 베어링, 기계 피스톤, 로프 도르래, 갠트리 등 Create의 이동 제어 장치가 조립하는 이동 구조 시스템입니다. Create의 공식 위키는 이동 구조를 자동화·운송·장식에 활용하며, 제어 장치마다 밀기·당기기·회전 등의 역할이 다르다고 설명합니다.
- Create 6.0.10 소스의 Contraption.java에는 기계적 베어링, 풍차 베어링, 도르래, 기계 피스톤, 피스톤 연장 막대, 갠트리 축/운반차 등 장치별로 이동 구조에 포함되는 블록과 부속 구조를 처리하는 코드 경로가 있습니다. 따라서 Create Contraption은 단순히 접착된 블록을 통째로 이동시키는 한 가지 동작만으로 설명할 수 없습니다.
- Aeronautics에 포함되는 Simulated의 Physics Assembler는 접착제로 선택된 블록을 중력·충돌·힘의 영향을 받는 물리 구조물로 전환합니다. Create France의 1.3.3 / Create 6.0.10 가이드는 이 구조물 안에서도 엔진, 베어링, 레드스톤이 작동하는 예시를 제시합니다.
- 같은 가이드는 물리 구조물의 블록 질량과 얼음의 마찰·취약성, 슬라임의 반발 특성이 Sable 물리 속성에 의해 결정된다고 설명합니다.

### 현재 결론
Create Contraption과 Aeronautics의 Physics Assembler 구조물은 목적과 관리 방식이 다릅니다.
- Create Contraption: Create의 특정 이동 제어 장치가 구조물을 조립하고, 장치별 운동 규칙에 따라 움직이는 시스템.
- Aeronautics/Simulated 물리 구조물: 접착제로 선택된 블록 집합을 물리 엔진이 관리하는 SubLevel 기반 구조물. 중력·충돌·외력 등 물리 시뮬레이션을 받으면서 내부 기계가 동작하는 것을 목표로 함.

따라서 Aeronautics의 물리 구조물을 Create Contraption의 단순한 확장판이라고 부르면 부정확합니다. 두 시스템이 일부 Create 블록과 운동 기능을 공유하거나 호환하더라도, 조립·이동·충돌·기계 작동의 실제 경로는 별도로 추적해야 합니다.

### 검증 수준 및 한계
- Create 장치별 Contraption 조립 처리: Create 6.0.10 소스 코드 확인.
- Aeronautics 물리 조립기와 물리 구조물의 개요: Create France의 버전 명시 가이드 확인. 이 문서는 프로젝트 공식 문서가 아니라 외부 가이드이므로 출처 성격을 구분합니다.
- 물리 구조물 내부 모든 Create 장치가 정상 작동하는지: 미확인. 가이드의 작동 예시를 모든 블록의 보편적 호환성으로 일반화하지 않습니다.
- 서로 다른 물리 구조물 사이 동력 전달, 물리 구조물 경계의 기계적 상호작용: 미해결 과제로 유지합니다.
- 실제 게임 실험 결과는 아직 없음.

### 출처
- Create 6.0.10 Contraption.java: https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/contraptions/Contraption.java
- Create 공식 위키, Moving Contraptions: https://github.com/Creators-of-Create/Create/wiki/Moving-Contraptions
- Create France, Physics Assembler (Create 6.0.10 / Aeronautics 1.3.3 가이드): https://www.create-france.com/en/wiki/physics-assembler



## Aeronautics 물리 SubLevel과 Create 회전 동력망의 연결 구조

**조사 기준:** Minecraft 1.21.1 / Create 6.0.10 / Create: Aeronautics·Simulated 1.3.3 소스 기준점 `900122e` / Sable 2.0.6 NeoForge. Simulated 저장소의 해당 커밋과 Sable 2.0.6 브랜치 소스를 확인했다. 이 절은 코드에 구현된 경로를 설명하며, 별도 게임 내 실험 결과로 오인하지 않는다.

### 1. Create 일반 Contraption과 Aeronautics SubLevel은 실행 모델이 다르다
- Create 일반 Contraption은 블록 상태와 BlockEntity NBT를 구조물 데이터로 캡처하고, 원래 월드 위치의 BlockEntity를 제거한 뒤 Contraption 엔티티로 이동시킨다. 이동 중 동작은 Actor/MovementBehaviour 등의 별도 경로가 담당한다.
- Sable SubLevel은 별도의 plot chunk를 준비하고 BlockEntity NBT를 실제 BlockEntity 인스턴스로 로드한다. Sable 2.0.6의 `ServerLevelPlot`은 `registerAllBlockEntitiesAfterLevelLoad()`와 `level.startTickingChunk(chunk)`를 호출한다. 따라서 SubLevel 안의 BE는 단순한 Contraption 렌더 데이터가 아니라 실제 틱 청크에 등록되는 구조다.
- 이 차이 때문에 Create의 일반 Contraption에 대한 결론을 Aeronautics 물리 SubLevel에 그대로 적용하면 안 된다. Aeronautics에서는 SubLevel 내부의 Create KineticBlockEntity가 존재하고 틱하는 경로가 마련돼 있다.

### 2. SubLevel 내부 Create 동력망 처리
- Simulated 1.3.3은 Create의 `RotationPropagator`를 Mixin으로 확장한다. `getPotentialNeighbourLocations` 결과에 특수 `ExtraBlockPos` 위치를 추가하고, 해당 위치의 `ExtraKinetics`가 제공하는 내부 KineticBlockEntity를 실제 이웃처럼 조회한다.
- 이 Mixin은 특수 내부 기어의 회전축 및 작은/큰 기어 판정도 별도로 제공한다. 즉 기본 Create의 인접 블록 탐색만으로는 표현할 수 없는 가상/보조 동력 연결을 Aeronautics 쪽에서 확장한다.
- `KineticBlockEntityMixin`은 ExtraKinetics가 보유한 내부 KineticBlockEntity에 Level, BlockState, invalidate/remove 및 NBT 저장/로드를 전달한다. 내부 동력 BE가 부모 BE와 함께 수명주기를 갖도록 처리한다.
- `KineticNetworkMixin`은 Stress Capacity와 Stress 계산 시 ExtraBlockPos에 해당하는 ExtraKinetics 내부 BE를 조회하도록 보정한다. 따라서 이 시스템은 속도 전달뿐 아니라 동력망의 용량/부하 계산에도 연결 지점을 제공한다.

### 3. Swivel Bearing Link Plate는 물리 구조물 경계의 명시적 동력 연결 사례
- `SwivelBearingBlockEntity`는 Create `KineticBlockEntity`를 상속하고 별도의 내부 `SwivelBearingCogwheelBlockEntity`를 ExtraKinetics로 보유한다.
- 조립 시 Sable SubLevel을 만들거나 기존 조립 결과를 사용하고, SubLevel 내부에 Swivel Bearing Link Plate를 배치/연결한다. 베어링 BE는 링크 플레이트의 위치를 저장한다.
- 바깥쪽 Swivel Bearing BE의 `addPropagationLocations`는 플레이트 위치를 동력 탐색 위치에 추가한다. `isCustomConnection`과 `propagateRotationTo`는 상대 블록이 해당 Link Plate일 때 사용자 정의 연결과 속도 전달 계수 1을 허용한다.
- SubLevel 안의 `SwivelBearingPlateBlockEntity`는 반대로 부모 베어링 위치를 이웃 탐색에 추가하고, 대상이 부모 BE일 때 사용자 정의 연결 및 전달 계수 1을 허용한다.
- 이 코드는 특정 Swivel Bearing ↔ Link Plate ↔ 부모/부착 SubLevel 경계에서 Create 회전 동력을 이어 주도록 만든 명시적 브리지다. 물리 구조물 아무 곳이나 서로 닿으면 동력이 자동으로 통하는 일반 규칙은 아니다.

### 4. 여기서 결론 내릴 수 있는 것과 없는 것
**코드로 확인된 사실**
- Aeronautics/Sable SubLevel은 BlockEntity를 실제 틱 청크에 등록한다.
- Simulated는 Create RotationPropagator 및 KineticNetwork의 일부 조회를 Mixin으로 확장한다.
- Swivel Bearing와 Link Plate에는 물리 구조물 경계를 가로지르는 사용자 정의 회전 동력 연결 경로가 있다.

**아직 일반화할 수 없는 사항**
- 임의의 두 물리 SubLevel 사이에 동력이 자동 공유되는지 여부.
- Swivel Bearing 이외의 모든 Create KineticBlockEntity 조합이 물리 구조물 경계를 넘어 연결되는지 여부.
- 두 물리 구조물 사이의 동력 연결이 구조물의 이동/회전 중 매 틱 안정적으로 갱신되는지 여부.
- Sable 2.0.6에서 이 모든 경로가 실제 게임 상황에서 문제없이 작동하는지 여부. 코드 근거와 별개로 게임 내 검증이 필요하다.

### 관련 소스
- Simulated `RotationPropagatorMixin.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/java/dev/simulated_team/simulated/mixin/extra_kinetics/RotationPropagatorMixin.java
- Simulated `KineticBlockEntityMixin.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/java/dev/simulated_team/simulated/mixin/extra_kinetics/KineticBlockEntityMixin.java
- Simulated `KineticNetworkMixin.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/java/dev/simulated_team/simulated/mixin/extra_kinetics/KineticNetworkMixin.java
- Simulated `SwivelBearingBlockEntity.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/swivel_bearing/SwivelBearingBlockEntity.java
- Simulated `SwivelBearingPlateBlockEntity.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/swivel_bearing/link_block/SwivelBearingPlateBlockEntity.java
- Sable 2.0.6 `ServerLevelPlot.java`: https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/sublevel/plot/ServerLevelPlot.java


## 회전 베어링 명칭과 프로펠러 베어링의 구분

해당 버전의 한국어 언어 파일에서 다음 인게임 이름을 확인했다.
- **회전 베어링**: Simulated 모듈의 `block.simulated.swivel_bearing`. Sable 물리 SubLevel을 회전 연결하는 장치.
- **회전 베어링 연결 블록**: `block.simulated.swivel_bearing_link_block`. 회전 베어링과 SubLevel 경계 사이의 연결판.
- **프로펠러 베어링**: Aeronautics 모듈의 `block.aeronautics.propeller_bearing`. Create 기계 베어링 기반의 추진 장치.
- **자이로 프로펠러 베어링**: Aeronautics 모듈의 `block.aeronautics.gyroscopic_propeller_bearing`. 프로펠러 추진에 중력 방향 기반 추력 기울기 보정을 추가한 장치.

따라서 회전 베어링과 프로펠러 베어링은 서로 다른 블록이다. 앞서 조사한 회전 베어링의 SubLevel 연결판 동력 브리지 구현을 프로펠러 베어링의 추진력 계산과 혼동하지 않는다.

번역 확인 출처:
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/resources/assets/simulated/lang/ko_kr.json
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/aeronautics/common/src/main/resources/assets/aeronautics/lang/ko_kr.json


## 2026-12-08 추가 조사: 물리 구조물 내부의 Create 회전 동력 지원 범위

### 확인한 구현 구조
Simulated 1.3.3은 Create의 `RotationPropagator`, `KineticBlockEntity`, `GeneratingKineticBlockEntity`, `KineticNetwork` 일부 동작을 Mixin으로 확장한다.
- 물리 SubLevel 내부의 실제 KineticBlockEntity를 회전 동력망에 참여시키는 경로가 있다.
- 특정 블록이 `ExtraKinetics`를 구현하면 부모 블록의 보조 KineticBlockEntity를 별도 동력 노드처럼 탐색할 수 있다.
- 보조 BE의 Level/BlockState/제거/무효화/NBT 저장·로드가 부모 BE 수명주기와 연결된다.
- Stress와 Capacity 계산에서도 보조 BE가 조회되도록 별도 처리가 있다.

### 자동 테스트 코드로 확인되는 두 사례
`ExtraKineticsTest.java`에 명시된 테스트 정의는 다음 두 기능군을 다룬다.
1. **아날로그 전달 장치**: 상태 0~15 변화에 따른 회전 속도와 내부 보조 동력 BE의 속도를 각각 검사한다.
2. **회전 베어링**: 부모 베어링 BE와 내부 톱니바퀴 BE의 속도(테스트 기대값 각각 64 및 -32), SubLevel 내부 중심 KineticBlockEntity의 속도 절댓값 64, SubLevel 생성 개수 1을 검사한다.

이는 단순히 블록 모델이나 등록 코드만 있는 것보다 강한 근거다. 다만 저장소에서 테스트 코드의 존재를 확인한 것이며, 이 세션에서 테스트 실행/통과 로그를 얻지는 않았다.

### 버전 주의
확인한 Simulated 커밋 `1080f2a98658bd4444586c5b8fd2d7776eadb4ab`의 빌드 설정은 Minecraft 1.21.1 / Simulated 1.3.3 / Create 6.0.10-280 / Sable 2.0.4-37이다. 사용자가 실제 환경으로 알려준 Sable 2.0.6과 다르므로, GameTest 정의를 Sable 2.0.6에서 통과한 결과라고 표현하지 않는다. Sable 2.0.6 호환성은 별도 확인 대상이다.

### 결론과 범위 제한
- **코드에서 확인:** 물리 SubLevel 내 Create KineticBlockEntity 처리 경로와 보조 동력 BE 통합이 구현돼 있다.
- **GameTest 소스에서 확인:** 아날로그 전달 장치 및 회전 베어링 내부/외부 동력 속도를 검사하는 자동 테스트가 작성돼 있다.
- **아직 미확인:** 기본 Create의 모든 발전기, 축, 기어, 부하 장치가 물리 구조물 안에서 모두 정상 작동하는지; Sable 2.0.6에서 위 테스트가 실제 통과하는지; 서로 다른 물리 SubLevel 사이에 임의의 동력망이 공유되는지.
- 회전 베어링과 연결 블록처럼 명시적 경계 연결 코드를 가진 장치의 사례를, 모든 물리 구조물 사이의 보편적인 동력 연결 규칙으로 일반화하지 않는다.

### 관련 소스
- Simulated GameTest: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/simulated/neoforge/src/main/java/dev/simulated_team/simulated/gametest/ExtraKineticsTest.java
- Simulated ExtraKinetics: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/simulated/common/src/main/java/dev/simulated_team/simulated/util/extra_kinetics/ExtraKinetics.java
- Simulated 빌드 버전: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/gradle.properties
