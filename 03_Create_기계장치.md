# 03. Create 기계 장치와 운동 제어

**상태:** 조사 진행 중. 2026-12-08 코드 분석 메모 추가.

## 중점 대상
- 기계 피스톤(Mechanical Piston)
- 회전 연결 장치 및 방향 전환
- 클러치, 기어박스, 분배 축
- 왕복 운동과 회전 운동의 변환
- 기계 장치의 작동 조건 및 레드스톤 제어

## 2026-12-08 조사: 기계 피스톤이 다른 기계 피스톤을 이동시키는가?

### 버전 및 소스 기준
- Create 공식 저장소의 `mc1.21.1-6.0.10` 소스 태그를 기준으로 분석.
- Create: Aeronautics의 통합 저장소 `Creators-of-Aeronautics/Simulated-Project` 현재 `main`의 `gradle.properties`는 Minecraft 1.21.1, mod_version 1.3.3, Create 6.0.10-280을 명시한다.
- 단, 이 Aeronautics 프로젝트의 현재 빌드 설정은 Sable 2.0.4-37을 가리키며, 사용자 게임 환경의 Sable 2.0.6과 일치하지 않는다. 아래 Aeronautics/Sable 세부 동작은 이 차이를 고려해 적용 범위를 제한한다.

### Create 6.0.10 코드에서 확인한 사실
1. `BlockMovementChecksImpl.isMovementAllowedFallback`은 일반 이동 허용 판정에서 파괴 경도 -1, RELOCATION_NOT_SUPPORTED, NON_MOVABLE, ContraptionMovementSetting.UNMOVABLE 등을 먼저 검사한다.
2. 그 조건들을 통과한 `MechanicalPistonBlock`은 상태가 `MOVING`이 아닐 때 명시적으로 이동 허용된다. 따라서 수축(RETRACTED) 또는 확장(EXTENDED) 상태의 기계 피스톤 블록은 Create 이동 구조물의 구성 블록이 될 수 있다. 이미 움직이는 피스톤은 허용되지 않는다.
3. `Contraption.moveBlock`은 이동 대상이 기계 피스톤이면 `moveMechanicalPiston`을 호출한다. 이 메서드는 `MOVING` 상태면 실패 처리하고, 피스톤 뒤쪽의 축 방향이 맞는 연장 축을 구조물에 포함한다. 피스톤이 EXTENDED 상태이거나 끈끈한 피스톤이면 앞쪽 블록도 추가한다.
4. `PistonContraption.assemble`은 `searchMovedStructure`로 피스톤 진행 방향의 이동 대상을 수집한다. 따라서 다른 기계 피스톤이 밀리는 경로에 있을 경우, 그 피스톤이 위의 이동 허용 조건을 통과하고 전체 이동 구조물 제한을 넘지 않는다면 이동 대상으로 포함될 수 있다.
5. Create의 `Contraption.capture`는 블록 상태와 블록 엔티티 NBT를 캡처하고, 블록 엔티티의 업데이트 태그 및 저장 데이터도 구조물에 보관한다. 따라서 피스톤 블록 엔티티가 단순히 버려진다고 볼 근거는 없다. 다만 실제 재배치 후 작동 상태의 모든 경우를 게임 내에서 실험한 것은 아니다.

**잠정 결론:** Create 6.0.10에서는 “기계 피스톤이 다른 기계 피스톤을 절대 밀 수 없다”는 설명은 코드와 맞지 않는다. 비작동 중인 다른 기계 피스톤은 이동 가능한 구조물 블록으로 취급될 수 있다. 단, MOVING 상태, 비이동 태그/설정, 파괴 불가, 피스톤 진행 방향의 충돌·구조물 제한 등 조건에 따라 실패한다. 이는 코드상 이동 가능 판정에 대한 결론이며, 모든 배치 조합을 게임 내에서 재현해 확인한 것은 아니다.

### Aeronautics 물리 조립과의 구분
- Simulated의 `SimAssemblyContraption`은 Create 피스톤의 진행 방향 밀기 알고리즘이 아니라, 접착제/꿀 접착제 및 블록 간 부착 판정으로 물리 구조물의 블록 집합을 수집한다.
- `SimBlockMovementChecks.registerDefaultAdditionalBlocks`는 피스톤이 조립 대상에 포함될 때, MOVING이 아닌 피스톤의 뒤쪽 연장 축을 찾고, EXTENDED 또는 sticky 상태이면 앞쪽 구성 블록도 추가한다.
- 이 추가 블록 연결 규칙은 물리 조립기가 피스톤의 구성 부품을 함께 수집하는 처리다. 이를 “물리 구조물 안에서 작동 중인 피스톤이 다른 피스톤을 실제로 민다”는 증거로 해석하면 안 된다.
- `SimAssemblyContraption.movementAllowed`는 파괴 경도 -1 및 Simulated NON_MOVABLE 태그를 검사한다. Create 기본 이동 판정과 구현이 동일하지 않다.

### 물리 구조물 내부의 Create 동력 작동에 관한 근거
- Simulated의 NeoForge GameTest `ExtraKineticsTest.swivelBearing`는 구조물을 SubLevel로 조립한 뒤, SubLevel 내부의 Create `KineticBlockEntity`를 찾아 회전 속도 절댓값이 64인지 검사한다.
- 이는 적어도 해당 테스트 구성에서 Create 동력 블록 엔티티가 SubLevel 내부에서도 작동/속도 계산에 참여함을 보여준다.
- 이 테스트는 기계 피스톤을 테스트한 것이 아니므로, 피스톤의 SubLevel 내부 동작이나 외부와의 경계 넘기 동작까지 증명하지는 않는다.

### 아직 미확정
1. Create 기계 피스톤이 Aeronautics 물리 구조물 내부에서 실제로 작동하는지, 그리고 움직이는 블록이 같은 SubLevel 안에서 어떻게 처리되는지.
2. 물리 구조물 바깥의 피스톤이 안쪽 피스톤/블록을 밀 수 있는지.
3. 물리 구조물 안쪽의 피스톤이 바깥 블록을 밀거나 경계를 넘겨 이동시킬 수 있는지.
4. SubLevel 경계에서 Create 피스톤의 충돌 검사, 블록 조회, 이동 구조물 수집이 어떤 좌표/월드 경로를 사용하는지.
5. 사용자 런타임 Sable 2.0.6과 조사 중인 Sable 소스 버전의 차이가 위 동작에 영향을 주는지.

## 과거 분석 메모
이전 대화에서는 `PistonContraption.java` 및 Simulated 쪽 `SimAssemblyContraption.java`를 살펴봤다고 보고했습니다. 이번 메모는 Create 6.0.10 태그의 실제 소스와 Simulated 프로젝트의 현재 빌드 설정을 대조해 다시 확인한 내용이다.

## 다음 조사
- Create 피스톤의 이동 대상 수집·충돌 검사 전체 경로
- Aeronautics 물리 구조물 내부의 기계 피스톤 작동과 SubLevel 틱 경로
- 외부↔내부 물리 구조물 경계에서의 피스톤 이동 가능성
- Sable 2.0.6 소스와 2.0.7/main 차이 확인


## 2026-12-08 추가 조사: Sable 2.0.6 SubLevel 안의 Create 피스톤

### 버전 고정
- Sable NeoForge 2.0.6 / Minecraft 1.21.1의 정확한 소스 태그 `mc1.21.1-2.0.6-neoforge`를 확인했다. 이후 main 브랜치(2.0.7) 코드와 혼동하지 않는다.
- Aeronautics 통합 저장소의 현재 `gradle.properties`에는 `sable_version=2.0.4-37`가 적혀 있지만, 사용자 런타임 버전인 Sable 2.0.6의 공식 태그 소스도 별도로 확인했다. Aeronautics의 선언된 Sable 버전 범위는 `[2.0.0,3.0.0)`이다.

### SubLevel 내부 동작에 관한 코드 근거
1. Create 6.0.10의 `MechanicalPistonBlockEntity.assemble()`은 피스톤 구조물을 조립한 뒤 `ControlledContraptionEntity.create(getLevel(), this, contraption)`로 이동 구조물 엔티티를 생성한다.
2. Sable 2.0.6의 `AbstractContraptionEntityMixin`은 Create의 `AbstractContraptionEntity`에 적용되고, 해당 엔티티가 처음 tick될 때 SubLevel에 포함되어 있으면 물성 계산 후 `ServerSubLevel.getPlot().addContraption(this)` 및 `SubLevelPhysicsSystem`의 물리 파이프라인에 등록한다. 이 믹스인은 `KinematicContraption`도 구현한다.
3. 따라서 Create 기계 피스톤이 만든 `ControlledContraptionEntity`는 SubLevel 안에서도 Sable의 하위 운동 구조물로 등록되도록 설계되어 있다.
4. Sable 2.0.6의 `ServerLevelPlot`은 저장된 plot chunk를 복원할 때 블록 엔티티를 로드하고 `chunk.registerAllBlockEntitiesAfterLevelLoad()`, `level.startTickingChunk(chunk)`를 호출한다. 또한 Simulated의 `ExtraKineticsTest.swivelBearing`은 SubLevel 내부 Create `KineticBlockEntity`가 속도 64로 작동하는지 검사한다.
5. 위 근거를 종합하면 **같은 SubLevel 안에 있는 Create 기계 피스톤은 작동하고, 그 피스톤이 만든 이동 구조물도 Sable 물리 시스템에 편입되는 구조**라고 볼 수 있다. 단, 기계 피스톤 자체를 SubLevel 안에서 움직여 보는 전용 GameTest는 찾지 못했으므로, 직접 게임 재현이 완료된 사실로 표시하지 않는다.

### SubLevel 경계를 넘는 피스톤 이동
- Sable 2.0.6의 `SubLevel`은 독립된 chunk grid/plot을 가지며 별도의 위치·회전(Pose)을 적용받는다. 실제 선박 블록은 시각적 위치에 그대로 놓인 일반 월드 블록이 아니라 SubLevel의 plot에 저장된다.
- Sable 2.0.6의 `BlockGetterMixin`이 덮어쓰는 것은 `clip(ClipContext)`, 즉 블록 raycast다. raycast의 시작·끝을 SubLevel 안팎으로 변환하지만, 일반적인 `Level.getBlockState(BlockPos)` 호출을 시각적 SubLevel 좌표에 맞춰 자동 변환하는 코드는 이 경로에서 확인되지 않았다.
- Create `PistonContraption`은 `Level.getBlockState`를 사용해 정수 블록 좌표에서 이동 대상을 수집한다. 따라서 바깥 월드 피스톤은 선박의 시각적 표면에 있는 블록을 일반적인 인접 블록으로 조회하지 못하고, 안쪽 피스톤도 SubLevel plot 좌표계 밖의 월드 블록을 인접 블록으로 조회하지 못하는 것이 현재 코드 구조에 부합한다.

**경계 이동 잠정 결론:** 동일 SubLevel 내부의 피스톤 작동은 소스 구조상 지원되는 방향이다. 반면 월드↔SubLevel 경계를 가로질러 블록을 밀거나 끌어오는 동작은 현재 확인한 코드 경로에 구현 근거가 없으며, 일반적인 Create 피스톤 방식으로는 작동하지 않을 가능성이 높다. 이는 코드 구조에 근거한 판단이며, 경계 양쪽에 피스톤을 배치한 실제 게임 테스트로 최종 확인한 결과는 아니다.

### 관련 소스
- Create 6.0.10 `MechanicalPistonBlockEntity.java`: https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/contraptions/piston/MechanicalPistonBlockEntity.java
- Sable 2.0.6 `AbstractContraptionEntityMixin.java`: https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/neoforge/src/main/java/dev/ryanhcode/sable/neoforge/mixin/compatibility/create/contraptions/AbstractContraptionEntityMixin.java
- Sable 2.0.6 `BlockGetterMixin.java`: https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/mixin/clip_overwrite/BlockGetterMixin.java
- Simulated `ExtraKineticsTest.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/neoforge/src/main/java/dev/simulated_team/simulated/gametest/ExtraKineticsTest.java


## Create 6.0.10 움직이는 구조물(Contraption)의 내부 구성과 동작

**조사 기준:** Minecraft 1.21.1 / Create 6.0.10, 소스 커밋 `ac0c444d9828da3453ae8cc65338e8de063286fb`. 이 절은 Create 자체의 Contraption 시스템을 설명하며 Aeronautics의 Physics Assembler/물리 구조물과 동일시하지 않는다.

### 1. 구조물은 블록 집합 + 상태 데이터 + 동작 주체로 구성된다
- `Contraption`은 블록들을 월드 좌표 그대로 보관하는 것이 아니라 기준점(anchor)을 기준으로 한 로컬 좌표의 `StructureBlockInfo` 맵으로 저장한다. 구조물 경계(bounds), 저장소(storage), 다중 블록 구성 정보, 접착제 정보 등도 별도로 관리한다.
- 조립 중 `moveBlock`은 frontier 큐와 visited 집합을 사용해 이동 대상 블록을 순회한다. 월드 높이/청크 로드 여부, 고정(anchoring) 여부, 이동 필요 여부, 이동 가능 여부를 검사한다.
- 블록 연결은 단순히 모든 인접 블록을 포함하는 방식이 아니다. 섀시, 벨트, 풍차 베어링, 갠트리, 스티커, 기계 베어링, 도르래, 기계 피스톤 등 장치별 특수 처리가 있고, 일반 인접 블록은 슬라임 계열의 상호 부착, 블록 부착 판정, 슈퍼 접착제, 방향 강제 조건 등을 통해 frontier에 추가된다.
- 따라서 조립 범위는 '접착된 블록 전부'라는 한 문장으로 설명할 수 없다. 장치별 수집 규칙과 이동 가능 판정이 함께 결정한다.

### 2. 블록과 블록 엔티티 데이터 캡처
- `capture`는 블록 상태와 BlockEntity NBT를 읽어 `StructureBlockInfo`를 만든다. 일부 블록은 구조물 안에서 적절히 동작하도록 상태를 변환한다(예: 레드스톤 접점, 동력축, 버튼/압력판 등).
- `addBlock`은 월드 좌표를 anchor 기준 로컬 좌표로 바꿔 저장하고, 경계 상자(bounds), BlockEntity 업데이트 태그, 이동식 저장소, 멀티블록 정보를 구성한다.
- 이동 중 특별한 동작이 필요한 블록은 별도 Actor 목록에도 등록된다. 즉 모든 블록이 Actor인 것은 아니다.

### 3. MovementBehaviour(Actor)는 구조물에 탑재된 블록의 이동 중 동작 인터페이스
- `MovementBehaviour.REGISTRY`는 블록별 MovementBehaviour를 등록하는 레지스트리다. 인터페이스 주석은 이를 Contraption에 탑재된 블록의 동작(Actor)이라고 정의한다.
- 주요 콜백은 `startMoving`, `visitNewPosition`, `tick`, `onSpeedChanged`, `stopMoving`이며, 활성화 여부, 활성 영역 오프셋, 정지(stall) 처리, 아이템 수집/배출, 추가 데이터 저장도 지원한다.
- `MovementContext`에는 현재 월드/블록 상태/로컬 위치, 월드 내 위치, 이동 벡터와 회전 변환, 비활성·정지·첫 이동 상태, 사용자 데이터, 해당 Contraption 참조가 들어간다. Actor는 이 문맥을 통해 단순히 렌더링되는 블록이 아니라 이동에 반응하는 동작을 구현할 수 있다.
- Actor 목록은 구조물 NBT에 별도로 저장된다. 각 Actor의 블록 위치, Behaviour가 기록하는 추가 데이터, MovementContext의 이동/상태 데이터가 직렬화된다.

### 4. 실제 Actor 갱신 흐름
- `AbstractContraptionEntity.tick`은 초기화가 필요하면 `contraptionInitialize`을 실행하고, 탑재 저장소 갱신과 하위 구조물의 `tickContraption`을 호출한다.
- `tickActors`는 각 Actor의 로컬 블록 위치를 구조물 엔티티의 현재 변환으로 월드 위치에 투영한다. 이전 위치와 비교해 새 블록 위치에 진입했는지 판정하고, 이동 벡터 및 회전 기준 상대 이동을 갱신한다.
- 새 위치를 방문하면 `visitNewPosition`, 이동량이 바뀌면 `onSpeedChanged`, 활성 상태라면 `tick`을 호출한다. Actor가 정지를 요청하면 구조물의 stalled 상태에 반영된다.
- 구조물이 멈추거나 제거/분해될 때는 `Contraption.stop` 경로가 Actor의 `stopMoving`을 호출하고 이동 문맥의 위치·속도·회전 값을 초기화한다.
- 주의: `tickActors`는 AbstractContraptionEntity에 정의된 공통 기능이다. 구체적인 Contraption 엔티티 하위 클래스가 언제 호출하는지까지 확인해야 개별 장치의 실제 틱 주기를 단정할 수 있다.

### 실용적 의미와 한계
- Create의 Contraption은 이동 블록을 캡처해 엔티티로 이동시키는 기반 위에, 일부 블록에 Actor 동작을 부여해 이동 중 상호작용을 구현한다. 이 구조가 움직이는 기계, 자동 수확/처리 장치, 탑승 장치 등 다양한 응용의 토대다.
- 그러나 '블록이 구조물에 포함된다', 'BlockEntity 데이터가 캡처된다', 'Actor로 이동 중 동작한다'는 서로 다른 조건이다. 한 조건이 성립한다고 해당 블록의 모든 기능이 이동 중에도 정상 작동한다고 결론 내리면 안 된다.
- Aeronautics 물리 구조물은 별도의 조립·시뮬레이션 경로를 사용하므로, Create Contraption의 Actor 규칙을 Aeronautics 물리 구조물에 그대로 적용하지 않는다. 두 시스템의 호환성은 별도 호출 경로로 확인해야 한다.

### 관련 소스 (Create 6.0.10 고정 커밋)
- `Contraption.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/Contraption.java
- `AbstractContraptionEntity.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/AbstractContraptionEntity.java
- `MovementBehaviour.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/api/behaviour/movement/MovementBehaviour.java
- `MovementContext.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/behaviour/MovementContext.java


## Create 6.0.10 주요 구조물 구동 장치 4종의 조립·이동 방식 비교

**조사 기준:** Minecraft 1.21.1 / Create 6.0.10, 소스 커밋 `ac0c444d9828da3453ae8cc65338e8de063286fb`. 이 절은 Create의 일반 Contraption 구동 경로다. Aeronautics 물리 구조물의 구동 방식과 동일하다고 가정하지 않는다.

### 공통 기반
- 네 장치는 각자 전용 Contraption 클래스를 사용하지만, 구조물 수집의 공통 핵심은 `searchMovedStructure`와 `startMoving`이다.
- 조립 성공 뒤 블록들을 원래 월드에서 제거하고, 구조물 정보를 엔티티에 넣어 이동시킨다. 장치마다 엔티티 종류와 위치/방향 갱신 방식이 다르다.
- 이동 가능한 블록을 찾는 규칙은 공통 `Contraption.moveBlock`에서 처리하지만, 장치별로 초기 탐색 방향·고정 블록 판정·특수 부품 수집 규칙을 재정의한다.

### 1. 기계 베어링 — 회전 구동
- `BearingContraption.assemble`은 베어링이 바라보는 방향으로 한 칸 떨어진 위치에서 구조물 탐색을 시작한다. 베어링 자체 위치는 고정점(anchor)으로 취급한다.
- `MechanicalBearingBlockEntity.assemble`은 구조물을 수집한 뒤 원래 블록을 제거하고 `ControlledContraptionEntity`를 생성한다. 엔티티의 회전축을 베어링 방향의 축으로 설정하고 베어링 옆을 회전 중심 위치로 지정한다.
- 회전 각도는 베어링 BE가 동력/풍차 생성 속도에서 각속도를 계산해 매 틱 갱신하고, `applyRotation`으로 이동 엔티티의 각도를 반영한다.
- 속도 방향이 반전되면 기존 Actor 동작을 중단시키는 경로가 있다. 회전 정지/분해 여부는 회전 모드, 속도, 구조물 상태에 따라 결정된다.
- 풍차 베어링은 별도 풍차 규칙과 돛 최소 개수 검사를 가진다. 일반 기계 베어링의 모든 동작을 풍차 베어링에 그대로 일반화하면 안 된다.

### 2. 기계 피스톤 — 직선 신축 구동
- `PistonContraption`은 구조물 블록뿐 아니라 피스톤 연장 축/머리의 앞·뒤 구성을 먼저 수집한다. 연장 길이와 현재 연장 진행량을 별도 값으로 보존한다.
- 전진/후진 방향에 따라 초기 탐색 방향이 달라진다. 후진 시에는 끈끈한 피스톤인지, 블록의 이동 반응이 어떤지 등 추가 제한을 적용한다.
- `MechanicalPistonBlockEntity.assemble`은 이동 방향의 충돌을 검사하고, 현재 진행량이 확장 한계 안에 있는지 확인한 다음 구조물을 엔티티로 만든다.
- 이동 속도는 회전 속도를 선형 이동량으로 변환한 값이며, 코드에서 한 틱 이동량을 대략 -0.49~+0.49 범위로 제한한 뒤 현재 오프셋과 확장 범위 안으로 다시 clamp한다. 방향별 부호 보정도 적용한다.
- 따라서 피스톤은 무한히 밀어내는 장치가 아니다. 연장 범위, 현재 오프셋, 충돌, 수집 가능한 블록과 방향 제약에 따라 동작한다.

### 3. 로프 도르래 — 수직 직선 구동
- `PulleyBlockEntity`는 아래쪽으로 연결된 로프/도르래 자석을 따라가며 실제 로프 길이를 조사하고, 설정된 최대 로프 길이를 넘지 않도록 한다.
- 현재 오프셋으로 구조물의 기준 위치와 `initialOffset`을 정하고 `PulleyContraption`을 조립한다. 이 Contraption은 현재 앵커 위치에서 일반 구조물 탐색을 수행하며, 초기 오프셋 구간의 같은 수직선상 블록을 고정 영역으로 취급한다.
- 조립에 성공하면 로프를 제거하고 구조물을 엔티티로 만든다. 이동 방향은 동력 속도 부호에 따라 위/아래로 정해지고, 이동 중 위치는 초기 오프셋과 현재 오프셋의 차이로 계산한다.
- 이동 경로에 이동 불가/파괴 불가 등 조건에 해당하는 블록이 나타나면 분해 후 재조립을 예약하는 처리도 있다. 아래쪽에 장애물이 있는 경우의 동작을 단순히 피스톤과 같다고 보면 안 된다.
- 여러 도르래가 같은 구조물을 공유하는 미러링 경로도 있어, 한 구조물에 여러 지지/이동 지점을 구성하는 사례와 연결된다. 다만 실제 동기화 조건과 배치 제약은 추가 조사 대상이다.

### 4. 갠트리 — 축/피니언 기반 직선 구동
- `GantryCarriageBlockEntity`는 자신이 향하는 방향의 반대쪽에 갠트리 축 BlockEntity가 있는지 확인한다. 축 방향과 피니언 이동 속도로 실제 이동 방향을 정한다.
- `GantryContraption`은 캐리지 위치에서 구조물을 탐색하고, 캐리지 방향을 고정 기준으로 사용한다. 조립 전 이동 방향의 충돌을 검사한다.
- 생성된 `GantryContraptionEntity`는 매 틱 현재 위치에 대응하는 축을 다시 찾는다. 축이 없거나, 축이 정지/전원 차단 상태이거나, 이동 한계에서 새 캐리지를 조립할 수 없는 조건이면 정지 또는 분해한다.
- 축의 피니언 이동 속도와 축 방향 벡터로 이동 벡터를 만들고, 엔티티의 이동량으로 적용한다. 즉 구조물 엔티티가 단독으로 임의 이동하는 것이 아니라 현재 연결된 갠트리 축의 상태를 계속 확인한다.
- 시퀀서의 거리 제한이 있으면 이동 가능한 잔여량을 별도 제한한다.

### 네 장치의 설계상 차이
| 장치 | 구조물 운동 | 기준/구동 정보 | 대표 제한 |
|---|---|---|---|
| 기계 베어링 | 회전 | 회전축·각도·동력 속도 | 회전 모드, 충돌/정지, 구조물 수집 |
| 기계 피스톤 | 직선 신축 | 피스톤 방향·연장 길이·오프셋 | 확장 범위, 최대 이동량, 충돌 |
| 로프 도르래 | 수직 직선 | 로프 길이·초기 오프셋 | 최대 로프 길이, 수직 경로 장애물 |
| 갠트리 | 축 방향 직선 | 갠트리 축·피니언 속도·방향 | 축 연결/전원 상태, 레일 끝, 충돌 |

### 응용 시 주의점
- 네 장치 모두 구조물을 이동시키지만, 하나의 장치가 다른 장치의 구동 규칙을 자동으로 대체하지는 않는다.
- 움직이는 기계팔/크레인/기울어진 건축물 같은 응용은 '어떤 방향과 궤적으로 움직여야 하는가'를 먼저 정하고, 그 운동에 맞는 장치를 선택하는 것이 합리적이다. 이 문장은 설계 원칙이며, 특정 구조의 실제 성공을 보장하는 조립 레시피는 아니다.
- 장치가 구조물을 조립할 수 있다는 사실만으로 그 구조물 내부 모든 Create 기능이 이동 중 정상 작동한다고 결론 내릴 수 없다. Actor, BlockEntity, 회전 동력, 레드스톤, 충돌을 각각 검증해야 한다.
- Aeronautics Physics Assembler와 Sable 물리 구조물은 별도 경로이므로, 위 네 장치의 엔티티 기반 이동을 Aeronautics 물리 구조물의 물리 시뮬레이션과 혼동하지 않는다.

### 관련 소스 (Create 6.0.10 고정 커밋)
- `PistonContraption.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/piston/PistonContraption.java
- `MechanicalPistonBlockEntity.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/piston/MechanicalPistonBlockEntity.java
- `BearingContraption.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/bearing/BearingContraption.java
- `MechanicalBearingBlockEntity.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/bearing/MechanicalBearingBlockEntity.java
- `PulleyContraption.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/pulley/PulleyContraption.java
- `PulleyBlockEntity.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/pulley/PulleyBlockEntity.java
- `GantryContraption.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/gantry/GantryContraption.java
- `GantryCarriageBlockEntity.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/gantry/GantryCarriageBlockEntity.java
- `GantryContraptionEntity.java`: https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/contraptions/gantry/GantryContraptionEntity.java
