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
