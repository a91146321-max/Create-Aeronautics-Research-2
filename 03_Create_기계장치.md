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
