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

