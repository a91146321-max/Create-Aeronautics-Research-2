# 05. Aeronautics 추진 시스템

**상태:** 본격 조사 대기.

## 연구 범위
- 돛 종류와 등록 정보
- 돛의 추진력 계산과 돛 수/배치의 영향
- 프로펠러 등 추진 장치
- 속도, 가속, 방향 제어
- 선박 및 비행체의 실제 운용 조건

## 사용자 교정 및 확인할 주장
- 사용자는 현재 환경의 돛 종류가 2종류라고 설명했습니다.
- "나무돛", "팬텀돛"은 사용자의 환경에 존재하지 않는다고 정정했습니다.
- 돛 수가 증가하면 추진력이 증가한다고 관찰했습니다.
- 돛 수와 추진력의 관계를 단순 비례라고 가정하지 말고, 실제 코드/실험으로 확인해야 합니다.
- "돛 틀"이라는 장치/블록은 존재 여부가 불확실하므로 등록 코드나 게임 내 증거 없이 존재한다고 설명하지 않습니다.

## 다음 조사
1. 정확한 1.3.3 등록된 돛 블록과 번역 키 확인
2. 추진력 계산 코드 및 적용 위치 추적
3. 돛의 수량·면적·방향·배치가 추진력에 미치는 영향
4. 프로펠러 및 기타 추진 장치의 동작 조건


---

## 2026-12-08 조사: 프로펠러 베어링의 날개 계산과 추력 공식

**대상 소스:** Aeronautics/Simulated 프로젝트 커밋 `1080f2a98658bd4444586c5b8fd2d7776eadb4ab`.
- Minecraft 1.21.1
- Aeronautics 1.3.3
- Create 6.0.10-280
- 해당 프로젝트의 Gradle 의존성은 Sable 2.0.4-37. 사용자 환경의 Sable 2.0.6과는 차이가 있으므로 Sable 물리 적용부는 버전 차이를 유의한다. 이번 추력 공식 자체는 Aeronautics 소스에서 확인했다.

### 1. 유효 날개 블록 판정

파일: `PropellerBearingBlockEntity.java`

`getSailPower(StructureBlockInfo info)`는 조립된 구조물의 각 블록을 검사한다.
1. 블록이 Copycat Panel이면 NBT의 Material 블록 상태를 읽어 실제 재료 블록으로 취급한다.
2. 해당 블록 상태가 Create의 `WINDMILL_SAILS` 블록 태그에 포함되면 날개 계수 1을 반환한다.
3. 그 외에는 0을 반환한다.

따라서 이 계산은 날개 면적이나 방향별 가중치를 계산하지 않고, 유효한 블록 하나당 1을 더하는 방식이다.

프로젝트의 `SimBlocks.java`에서 Aeronautics/Simulated의 색상별 대칭 날개 블록을 Create `WINDMILL_SAILS` 태그에 등록한다. 따라서 프로펠러 베어링의 날개 계산에는 다음이 포함된다.
- Create 일반 돛
- Simulated의 대칭 날개

한국어 번역 리소스 `simulated/lang/ko_kr.json`에서 대칭 날개 블록은 예를 들어 `하얀색 대칭 날개`, `빨간색 대칭 날개`로 표기된다. Aeronautics 번역의 고글 항목 `aeronautics.propeller.sails`는 `날개`다.

**주의:** 대칭 날개가 Create 풍차에서 만드는 회전 효과와, 프로펠러 베어링에서 날개 계수로 쓰이는 것은 서로 다른 계산 경로다. 대칭 날개는 Create 풍차 동작에서 일반 돛과 다른 Drag 특성을 가질 수 있지만, 프로펠러 베어링의 `getSailPower`에서는 WINDMILL_SAILS 태그에 속한다는 이유로 일반 돛과 똑같이 1을 더한다.

### 2. 날개 수와 원시 추력

`findSails()`는 조립된 Contraption의 모든 블록을 순회하며 `getSailPower`를 합산해 `totalSailPower`를 만든다.

현재 구현의 기본 유효 날개 블록은 각각 1이므로, 별도 데이터팩 태그 변경이 없다면 `totalSailPower = N`이다.

`getThrust()`:
```java
return Math.pow(this.totalSailPower, 1.5f)
    * this.getDirectionIndependentSpeed()
    * getConfigThrust();
```

즉,

`rawThrust = N^1.5 × directionIndependentSpeed × propellerBearingThrustConfig`

기본 서버 설정 `propellerBearingThrust` 값은 0.2다. 설정에서 바꾸면 결과도 비례해 바뀐다.

날개 수만 비교하고 회전 속도와 설정이 같다면:
- 2개 → 계수 약 2.828
- 4개 → 계수 8
- 6개 → 계수 약 14.697
- 8개 → 계수 약 22.627
- 10개 → 계수 약 31.623
- 12개 → 계수 약 41.569

따라서 날개 수 2배일 때 원시 추력은 `2^1.5 ≈ 2.828`배다. 이는 회전 속도·기압·상대 공기 흐름이 동일하다는 조건의 계산식 결과이며, 실제 선박 가속도가 반드시 같은 비율로 증가한다는 뜻은 아니다.

### 3. 회전 속도 및 방향 요소

`getDirectionIndependentSpeed()`는 다음 요소를 곱한다.
- 프로펠러 베어링 블록의 바라보는 축 방향 부호
- `getClampedRotationRate()`
- `10/3`
- 추력 방향 설정의 부호 (설정값 1이면 반전)

따라서 날개 수가 같아도 회전 속도, 블록 방향, 추력 방향 설정이 다르면 원시 추력의 부호와 크기가 달라진다.

회전 속도는 Create 동력망에서 가져온 속도를 각속도로 변환한 목표값에 점진적으로 접근한다. `updateRotationSpeed()`의 보간 계수는 날개가 있을 때 `0.4 / sqrt(totalSailPower)`다. 날개 수가 많을수록 매 틱의 속도 변화율이 작아져 목표 회전 속도에 더 천천히 접근한다. 이는 최종 목표 RPM 자체를 낮추는 공식이라기보다는 회전 속도 변화의 응답을 느리게 하는 코드다.

### 4. 기압과 선박의 상대 속도를 반영한 실제 적용 추력

Sable API `BlockEntityPropeller.getScaledThrust()`:
```java
return -this.getThrust()
    * this.getAirflowScaling()
    * this.getCurrentAirPressure();
```

즉 원시 추력에 다음 두 요소가 추가된다.

**기압**
- 프로펠러 위치의 현재 공기 압력을 반영한다.
- 기압이 낮아지면 적용 추력도 줄어든다.

**Airflow scaling**
- 프로펠러가 속한 SubLevel의 속도를 구한다.
- 그 속도를 추력 방향에 투영해 현재 공기가 이미 움직이는 정도를 계산한다.
- `clamp((airflow + velocity.dot(thrustDirection)) / airflow, 0, 1)`로 0~1 범위에 제한한다.
- 기류 절댓값이 0.001 이하인 예외에서는 1.0을 반환한다.

따라서 배가 프로펠러가 공기를 밀어내는 방향으로 이미 빠르게 이동하고 있으면 상대 공기 흐름이 줄어 추력이 약해질 수 있다. 반대로 반대 방향으로 이동하는 경우에는 상대 기류 조건이 유리해질 수 있으나, 최종 배율은 0~1로 제한된다.

Sable의 `BlockEntitySubLevelPropellerActor.applyForces`는 블록의 바라보는 방향 벡터에 `getScaledThrust() × timeStep`을 곱하고, 이를 `ForceGroups.PROPULSION` 힘 그룹에 힘 적용점과 함께 기록한다. 즉 단순 시각 효과가 아니라 물리 구조물에 실제 힘을 적용하는 경로다.

### 5. 기류와 추력은 서로 다른 날개 수 공식

프로펠러 베어링의 `getAirflow()`:
```java
return Math.sqrt(this.totalSailPower)
    * this.getDirectionIndependentSpeed()
    * getConfigAirflowMult();
```

따라서:
- 추력의 날개 계수: `N^1.5`
- 기류의 날개 계수: `sqrt(N)`

기본 `propellerBearingAirflowMult` 설정값은 0.05다.

기류는 프로펠러 앞뒤의 엔티티 밀침, 공기 입자 범위/속도 계산 등에 사용된다. 물리 구조물에 가해지는 추진력은 별도로 `getScaledThrust()`와 Sable 힘 적용 경로를 거친다. 둘을 같은 값으로 취급하면 안 된다.

### 6. 날개 수와 스트레스 부하

`calculateStressApplied()`는 조립된 BearingContraption의 `sailBlocks`를 읽고, 최소 2로 보정한 뒤 다음을 계산한다.

`stress = max(sailBlocks, 2) × BlockStressValues.getImpact(stressConfigKey)`

따라서 날개 수가 증가하면 프로펠러 베어링의 스트레스 부하도 기본적으로 선형 증가한다. 날개 수가 많아져 원시 추력 공식상 이득이 커져도, 동력망의 Stress Capacity를 넘으면 실제 회전 속도가 떨어질 수 있다. 그러면 실제 추력 증가율은 `N^1.5`보다 작아질 수 있다.

### 7. 현재까지의 실용 결론

- 프로펠러 베어링의 날개 수는 유효한 날개 태그 블록 수로 계산한다. 면적 자체를 별도 계산하지 않는다.
- 일반 돛과 대칭 날개는 프로펠러 베어링 날개 계수에서 각각 1로 취급된다.
- 같은 RPM/기압/상대 공기 흐름이라면 날개 수 2배는 원시 추력 약 2.828배다.
- 날개 수가 많으면 회전 속도 변화 응답이 느려진다.
- 날개 수에 따라 스트레스 부하도 선형으로 증가하므로, 동력망이 충분한 Stress Capacity를 제공하는지 함께 고려해야 한다.
- 기압과 구조물의 이동 속도에 따른 상대 공기 흐름이 실제 적용 추력을 줄일 수 있다.
- 날개 위치/배치는 총 날개 계수 자체를 바꾸지 않지만, `findSails()`가 생성하는 PropellerLayer의 오프셋·내부/외부 반경에 영향을 준다. 이는 엔티티 밀침 및 기류 효과의 공간 범위와 관련된다.

### 8. 확인하지 않은 사항

- 실제 게임에서 동일 RPM으로 날개 수만 바꾼 추력 수치 비교
- 스트레스 과부하로 RPM이 떨어질 때 날개 수별 실제 추력 비교
- 날개 배치가 같더라도 구조물의 크기/레이어 모양에 따라 물리 추력에 추가적인 차이가 있는지
- 사용자의 Sable 2.0.6 환경에서 프로젝트가 빌드 시점 의존성 Sable 2.0.4-37과 달라지는 동작이 있는지

### 코드 근거

Aeronautics 1.3.3 / Create 6.0.10:
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/blocks/propeller/bearing/propeller_bearing/PropellerBearingBlockEntity.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/mixin/propeller_bearing/BearingContraptionMixin.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/blocks/propeller/behaviour/PropellerActorBehaviour.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/config/server/AeroPhysics.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/simulated/common/src/main/java/dev/simulated_team/simulated/index/SimBlocks.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/simulated/common/src/generated/resources/data/create/tags/block/windmill_sails.json
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/resources/assets/aeronautics/lang/ko_kr.json
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/simulated/common/src/main/resources/assets/simulated/lang/ko_kr.json

Sable API:
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/api/block/propeller/BlockEntityPropeller.java
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/api/block/propeller/BlockEntitySubLevelPropellerActor.java

### 다음 조사

1. 프로펠러 베어링의 회전 속도 변화, 스트레스 과부하, 실제 힘의 관계를 Create 동력망 코드와 연결해 추적
2. 일반 돛과 대칭 날개의 Ponder 차이를 프로펠러 베어링 계산과 구분해 검증
3. 날개 배치/레이어가 실제 추력에는 영향을 주지 않고 엔티티 밀침 범위에만 영향을 주는지 확인
4. 소형 프로펠러(목재/안산암/스마트)와 프로펠러 베어링의 추력 공식을 비교


---

## 2026-12-08 후속 조사: 프로펠러 베어링 RPM, 스트레스 과부하, 실제 물리 추력

**대상:** Aeronautics 1.3.3 / Create 6.0.10 소스 커밋 `1080f2a98658bd4444586c5b8fd2d7776eadb4ab`; Sable `mc1.21.1-2.0.6-neoforge`.
이번에는 Sable API를 사용자의 실제 버전 2.0.6 브랜치에서 별도로 확인했다. 다만 Aeronautics 프로젝트 빌드 의존성은 Sable 2.0.4-37이므로, 2.0.6에서 API/물리 동작이 완전히 동일하다는 게임 실험 결과는 아니다.

### 1. 프로펠러 베어링 자체의 Stress Impact

Aeronautics `AeroBlocks.java`에서 프로펠러 베어링은 `AeroStress.setImpact(2.0)`으로 등록된다. 즉 Create 기준 기본 Stress Impact는 1 RPM당 2이다.

Aeronautics `PropellerBearingBlockEntity.calculateStressApplied()`:
- 작동 중이 아니거나 분해 감속 중이면 Stress Impact를 0으로 반환
- 작동 중이면 조립된 `BearingContraption.getSailBlocks()`로 돛 블록 수를 구함
- 돛 수를 최소 2로 보정
- `sails × BlockStressValues.getImpact(block)` 반환

따라서 돛이 2개 이상이고 모두 정상 집계된 경우:
`baseStressImpact = 2 × sailCount`

Create `KineticNetwork.getActualStressOf(be)`는 이 기본 Impact에 `abs(be.getTheoreticalSpeed())`를 곱한다.

`actualStress = 2 × sailCount × abs(RPM)`

예시(프로펠러 베어링 하나의 부하만 계산, 다른 부하 장치 제외):
- 돛 4개, 32 RPM → 256 Stress
- 돛 8개, 32 RPM → 512 Stress
- 돛 16개, 32 RPM → 1024 Stress

따라서 돛 수가 두 배면 동일 RPM에서 프로펠러 베어링이 요구하는 Stress도 두 배다. 앞서 확인한 원시 추력의 (N^{1.5}) 증가와 비교하면, 날개 수를 계속 늘릴수록 추력 이득은 커지지만 동력망의 부하도 함께 증가한다.

### 2. Stress Capacity와 과부하 판정

Create `KineticNetwork`:
- 네트워크 Capacity는 각 동력원의 기본 Stress Capacity × `abs(generatedSpeed)`를 합산한다.
- 네트워크 Stress는 각 구성원의 기본 Stress Impact × `abs(theoreticalSpeed)`를 합산한다.
- 현재 Capacity가 현재 Stress보다 작고 Stress Impact 기능이 켜져 있으면 `overStressed=true`가 된다.

Create `KineticBlockEntity.getSpeed()`는 과부하 상태에서 0을 반환한다. 하지만 `getTheoreticalSpeed()`는 저장된 이론 속도를 반환한다. 그러므로 과부하 판정 직후에도 이론 RPM 데이터와 장치가 실제로 사용할 수 있는 RPM은 구분해야 한다.

중요한 점: Stress는 돛 개수만으로 결정되지 않는다. 같은 돛 수라도 RPM이 높으면 부하가 커지고, 동력원들의 Capacity가 충분하면 과부하가 발생하지 않을 수 있다.

### 3. 과부하가 프로펠러 회전에 미치는 방식: 즉시 0이 아님

Aeronautics `PropellerBearingBlockEntity.updateRotationSpeed()`:
1. Create의 `getSpeed()`를 `convertToAngular()`로 변환해 목표 각속도를 구한다.
2. 과부하로 `getSpeed() == 0`이면 목표 각속도도 0으로 설정한다.
3. 돛이 있을 때 현재 각속도에서 목표 각속도로 바로 점프하지 않고 다음 보간을 적용한다.

`nextRotation = lerp(0.4 / sqrt(N), currentRotation, targetRotation)`

여기서 `N = totalSailPower`다. 즉 돛 수가 많을수록 매 틱의 보간 계수가 작아지고, 회전 속도가 목표값에 천천히 접근한다.

예를 들어 목표 회전 속도에 도달하는 데 필요한 시간은 단순히 돛 수와 선형 비례하지 않는다. 보간 오차는 매 틱 `(1 - 0.4/sqrt(N))`배로 줄어든다. 따라서 큰 프로펠러는 가속뿐 아니라 목표 속도가 0이 되었을 때의 감속도 더 완만하다.

과부하가 발생하면:
- Create의 유효 속도 `getSpeed()`는 0
- 다음 틱부터 프로펠러 목표 각속도도 0
- 실제 회전 속도는 보간을 거쳐 점진적으로 감소
- `isActive()`는 회전 속도 절댓값이 0.01보다 크고 Contraption이 존재하면 true
- 따라서 회전 속도가 임계값 아래로 떨어질 때까지 물리 추력이 점차 줄어들며 계속 적용될 수 있음

즉 **과부하 순간에 물리 추력이 반드시 즉시 0이 되는 구조는 아니다.** 회전 관성 자체를 물리 시뮬레이션하는 것과는 다르며, 코드에서 정한 각속도 보간에 따른 감속이다.

### 4. 실제 물리 구조물에 적용되는 힘

Sable 2.0.6 `BlockEntityPropeller.getScaledThrust()`:
`scaledThrust = -getThrust() × getAirflowScaling() × getCurrentAirPressure()`

- `getThrust()`: Aeronautics가 계산한 원시 추력
- `getAirflowScaling()`: 물리 구조물의 현재 속도와 프로펠러 추력 방향을 반영한 0~1 배율(기류 절댓값이 매우 작으면 1)
- `getCurrentAirPressure()`: 프로펠러 위치를 SubLevel 밖의 월드 위치로 투영해 해당 위치의 공기 압력을 조회

Sable `BlockEntitySubLevelPropellerActor.sable$physicsTick()`은 프로펠러가 `isActive()`일 때만 힘을 계산한다. `applyForces()`는 블록의 방향 벡터에 `scaledThrust × timeStep`을 곱하고, 프로펠러 블록 중심을 힘 적용점으로 지정해 `ForceGroups.PROPULSION`에 point force를 기록한다.

따라서 이 힘은 단순히 배 중심에 적용되는 것이 아니다. 프로펠러가 설치된 블록 위치를 적용점으로 사용하므로 프로펠러 위치/방향이 물리 구조물의 회전 효과에도 영향을 줄 수 있다.

### 5. 상대 기류 보정의 의미

Sable 2.0.6의 `getAirflowScaling()`:
- SubLevel 속도 벡터를 구함
- SubLevel의 현재 `logicalPose()`로 프로펠러 방향 벡터를 월드 방향으로 변환
- 속도 벡터를 추력 방향에 투영
- `clamp((airflow + velocityDotThrustDirection) / airflow, 0, 1)` 계산

따라서 선박의 속도와 추력 방향의 관계에 따라 실제 적용 추력이 원시 추력보다 작아질 수 있다. 원시 추력 공식만으로 이동 중인 배의 실제 추진력을 단정할 수 없는 이유다. 기압 역시 별도 배율로 적용된다.

### 6. 통합 설계 판단

프로펠러 베어링의 날개 수를 늘리면:
- 원시 추력은 (N^{1.5})에 비례해 증가
- 기본 Stress Impact는 (N)에 비례해 증가
- 회전 속도 변화 응답은 (1/sqrt N) 계수로 느려짐
- 실제 물리 추력은 상대 기류와 공기 압력에 의해 다시 조정됨

따라서 실용 설계에서는 날개 수만 극대화하기보다, 필요한 추력과 동력원의 Stress Capacity, 운전 RPM, 배의 속도 및 프로펠러 위치를 함께 고려해야 한다.

### 7. 검증 수준과 주의

**코드로 확인**
- 프로펠러 베어링 Stress Impact 기본값 2.0
- 돛 수 최소 2 보정 후 Stress Impact 계산
- Create의 Stress/Capacity가 이론 RPM/생성 RPM 절댓값으로 배율 계산
- 과부하 시 Create `getSpeed()`가 0 반환
- Aeronautics가 회전 속도를 보간해 목표 속도에 접근
- Sable 2.0.6 API가 기압/상대 기류를 반영해 힘을 계산하고, SubLevel에 힘을 적용

**게임 내에서 아직 미검증**
- 동일 RPM에서 돛 수별 실제 가속도 측정
- 과부하 진입/해제 시 감속·재가속 시간 측정
- Sable 2.0.6 런타임에서 Aeronautics 1.3.3의 실제 물리 결과 비교
- 프로펠러 위치별 힘 적용점에 따른 선박 회전 차이 측정

### 코드 근거

Aeronautics:
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/blocks/propeller/bearing/propeller_bearing/PropellerBearingBlockEntity.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/index/AeroBlocks.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/config/server/AeroPhysics.java

Create:
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/kinetics/KineticNetwork.java
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/content/kinetics/base/KineticBlockEntity.java
- https://github.com/Creators-of-Create/Create/blob/mc1.21.1-6.0.10/src/main/java/com/simibubi/create/api/stress/BlockStressValues.java

Sable 2.0.6:
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/api/block/propeller/BlockEntityPropeller.java
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/api/block/propeller/BlockEntitySubLevelPropellerActor.java

### 다음 조사
1. 프로펠러 베어링과 일반/안산암/스마트 프로펠러의 추진력 계산을 비교
2. 자이로스코픽 프로펠러 베어링이 기본 프로펠러 베어링과 어떻게 다른지 추적
3. 날개 배치와 PropellerLayer가 실제 엔티티 밀침 영역에 미치는 영향 확인


## 프로펠러 베어링 2종과 회전 베어링의 구분 (한국어 인게임 명칭 확인)

**조사 기준:** Minecraft 1.21.1 / Aeronautics·Simulated 소스 기준점 `900122e`. 한국어 이름은 같은 기준점의 `ko_kr.json`에서 확인했다.

### 인게임 블록 이름
- **프로펠러 베어링** (`block.aeronautics.propeller_bearing`): 기본 Create 기계 베어링 계열 구조물 조립에 Aeronautics의 추진력 계산·물리 힘 적용을 결합한 장치.
- **자이로 프로펠러 베어링** (`block.aeronautics.gyroscopic_propeller_bearing`): 프로펠러 베어링을 상속하고, 추력 방향을 물리 구조물의 중력 방향에 맞춰 기울이는 자세 보정 기능을 추가한 장치.
- **회전 베어링** (`block.simulated.swivel_bearing`): Aeronautics가 의존하는 Simulated 모듈의 물리 SubLevel 회전 장치. 일반 Create 기계 베어링이나 프로펠러 베어링과는 다른 장치.
- **회전 베어링 연결 블록** (`block.simulated.swivel_bearing_link_block`): 회전 베어링과 물리 구조물 사이의 연결에 사용되는 별도 블록.

위 번역은 해당 버전 저장소의 한국어 언어 파일에 실제로 등록된 문자열이다. 설명용으로 임의 번역한 이름이 아니다.

### 프로펠러 베어링의 구동·추진 흐름
- `PropellerBearingBlockEntity`는 Create `MechanicalBearingBlockEntity`를 상속한다. 따라서 기본 기계 베어링의 회전 구조물 조립/분해 틀을 기반으로 하되, 일반 기계 베어링의 이동 모드 선택 UI를 제거하고 추력 방향 선택 기능을 추가한다.
- 조립 시 `BearingContraption`을 구성하고, 프로펠러용 구조물 플래그를 설정한 뒤 구조물 블록을 월드에서 제거하고 `PropellerBearingContraptionEntity`를 생성한다.
- 조립된 구조물에서 `WINDMILL_SAILS` 태그에 속하는 블록을 찾아 유효 날개 파워를 합산한다. 각 해당 블록은 현재 구현에서 1 파워로 계산된다. 복사 패널은 저장된 재질 블록 상태를 확인해 태그 판정한다.
- 원시 추력은 `totalSailPower^{1.5} × directionIndependentSpeed × propellerBearingThrustConfig` 구조다. 기류는 `sqrt(totalSailPower) × directionIndependentSpeed × airflowConfig` 구조다. 실제 물리 힘은 Sable 쪽 상대 기류·기압 계산을 거치므로 이 식만으로 최종 가속도를 바로 계산하면 안 된다.
- 날개 수가 많을수록 목표 회전 속도에 도달하는 보간 비율을 `0.4 / sqrt(totalSailPower)`로 낮춘다. 즉 큰 프로펠러가 같은 속도 변화에 더 천천히 반응하도록 구현돼 있다.
- 기본 Stress Impact는 조립된 날개 수에 비례해 계산되며, 최소 2개로 보정한다. 이는 회전 속도 자체나 실제 추력 공식과 별개의 부하 계산이다.

### 자이로 프로펠러 베어링의 추가 기능
- `GyroscopicPropellerBearingBlockEntity`는 `PropellerBearingBlockEntity`를 상속하므로 일반 프로펠러 베어링의 날개 탐색·회전·추력 기반을 공유한다.
- 추가 핵심은 `tiltVector`와 회전 사원수(`tiltQuat`)를 유지하며, Sable이 제공하는 중력 벡터와 물리 SubLevel의 자세를 바탕으로 목표 추력 방향을 계산한다는 점이다.
- 추력 방향은 베어링의 원래 정면 방향에서 최대 12도 원뿔 범위로 제한된다. 목표 방향으로 한 번에 순간 이동하지 않고 매 틱 최대 변화량을 제한해 부드럽게 따라간다.
- 레드스톤 신호가 들어오면 목표 방향을 베어링 원래 방향으로 강제해 기울기를 복귀시킨다. 한국어 언어 파일의 설명도 신호가 기울기를 0으로 재설정한다고 안내한다.
- 물리 틱에서는 현재 기울기 벡터를 갱신한 뒤, 활성 상태라면 상속된 프로펠러 힘 적용 함수를 호출한다. 따라서 자이로 장치는 단순히 모델만 기울이는 장식이 아니라, 실제 힘의 방향도 함께 제어하는 구조다.

### 설계 관점에서의 차이
| 블록 | 핵심 역할 | 동작 기반 |
|---|---|---|
| 프로펠러 베어링 | 구조물을 회전시키고 추진력 생성 | Create 기계 베어링 구조물 + Aeronautics 추진 |
| 자이로 프로펠러 베어링 | 추진력 생성과 추력 방향 자동 기울기 보정 | 프로펠러 베어링 기능 + 중력 방향 추종 |
| 회전 베어링 | 물리 SubLevel을 회전 연결 | Sable 물리 제약 + Simulated 동력 연결판 |

**주의:** 여기서 회전 베어링은 프로펠러 베어링의 다른 이름이 아니다. 세 블록은 용도와 내부 구현이 다르다.

### 코드 및 번역 근거
- Aeronautics `PropellerBearingBlockEntity.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/blocks/propeller/bearing/propeller_bearing/PropellerBearingBlockEntity.java
- Aeronautics `GyroscopicPropellerBearingBlockEntity.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/blocks/propeller/bearing/gyroscopic_propeller_bearing/GyroscopicPropellerBearingBlockEntity.java
- Simulated `SwivelBearingBlockEntity.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/swivel_bearing/SwivelBearingBlockEntity.java
- Simulated 한국어 번역: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/simulated/common/src/main/resources/assets/simulated/lang/ko_kr.json
- Aeronautics 한국어 번역: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/aeronautics/common/src/main/resources/assets/aeronautics/lang/ko_kr.json


## 2026-12-08 후속 조사: 자이로 프로펠러 베어링의 방향 제어와 한계

**대상 코드:** Aeronautics/Simulated 기준점 `900122e` (프로펠러 베어링 구현 및 한국어 언어 파일), 보조 수학 함수는 `1080f2a98658bd4444586c5b8fd2d7776eadb4ab`. 사용자 기준 게임 버전 1.21.1. 실제 게임 조작/물리 실험은 수행하지 않았고 코드와 Ponder 장면을 대조했다.

### 1. 자이로 장치는 프로펠러 베어링의 추진 기반을 상속한다
`GyroscopicPropellerBearingBlockEntity`는 `PropellerBearingBlockEntity`를 상속한다. 별도 추진력 계산기를 새로 구현한 것이 아니라, 부모 클래스의 회전 속도·날개 수·추력·기류·힘 적용 기능을 그대로 이용하고, 추력 방향 제어 계층을 추가한다.

따라서 자이로 장치를 일반 프로펠러 베어링과 비교할 때 핵심 차이는 '추진력의 기본 공식'이 아니라 '추력 방향을 물리 구조물 자세에 따라 자동 조절하는 기능'이다.

### 2. 방향 목표는 물리 구조물의 중력 벡터에서 계산한다
매 블록 엔티티 틱과 물리 틱에서 다음 정보를 사용한다.
- 베어링 블록의 설치 방향을 `blockNormal`로 보관
- 블록 위치를 SubLevel 밖 월드 위치로 투영해 해당 위치의 중력 벡터를 조회
- 중력 벡터의 반대 방향을 계산
- 물리 SubLevel의 현재 자세(`logicalPose().orientation()))를 이용해 목표 벡터를 SubLevel 로컬 좌표로 변환
- 현재 기울기 벡터(`tiltVector`)를 목표 방향 쪽으로 이동

즉 단순히 월드의 위쪽(+Y)만 고정해서 바라보는 방식이 아니다. 해당 위치에서 적용되는 중력과 물리 구조물의 회전을 고려한다.

### 3. 기울기 범위는 설치 방향에서 최대 12도
`SimMathUtils.clampIntoCone` 구현을 확인했다. 입력 벡터를 지정 축 주변 원뿔 안으로 제한하며, 원뿔 축과 결과 벡터 사이의 최대 각도를 인수로 받는다. 자이로 베어링은 `Math.toRadians(12)`를 전달한다.

따라서 제어 방향은 베어링 설치 방향(`blockNormal`)에서 최대 12도 범위로 제한된다. 넓은 각도로 방향을 바꾸는 짐벌이나 조향 베어링이 아니다. 장치의 기본 방향 자체를 크게 변경하려면 설치 방향을 바꾸는 설계가 필요하다.

### 4. 방향 변경은 순간 회전이 아니라 단계적으로 진행된다
`setTilt`는 목표 벡터와 현재 벡터의 차이를 계산하고, 차이가 허용 변화량보다 크면 정규화한 차이 방향으로 최대 변화량만큼만 이동한다.
- 일반 블록 틱 경로의 최대 변화량: `0.05`
- 물리 틱 경로: `0.05 × physicsTimer`를 변화량 인수로 전달
- `physicsTimer`는 블록 틱에서 0으로 초기화되고, 각 물리 틱에서 `timeStep × 20`씩 누적된다.

여기서 0.05는 각도 0.05도나 고정된 초당 회전 속도가 아니라, 정규화 방향 벡터의 단계 변화량이다. 따라서 실제 반응 시간은 물리 틱 빈도, timeStep, 현재 속도, 조립/분해 상태에 영향을 받는다. 이를 단순히 '초당 몇 도'로 환산할 근거는 아직 없다.

물리 틱에서는 현재 `tiltVector`를 임시 `PHYSICS_THRUST` 벡터로 복사해 별도로 보정한 뒤 힘 적용에 사용한다. 물리 틱에서 임시 벡터가 조정되는 것과 블록 엔티티 틱에서 저장된 `tiltVector`가 갱신되는 경로를 구분해야 한다.

### 5. 회전 속도와 조립 상태가 방향 추종량에 영향을 준다
`getLerpDistance()`의 코드:
- 이동 Contraption이 없으면 기본 보간량 0
- `abs(getSpeed()) < 1`이면 보간량에 현재 속도 절댓값을 곱함
- 분해 감속 중이면 남은 감속 시간 비율을 추가로 곱함

그 후 목표 방향을 설치 방향(`blockNormal`) 쪽으로 다시 보간한다. 코드상 다음과 같이 해석된다.
- 구조물이 조립되지 않았으면 목표 방향은 설치 방향으로 돌아간다.
- 회전 속도가 1보다 작으면 중력 방향 추종량이 속도에 따라 줄어든다.
- 분해 감속 중에는 감속 진행에 따라 방향 추종량도 줄어든다.

이는 자이로 장치가 구조물과 분리된 상태에서도 계속 중력 방향을 자유롭게 따라가는 장치가 아님을 보여준다.

### 6. 레드스톤은 추진 정지가 아니라 기울기 복귀 명령
`updateSignal()`은 베어링 위치에 인접한 레드스톤 신호가 있는지 `level.hasNeighborSignal(worldPosition)`로 확인한다.
신호가 들어오면 `setTilt`에서 목표 방향을 `blockNormal`로 강제한다. 이후 단계 변화 제한을 거쳐 설치 방향으로 돌아간다.

중요한 구분:
- 레드스톤 신호가 프로펠러 회전 속도를 0으로 만드는 코드가 아니다.
- 프로펠러 추진력을 끄는 별도 조건도 아니다.
- 자이로 기울기만 설치 방향으로 복귀시키는 제어 입력이다.
- 복귀도 `setTilt`의 단계 변화 제한을 거치므로 즉시 순간 복귀라고 단정하면 안 된다.

한국어 Ponder 설명은 '레드스톤 신호를 주면 기울기가 0으로 재설정'된다고 표현하지만, 구현상 목표값을 기본 방향으로 지정하는 것이며 단계적으로 접근한다.

### 7. 공식 Ponder 예시와 실제 코드의 연결
한국어 Ponder 번역 및 장면 코드에서 다음 활용을 확인했다.
- **헬리콥터 안정화:** 일반 프로펠러 베어링이 적합하지 않을 수 있는 상황에서 자이로 프로펠러 베어링으로 프로펠러가 수직 상태를 유지하도록 돕는 예시.
- **거꾸로 설치한 베어링으로 상부가 무거운 구조물 안정화:** 아래 방향으로 설치한 자이로 프로펠러 베어링을 이용해 상단이 무거운 구조물을 안정화하는 장면.
- **레드스톤 제어:** 원치 않는 방향 기울기를 기본 방향으로 되돌리는 예시.
- **기압 영향:** 자이로 프로펠러 베어링도 기압의 영향을 받는다고 안내한다. 방향 안정화 기능이 공기 압력/추력 크기와 무관한 것은 아니다.

Ponder는 공식 프로젝트의 사용 예시이지만, 장면 연출만으로 모든 구조물 형상과 물리 조건에서 같은 안정화 성능이 보장된다고 볼 수는 없다.

### 8. 실용 설계 결론과 미확인 사항
**코드 및 Ponder로 확인**
- 자이로 장치는 일반 프로펠러 베어링의 추진 기반을 상속한다.
- 중력 방향을 SubLevel 로컬 좌표로 변환해 추력 방향 목표를 구한다.
- 설치 방향에서 최대 12도 범위로 기울기를 제한한다.
- 회전 속도, 조립 상태, 분해 감속 상태가 추종량에 영향을 준다.
- 레드스톤은 추진 정지가 아니라 기울기 기본 방향 복귀에 사용된다.
- 공식 Ponder에는 헬리콥터 및 상부가 무거운 구조물 안정화 예시가 있다.

**게임 내 실험 미확인**
- 실제 환경에서 12도 한계에 도달하는 정확한 시간
- 구조물 회전/진동 중 추종이 얼마나 안정적인지
- 프로펠러 위치와 날개 수에 따른 안정화 성능 차이
- 레드스톤 신호 인가/해제 후 실제 복귀 시간
- 중력 방향이 기본 설치 축과 크게 어긋나는 상황에서 실제 게임 내 결과

### 코드 및 공식 번역 근거
- `GyroscopicPropellerBearingBlockEntity.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/blocks/propeller/bearing/gyroscopic_propeller_bearing/GyroscopicPropellerBearingBlockEntity.java
- `GyroscopicPropellerBearingBlock.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/blocks/propeller/bearing/gyroscopic_propeller_bearing/GyroscopicPropellerBearingBlock.java
- `SimMathUtils.java` (`clampIntoCone`): https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/simulated/common/src/main/java/dev/simulated_team/simulated/util/SimMathUtils.java
- `PropellerScenes.java`: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/1080f2a98658bd4444586c5b8fd2d7776eadb4ab/aeronautics/common/src/main/java/dev/eriksonn/aeronautics/content/ponder/scenes/PropellerScenes.java
- 한국어 Ponder/블록 이름: https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/900122e/aeronautics/common/src/main/resources/assets/aeronautics/lang/ko_kr.json
