# 02. Create 레드스톤 시스템

**상태:** 조사 항목 및 과거 코드 관찰 메모. 구현 재검증 필요.

## 중요도
레드스톤 입력·출력, 신호 전달, 타이밍 및 제어 장치는 회전 동력 시스템과 동등한 핵심 연구 분야입니다. Aeronautics 구조물의 제어와 자동화에 직접 활용할 수 있는지 확인합니다.

## Aeronautics 관련 과거 코드 조사 메모
이전 대화에서 Simulated/Aeronautics 소스 코드의 등록 항목으로 다음 영문 이름이 보고되었습니다.
- Redstone Accumulator
- Redstone Inductor
- Modulating Linked Receiver
- Directional Linked Receiver
- Throttle Lever
- Velocity Sensor

이 목록과 실제 게임 등록 여부, 한국어 현지화 명칭은 현재 문서 작성 시점에 재검증하지 않았습니다.

## 무선 레드스톤 링크 관련 과거 설명
과거 대화에서는 Ponder 장면 코드에 다음 설명이 있었다고 보고되었습니다.
- 가까운 거리에서는 최대 신호 강도
- 최소·최대 거리 사이에서 거리에 따라 신호 강도 변화
- 최대 거리를 넘으면 수신 불가
- 주파수 일치 조건
- 방향성 수신기는 송신기 방향/각도 고려

이는 과거의 설명 기록일 뿐, 실제 구현 코드의 신호 계산과 일치하는지 확인이 필요합니다. Ponder 설명과 런타임 구현을 구분합니다.

## 다음 조사
1. Create의 레드스톤 링크·펄스·입출력 동작
2. Aeronautics/Simulated의 레드스톤 블록 등록 및 구현
3. 송신·수신 거리, 감쇠, 주파수, 방향 판정의 코드 경로
4. 신호가 물리 구조물의 조립·분리·제어에 미치는 영향
5. 레드스톤 신호 단절이 구조물 분리를 유발하는지 여부
6. 센서·속도 센서 및 조절 장치의 실제 출력 조건과 타이밍

## 검증할 사용자 관찰
- 레드스톤 신호를 끊어도 물리 구조물이 분리되지 않는 것 같다는 관찰이 있음. 이를 전제로 삼지 말고 정확한 코드와 재현 조건으로 확인합니다.


---

## 2026-12-08 조사 기록: Simulated 레드스톤 부품의 실제 계산

**조사 기준 및 주의:** Simulated-Project의 현재 기본 브랜치 소스에서 구현을 확인했습니다. 저장소 빌드 설정은 Minecraft 1.21.1 / Simulated 1.3.3 / Create 6.0.10-280을 가리키지만, 확인 당시 Sable 의존성은 2.0.4-37입니다. 사용자의 런타임 Sable 2.0.6과 완전히 일치하지 않으므로 아래 내용은 해당 소스 스냅샷의 코드 사실이며, 2.0.6 런타임 실험으로 검증한 결과는 아닙니다.

### 1. Redstone Accumulator

확인 파일: RedstoneAccumulatorBlock.java, RedstoneAccumulatorBlockEntity.java

코드에서 확인한 동작:
- 뒤쪽 입력이 켜져 있으면 내부 출력값을 1 증가시킵니다.
- 좌우 측면 입력 중 하나라도 켜져 있으면 내부 출력값을 1 감소시킵니다.
- 뒤쪽과 측면 입력이 동시에 켜져 있으면 해당 틱에서 즉시 반환하므로 값을 변경하지 않습니다.
- 어느 입력도 없으면 지연 카운터를 0으로 되돌립니다.
- 입력 지연값은 2틱부터 72,000틱(게임 시간 기준 1시간)까지 설정 가능하고 기본값은 10틱입니다.
- 설정된 지연 간격마다 한 단계씩 값이 변하며, 출력값은 0~15로 제한됩니다.
- 반전 상태에서는 실제 레드스톤 출력이 내부값이 아니라 15 - 내부값이 됩니다.
- 출력은 블록의 정면 방향으로 제공됩니다.

실용적 해석:
- 단순 입력 감지기가 아니라, 뒤쪽 신호로 값을 올리고 옆 신호로 값을 내리는 단계식 아날로그 카운터/조절기로 활용할 수 있습니다.
- 입력이 계속 유지되면 한 번만 변하는 것이 아니라 설정 간격마다 반복해서 증가 또는 감소합니다. 펄스 한 번당 한 단계만 원한다면 입력 펄스 설계를 별도로 해야 합니다.
- 양쪽 입력이 동시에 들어오면 어느 한쪽을 우선 선택하는 것이 아니라 변화가 멈춥니다.

### 2. Redstone Inductor

확인 파일: RedstoneInductorBlockEntity.java

코드에서 확인한 동작:
- 후면에서 읽은 현재 입력 강도와 내부 출력 강도를 비교합니다.
- 지연값이 0보다 크면, 설정된 간격이 지날 때마다 출력값을 입력값 쪽으로 1단계씩 이동시킵니다.
- 입력값보다 출력값이 크면 1 감소, 작으면 1 증가합니다. 따라서 입력을 따라가되 한 번에 목표값으로 점프하지 않습니다.
- 지연값이 0이면 완전한 즉시 전달이 아니라 내부 카운터가 2를 초과할 때 입력값을 복사합니다. 코드상 대략 3틱 단위 갱신입니다.
- 출력값이 바뀌면 정면 방향 이웃 갱신과 데이터 전송을 수행합니다.
- 출력 표시/반전 옵션이 있으며, 지연값 0은 복사 또는 반전 모드로 표시됩니다.

실용적 해석:
- 지연값을 크게 주면 입력 변화에 천천히 따라가는 신호 완충기/램프처럼 쓸 수 있습니다.
- Accumulator와 달리 입력 강도 자체를 목표값으로 삼아 한 단계씩 추종합니다.
- 지연값 0도 게임 틱 기준의 갱신 지연이 있으므로 완전히 같은 틱에 전달된다고 이해하면 안 됩니다.

### 3. Directional Linked Receiver

확인 파일: AbstractLinkedReceiverBlockEntity.java, DirectionalLinkedReceiverBlockEntity.java, DirectionalLinkedReceiverBlock.java

코드에서 확인한 동작:
- Create Redstone Link 네트워크에서 현재 수신기의 주파수 키와 일치하는 링크 집합을 가져옵니다.
- 송신기와 수신기 위치를 비교할 때, 물리 구조물(SubLevel)에 속한 경우 각각의 논리 자세(pose)를 이용해 월드 좌표로 변환합니다.
- 상대 위치를 수신기 자신의 로컬 방향으로 다시 변환한 뒤 방향성 수신기의 계산에 전달합니다.
- 송신기가 설정된 링크 거리(linkRange)보다 멀면 신호 0입니다.
- 수신기 정면 방향의 내적값이 음수이면 후방이므로 신호 0입니다.
- 정면 축에 가까울수록 신호가 강하고, 측면으로 비껴갈수록 약해집니다. 계산은 ceil(clamp((2 * asin(dot) / PI), 0, 1) * transmittedStrength)입니다.
- 일치 주파수 송신기가 여러 개면 각 송신기에서 계산한 값 중 가장 큰 수신 강도를 선택합니다.
- 구현상 거리 제한은 있지만, 이 클래스의 수신 강도 계산에는 거리 증가에 따른 연속 감쇠 항이 없습니다. 방향각 감쇠와 최대 거리 초과 차단을 구분해야 합니다.
- 수신 신호는 매 서버 틱 갱신되며, 0 초과 여부에 따라 POWERED 상태를 갱신하고 이웃 블록 업데이트를 발생시킵니다.

실용적 해석:
- 방향성 수신기는 단순히 앞에 있는 송신기만 감지하는 이진 장치가 아닙니다. 정면에서 벗어나는 각도에 따라 아날로그 신호가 감소합니다.
- 물리 구조물에 장착된 송수신기는 좌표 변환 경로를 거치므로, 정지 월드의 단순 블록 좌표만으로 거리·방향을 추측하면 안 됩니다.
- 여러 송신기가 같은 주파수를 사용하면 가장 강한 수신 결과가 선택됩니다.

### 4. 아직 확인하지 않은 부분
- 위 구현들이 사용자의 정확한 Sable 2.0.6 환경에서 동일하게 동작하는지에 대한 게임 내 재현 테스트
- Redstone Accumulator의 입력 방향/반전 상태 조합별 전체 진리표와 경계 상황
- Directional Linked Receiver의 설정 최대 거리 값 및 다른 링크 장치와의 조합
- Create 기본 Redstone Link 송신 측의 주파수/송신 강도 산정 전체 경로
- 이 부품들의 출력이 물리 구조물 조립·분리 조건에 직접 연결되는지 여부

### 코드 근거 링크
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/redstone_accumulator/RedstoneAccumulatorBlock.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/redstone_accumulator/RedstoneAccumulatorBlockEntity.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/redstone_inductor/RedstoneInductorBlockEntity.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/AbstractLinkedReceiverBlockEntity.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/directional_receiver/DirectionalLinkedReceiverBlockEntity.java


---

## 2026-12-08 조사 기록: Create 기본 레드스톤 링크의 송신·주파수·네트워크 계산

**조사 기준:** Create 공식 저장소의 Minecraft 1.21.1 / Create 6.0.10 릴리스 커밋 `ac0c444d9828da3453ae8cc65338e8de063286fb`에서 코드를 확인했습니다. Aeronautics/Simulated 쪽은 기본 브랜치의 현재 소스를 확인했으며, 해당 소스의 Sable 의존성은 사용자의 런타임 2.0.6과 다를 수 있습니다. 아래는 코드 판독 결과이며 실제 게임 실험 결과가 아닙니다.

### 1. 기본 레드스톤 링크 송신 강도

확인 파일: `RedstoneLinkBlock.java`, `RedstoneLinkBlockEntity.java`, `LinkBehaviour.java`

- 송신 모드 링크는 주변 6방향 이웃의 레드스톤 신호를 조사해 가장 강한 값을 선택합니다.
- 추가로 링크가 붙어 있는 면의 반대 방향을 제외한 방향들에 대해 위쪽 방향 기준 신호도 확인합니다. 따라서 단순히 레드스톤 가루가 직접 닿는 한 방향만 읽는 구조가 아닙니다.
- 송신 강도는 0~15 정수입니다. 송신기 자체의 POWERED 상태는 신호가 0보다 큰지 여부를 표시할 뿐, 실제 전달 강도는 BlockEntity의 transmittedSignal에 저장됩니다.
- Factory Panel 지원 신호가 존재하면 일반 주변 입력과 비교해 더 큰 값을 송신합니다. 패널 상태가 아직 로드되지 않아 판정이 null이면 잘못된 0 송신으로 덮어쓰지 않도록 갱신을 보류합니다.
- 수신 모드 링크는 송신 강도를 네트워크에 제공하지 않습니다. `LinkBehaviour.getTransmittedStrength()`는 TRANSMIT 모드가 아니면 0을 반환합니다.
- 수신 모드 링크의 레드스톤 출력은 수신 강도이며, 블록의 정면(FACING) 쪽으로 직접 신호를 제공합니다.

### 2. 주파수 키

확인 파일: `LinkBehaviour.java`, `RedstoneLinkNetworkHandler.java`

- 링크의 두 주파수 슬롯은 각각 Frequency 객체로 변환되고, 두 값을 묶은 Couple이 네트워크 키가 됩니다.
- 빈 슬롯은 EMPTY Frequency입니다. 따라서 두 슬롯이 모두 비어 있는 링크도 같은 빈 주파수 조합을 공유합니다.
- Frequency.equals/hashCode 구현에서 비교하는 핵심은 아이템 객체의 동일성과 염색 색상 값입니다.
- 아이템의 다른 데이터 구성요소는 Frequency.equals 비교에 포함되지 않습니다. 따라서 이름표로 바꾼 이름이나 염색 색상 이외의 커스텀 데이터가 주파수를 별도로 나눈다고 단정할 수 없습니다.
- 슬롯 변경 처리에서는 ItemStack의 아이템 및 구성요소를 비교해 네트워크 재등록 여부를 결정하지만, 최종 Frequency 키의 equals는 아이템과 염색 색상만 비교합니다.
- 두 슬롯을 묶는 Couple의 내부 동등성 구현은 별도 확인 항목으로 남깁니다. 슬롯 순서가 무시된다고 또는 반드시 구분된다고 아직 단정하지 않습니다.

### 3. 네트워크 관리 및 거리

확인 파일: `RedstoneLinkNetworkHandler.java`, `CLogistics.java`

- 네트워크 연결 맵은 `IdentityHashMap<LevelAccessor, ...>`입니다. 즉 LevelAccessor 객체별로 네트워크 맵을 따로 보관합니다.
- 각 LevelAccessor 안에서 주파수 키별로 링크 집합을 유지합니다.
- 링크가 초기화되면 해당 네트워크에 등록되고, 제거/언로드되면 네트워크에서 빠집니다.
- 링크 신호가 바뀌거나 링크가 추가·제거되면 `updateNetworkOf`가 호출되어 주변 링크의 신호를 다시 계산합니다.
- 거리 비교는 `from.getLocation().closerThan(to.getLocation(), linkRange)`입니다. 기본 설정값은 256블록이며 설정에서 변경할 수 있습니다.
- `closerThan`이므로 코드상 설정 거리와 정확히 같은 거리는 범위 안이 아니라 범위 밖입니다.
- 이 기본 링크 네트워크 코드에는 거리 증가에 따른 연속적인 신호 감쇠 계산이 없습니다. 범위 안이면 송신 강도 값을 유지하고, 범위 밖이면 해당 계산에서 제외합니다.

### 4. 네트워크 갱신 때 수신 강도를 계산하는 방식

`updateNetworkOf(world, actor)` 호출 경로에서 확인:
1. actor와 같은 주파수 집합을 가져옵니다.
2. 살아 있지 않은 링크는 집합에서 제거합니다.
3. actor와 거리 조건을 만족하는 링크들의 transmittedStrength 중 최댓값을 계산합니다.
4. actor 자신이 수신 모드라면 그 값을 먼저 설정합니다.
5. 같은 actor의 범위 안에 있는 다른 수신 링크에도 계산된 최댓값을 설정합니다.

중요한 해석:
- 일반적인 직접 송신/수신 상황에서는 송신 강도가 그대로 전달되며, 거리 감쇠는 없습니다.
- 계산은 단순히 특정 송신기와 특정 수신기 한 쌍의 거리만 재는 코드가 아니라, 갱신을 촉발한 actor 주변에서 같은 주파수 링크들의 송신 강도 최댓값을 계산해 주변 수신기에 적용하는 방식입니다.
- 따라서 링크가 추가·제거되거나 송신 강도가 바뀌는 상황에서 어떤 actor가 갱신을 촉발했는지에 따라 주변 링크의 값이 다시 계산됩니다. 이를 지속적으로 작동하는 다단계 중계기라고 표현하는 것은 부정확합니다. 실제 갱신 연쇄 조건은 추가 추적이 필요합니다.

### 5. Aeronautics 방향성 수신기와의 연결

확인 파일: Simulated의 `AbstractLinkedReceiverBlockEntity.java`, `DirectionalLinkedReceiverBlockEntity.java`

- 방향성 수신기는 Create의 Redstone Link 네트워크에서 자신의 주파수 키와 일치하는 링크 집합을 가져옵니다.
- 그 집합에서 송신 강도가 0보다 큰 링크만 대상으로 삼습니다.
- 수신기와 송신기 위치를 물리 구조물의 논리 자세로 월드 좌표 변환한 뒤, 수신기 자신의 로컬 방향 기준 상대 위치를 계산합니다.
- 기본 Create 링크의 거리 범위와 별개로 방향성 수신기 코드도 Create의 linkRange를 검사합니다.
- 정면 뒤쪽(dot < 0)은 0입니다. 정면 방향에 가까울수록 강하고, 옆 방향으로 갈수록 약해지는 각도 기반 계산을 적용합니다.
- 여러 송신기 중 최종 수신 강도가 가장 큰 결과를 선택합니다.
- 이 방향성 수신기 계산에는 거리 증가에 따른 연속 감쇠가 없고, linkRange 초과 시 차단만 있습니다. 따라서 기본 링크의 범위 판정과 방향성 수신기의 각도 판정을 서로 다른 단계로 이해해야 합니다.

### 6. Modulating Linked Receiver의 거리 감쇠 코드

확인 파일: `ModulatingLinkedReceiverBlockEntity.java`

- 기본 설정값은 minRange 8, maxRange 64입니다.
- 송신기와의 거리가 maxRange보다 크면 0을 반환합니다.
- minRange와 maxRange가 같으면 범위 내에서 송신 강도를 그대로 반환합니다.
- 두 값이 다르면 `clamp((distance - maxRange) / (minRange - maxRange), 0, 1)`을 송신 강도에 곱하고 올림합니다.
- 따라서 기본 설정 기준 8블록 이내에서는 최대 강도, 8~64블록 사이에서는 거리에 따라 감소, 64블록 초과에서는 0입니다.
- 방향성 수신기와 달리 이 장치에는 거리 감쇠가 실제로 구현되어 있습니다.
- 이 장치는 매 틱 수신 후보를 조사하고, 가장 가까운 송신기까지의 거리를 별도로 기록합니다. 다만 수신 강도는 가장 가까운 송신기의 거리 하나만으로 결정되는 것이 아니라 각 송신기별 계산 결과 중 최댓값을 선택하는 상위 공통 로직의 영향을 받습니다.

### 7. 물리 구조물 사이 통신에 관한 보류 사항

- Create 기본 네트워크 맵은 LevelAccessor 객체를 키로 하는 IdentityHashMap입니다.
- Aeronautics 공통 수신기 코드는 `networksIn(this.level)`로 현재 BlockEntity가 속한 LevelAccessor의 네트워크만 가져옵니다.
- 이후 SubLevel의 논리 자세를 이용해 송수신 위치를 변환하는 코드가 존재합니다.
- 그러나 이 좌표 변환 코드만으로 서로 다른 물리 엔티티/서로 다른 SubLevel의 링크가 같은 네트워크 집합에 들어간다고 결론 내릴 수 없습니다.
- 실제 Sable 2.0.6에서 서로 다른 SubLevel이 동일한 LevelAccessor를 공유하는지, 혹은 별도 LevelAccessor를 사용하는지 추가 확인해야 합니다. 이 부분은 서로 다른 물리 엔티티 간 링크 통신 가능 여부에 직접 영향을 줍니다.
- 현재 단계의 결론: 위치 변환은 확인했지만 서로 다른 물리 엔티티 간 통신 여부는 미확정입니다.

### 코드 근거

Create 6.0.10:
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/RedstoneLinkBlock.java
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/RedstoneLinkBlockEntity.java
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/LinkBehaviour.java
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/RedstoneLinkNetworkHandler.java
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/infrastructure/config/CLogistics.java

Simulated/Aeronautics:
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/AbstractLinkedReceiverBlockEntity.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/directional_receiver/DirectionalLinkedReceiverBlockEntity.java
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/modulating_receiver/ModulatingLinkedReceiverBlockEntity.java

### 다음 검증 항목
1. Sable 2.0.6에서 서로 다른 SubLevel의 LevelAccessor/네트워크 맵 분리 여부 확인
2. Redstone Link 주파수 두 슬롯의 순서가 네트워크 키에서 구분되는지 확인
3. 링크 갱신 호출이 여러 수신기에 신호를 전달하는 실제 연쇄 조건 추적
4. Create 기본 링크와 Modulating/Directional 수신기의 조합별 거리·각도 경계값 정리


---

## 2026-12-08 추가 검증: 서로 다른 Sable 물리 구조물 사이의 레드스톤 링크

**기준 버전:** Sable `mc1.21.1-2.0.6-neoforge` 브랜치의 실제 소스. Create는 Minecraft 1.21.1 / 6.0.10 기준. 아래는 코드 경로 분석이며, 게임 내 실험으로 재현한 결과는 아닙니다.

### 결론

**서로 다른 물리 구조물(SubLevel)에 있는 레드스톤 링크끼리도 통신하도록 Sable 2.0.6에 호환 처리가 구현되어 있습니다.** 따라서 앞서 남겨 둔 “서로 다른 물리 엔티티 간 링크 통신 여부”는 코드 기준으로는 가능하다는 결론으로 갱신합니다.

단, 구조물이 이동하는 동안 통신 범위가 계속 재계산되는지는 별개의 문제이며, Sable 코드에 명시적인 TODO가 남아 있어 완전한 실시간 동작은 미확정입니다.

### 근거 1: 모든 SubLevel은 부모 Level을 공유

파일: `common/src/main/java/dev/ryanhcode/sable/sublevel/SubLevel.java`

- SubLevel은 생성 시 부모 `Level` 객체를 필드 `level`에 저장합니다.
- `getLevel()`은 그 부모 Level을 그대로 반환합니다.
- 따라서 같은 차원/월드에 속한 서로 다른 SubLevel은 별도의 Minecraft Level 인스턴스가 아니라 동일한 부모 Level 객체를 공유합니다.
- 각 물리 구조물의 블록은 별도 plot에 저장되지만, SubLevel의 논리적인 월드 컨테이너는 부모 Level입니다.

### 근거 2: Create 네트워크는 부모 Level 기준으로 공유

Create 6.0.10의 `RedstoneLinkNetworkHandler`는 `LevelAccessor` 객체별 네트워크 맵을 보유합니다. Aeronautics 수신기 코드가 `networksIn(this.level)`를 호출할 때, SubLevel 소속 블록 엔티티의 level은 위에서 확인한 부모 Level입니다.

따라서 같은 부모 Level에 있는 서로 다른 SubLevel의 링크는 동일한 Create 레드스톤 링크 네트워크 맵과 주파수 집합을 조회합니다. 이전에 “LevelAccessor별 맵이므로 SubLevel마다 네트워크가 나뉠 수 있다”고 남긴 우려는 Sable의 실제 Level 구조를 고려하면 해당되지 않습니다.

### 근거 3: Sable이 Create의 링크 거리 판정을 직접 교체

파일: `neoforge/src/main/java/dev/ryanhcode/sable/neoforge/mixin/compatibility/create/redstone_links/RedstoneLinkNetworkHandlerMixin.java`

- Mixin은 Create `RedstoneLinkNetworkHandler.updateNetworkOf` 내부의 `withinRange(from, to)` 호출을 가로챕니다.
- 송신기와 수신기의 블록 좌표 중심을 구합니다.
- 각 위치가 SubLevel 안에 있으면 해당 SubLevel의 `logicalPose()`로 월드 좌표에 투영합니다.
- 투영된 두 월드 좌표 사이의 제곱 거리를 계산하고 `distanceSquared < linkRange * linkRange`로 판정합니다.
- 즉 서로 다른 물리 구조물에 있는 링크라도 실제 월드 위치 사이의 거리가 설정 범위 이내라면 범위 안으로 취급됩니다.
- 이 처리는 단순한 위치 표시나 렌더링이 아니라 Create 네트워크의 실제 링크 범위 판정 경로를 대체합니다.

Mixin 주석에 다음 TODO가 있습니다: `Handle movement when signals are active`. 따라서 링크가 활성화된 상태에서 구조물이 움직일 때 범위 판정/신호가 매 틱 자동으로 갱신된다고 단정할 수 없습니다. 네트워크 갱신을 유발하는 이벤트가 발생할 때는 새 논리 위치를 사용하겠지만, 움직임 자체가 갱신을 계속 발생시키는지는 별도 확인이 필요합니다.

### 근거 4: 방향성 수신기의 좌표 처리

Simulated의 `AbstractLinkedReceiverBlockEntity.updateSignal()`도 송신기와 수신기 각각의 SubLevel을 조회하고 논리 자세로 월드 좌표를 변환합니다. 이어 수신기 로컬 방향 기준으로 상대 위치를 변환하여 방향 판정에 사용합니다.

이는 Sable의 링크 범위 Mixin과 서로 보완되는 처리입니다.
- Create 네트워크 측: 두 링크의 실제 월드 위치로 거리 범위를 판정
- Aeronautics 방향성 수신기 측: 실제 월드 상대 위치를 수신기 로컬 방향으로 바꾸어 방향/각도 판정

### 실용적 결론과 주의

- 서로 다른 물리 구조물에 링크 송신기와 수신기를 나눠 설치하는 설계는 코드상 지원됩니다.
- 같은 차원/부모 Level 안에서 주파수가 일치해야 하며, 실제 월드 위치 사이 거리가 설정된 링크 범위 안이어야 합니다.
- 방향성 수신기는 여기에 추가로 정면 방향/각도 조건을 적용합니다.
- 구조물이 움직이는 중 신호 범위가 실시간으로 재평가되는지는 미확정입니다. Sable Mixin의 TODO 때문에 정지 상태에서의 링크 성립과 이동 중의 지속 갱신을 구분해야 합니다.
- 서로 다른 차원/부모 Level 사이의 통신은 이 코드로 지원된다고 볼 근거가 없습니다.

### 코드 근거

Sable 2.0.6:
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/neoforge/src/main/java/dev/ryanhcode/sable/neoforge/mixin/compatibility/create/redstone_links/RedstoneLinkNetworkHandlerMixin.java
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/sublevel/SubLevel.java
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/ActiveSableCompanion.java
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/api/sublevel/SubLevelContainer.java

Create 6.0.10:
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/RedstoneLinkNetworkHandler.java

Simulated/Aeronautics:
- https://github.com/Creators-of-Aeronautics/Simulated-Project/blob/main/simulated/common/src/main/java/dev/simulated_team/simulated/content/blocks/redstone/AbstractLinkedReceiverBlockEntity.java

### 남은 실험/조사

1. 정지한 서로 다른 SubLevel 두 곳에 같은 주파수의 송신기/수신기를 설치해 실제 신호 전달 확인
2. 구조물 하나를 이동시키며 신호가 거리 범위에 맞춰 끊기고 복구되는지 확인
3. 송신기/수신기 중 어느 한쪽만 이동할 때, 또는 양쪽이 함께 이동할 때 갱신 차이 확인
4. 링크가 활성화된 채 구조물이 이동한 후 다른 네트워크 이벤트(송신 강도 변화, 링크 추가/제거)가 발생하면 새 위치 기준으로 복구되는지 확인


---

## 2026-12-08 후속 조사: 움직이는 SubLevel 사이 레드스톤 링크 갱신

**기준:** Sable `mc1.21.1-2.0.6-neoforge`, Create `mc1.21.1-6.0.10` 커밋 `ac0c444d9828da3453ae8cc65338e8de063286fb`. 소스 코드 경로 분석이며 게임 내 실험 결과가 아닙니다.

### 핵심 결론

**링크 거리 계산은 SubLevel의 현재 논리 위치를 반영하지만, SubLevel이 이동한다는 사실만으로 Create 레드스톤 링크 네트워크가 매번 재계산되지는 않는 것으로 확인됩니다.** 따라서 두 배가 움직이는 동안 링크 범위에 들어오거나 벗어나는 순간 신호가 자동으로 갱신된다고 보장할 수 없습니다.

Sable의 `RedstoneLinkNetworkHandlerMixin` 클래스 주석에 명시적으로 `TODO: Handle movement when signals are active`가 있습니다. 이는 활성 신호가 있는 동안의 구조물 이동 처리가 미완성 과제로 남아 있음을 보여주는 직접적인 근거입니다.

### 1. Create 네트워크 갱신을 일으키는 이벤트

Create `RedstoneLinkNetworkHandler`:
- `addToNetwork(world, actor)`: 네트워크에 추가한 뒤 `updateNetworkOf` 호출
- `removeFromNetwork(world, actor)`: 네트워크에서 제거하고, 남은 항목이 있으면 `updateNetworkOf` 호출
- `updateNetworkOf(world, actor)`: 동일 주파수 집합을 순회하며 거리 안의 송신 강도 최댓값을 계산하고 수신 링크에 적용

Create `LinkBehaviour`:
- `notifySignalChange()`는 `updateNetworkOf(getWorld(), this)`를 직접 호출합니다.
- `initialize()`에서 링크를 네트워크에 등록합니다.
- `unload()`에서 링크를 네트워크에서 제거합니다.
- `setFrequency()`에서 주파수가 바뀌면 기존 네트워크에서 제거하고 새 네트워크에 추가합니다.
- `setReceivedStrength()`는 `newPosition`이 false면 신호 콜백을 실행하지 않고 반환합니다.

Create `RedstoneLinkBlockEntity`:
- 송신기 `transmit(int strength)`는 transmittedSignal을 변경하고 LinkBehaviour가 존재하면 `notifySignalChange()`를 호출합니다.
- 수신기 틱은 POWERED 상태 및 주변 업데이트를 처리하지만, 매 틱 네트워크 범위 계산을 새로 요청하지는 않습니다.
- 따라서 일반 송신 강도 변화, 링크 추가/제거/주파수 변경은 갱신 경로가 있지만, SubLevel pose 변화만을 감지해 네트워크를 갱신하는 호출은 이 경로에서 확인되지 않았습니다.

### 2. Sable이 교체하는 거리 계산

파일: `RedstoneLinkNetworkHandlerMixin.java`

- Mixin은 Create `updateNetworkOf` 내부의 `withinRange(from, to)` 호출을 가로챕니다.
- 각 링크의 블록 좌표 중심을 Vector3d로 변환합니다.
- Sable helper로 각 링크가 속한 SubLevel을 찾습니다.
- SubLevel에 속한 링크라면 해당 SubLevel의 `logicalPose()`로 위치를 월드 좌표로 변환합니다.
- 변환된 두 위치의 제곱 거리를 `linkRange * linkRange`와 비교합니다.

따라서 **네트워크 갱신이 실제로 호출되는 시점에는 현재 logicalPose가 거리 계산에 반영됩니다.** 하지만 위치 변동이 네트워크 갱신 호출을 자동 발생시키는 것은 아닙니다.

### 3. SubLevel pose 업데이트와 네트워크 갱신의 구분

Sable `SubLevel`은 부모 Level을 공유하며 현재 논리 자세 `pose`와 이전 틱 자세 `lastPose`를 보유합니다. `ServerSubLevel.tick()`은 부모 틱을 수행하고 경계 상자를 갱신하지만, 확인한 해당 메서드에는 Create 레드스톤 링크 네트워크 갱신 호출이 없습니다.

이 사실만으로 Sable 전체 코드 어디에도 갱신 호출이 없다고 단정할 수는 없지만, Mixin의 TODO와 Create의 실제 갱신 API 호출 구조를 함께 보면 활성 링크 이동 처리는 현재 미완성으로 보는 것이 타당합니다.

### 4. 설계상 안전한 사용법

- 두 배가 정지해 있을 때 같은 주파수 링크를 연결하는 용도는 코드상 지원됩니다.
- 두 배가 이동하며 서로의 거리 범위를 넘나드는 용도는 자동 실시간 갱신을 전제로 설계하지 않는 것이 안전합니다.
- 이동 중에도 신호가 유지되어야 하는 제어 시스템이라면 링크 거리 조건에 의존하지 않는 설계가 필요합니다.
- 송신 신호 변경이나 링크 재등록으로 네트워크가 다시 계산될 때는 새 논리 위치가 사용될 수 있습니다. 다만 이동 중 이 이벤트가 발생했을 때의 모든 동작은 게임 테스트 전까지 확정하지 않습니다.

### 5. 검증 상태

**코드로 확인**
- Sable Mixin이 Create의 링크 거리 판정을 대체합니다.
- 현재 SubLevel logicalPose를 월드 위치로 투영합니다.
- Create 네트워크 갱신은 링크 등록/해제, 주파수 변경, 송신 강도 변경 등의 이벤트에서 호출됩니다.
- Mixin에 이동 중 활성 신호 처리를 위한 TODO가 있습니다.

**아직 게임에서 확인하지 않음**
- 두 물리 배가 정지해 있을 때 실제 신호가 전달되는지
- 이동 중 범위를 벗어난 신호가 언제 끊기는지
- 이동 후 송신 강도 변화로 갱신했을 때 신호가 새 거리 기준으로 복구/차단되는지
- 두 배가 함께 움직일 때 상대 거리가 일정하면 신호가 유지되는지

### 코드 근거

Sable 2.0.6:
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/neoforge/src/main/java/dev/ryanhcode/sable/neoforge/mixin/compatibility/create/redstone_links/RedstoneLinkNetworkHandlerMixin.java
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/sublevel/ServerSubLevel.java
- https://github.com/ryanhcode/sable/blob/mc1.21.1-2.0.6-neoforge/common/src/main/java/dev/ryanhcode/sable/sublevel/SubLevel.java

Create 6.0.10:
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/RedstoneLinkNetworkHandler.java
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/LinkBehaviour.java
- https://github.com/Creators-of-Create/Create/blob/ac0c444d9828da3453ae8cc65338e8de063286fb/src/main/java/com/simibubi/create/content/redstone/link/RedstoneLinkBlockEntity.java

### 다음 확인 항목
1. Sable 2.0.6 전체 소스에서 SubLevel 이동 후 Create 네트워크를 강제로 갱신하는 별도 이벤트가 있는지 더 검색
2. 송신 신호 변화 시 이동한 구조물의 새 위치 기준으로 범위가 즉시 재계산되는지 호출 경로 검증
3. 실제 게임 테스트 절차를 구성해 정지/이동/범위 이탈/재진입을 분리 검증
