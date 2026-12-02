# 표성중 | 제조 현장의 데이터를 업무 시스템으로 연결하는 개발자

요구사항 분석부터 화면, API, DB 설계까지 직접 맡아 설비 관제와 자재 관리 같은 제조 업무 시스템을 만들었습니다.



## Projects

| 프로젝트 | 내용 | 내가 한 일 |
| --- | --- | --- |
| **[FactoryEye](https://github.com/sleeping-6eauty/BS-SCADA)**<br>2026.05 · 4인 | 자동차 차체 공정 설비 관제 시스템 | 설비 데이터 생성(Node-RED), 알람 관리 API, RAG·LLM 기반 분석 메일 자동화 |
| **[Auto BOM Inventory](https://github.com/sleeping-6eauty/auto-bom-inventory)**<br>2026.04 · 4인 | BOM 기반 자재·재고 관리 시스템 | 요구사항 분석, 가격·재고 DB 설계, 자재 관리 화면·API 개발 |
| **[Digital Twin](https://github.com/sleeping-6eauty/Digital-Twin-Project)**<br>2026.06 · 4인 · 팀장(PM) | UE5 차체 공정 디지털트윈 | 공정 흐름 로직 설계, UE5 로봇 애니메이션, MQTT 연동, 기능 통합 |

### FactoryEye
<img width="1919" height="1079" alt="스크린샷 2026-12-02 180437" src="https://github.com/user-attachments/assets/a5578ce5-cbe9-4732-ae53-6f73bdc1b729" />

`Spring Boot` `MyBatis` `MySQL` `Vue` `MQTT` `Node-RED` `Qdrant` `Gemini`

- 설비 7종의 가상 데이터를 Node-RED로 생성해 MQTT로 1초마다 실시간 갱신
- 30초마다 건강 점수가 기준보다 낮은 알람을 찾아 담당자별 분석 메일 발송, 이미 보낸 알람은 제외해 중복 방지, 매일 08:30 일일 요약 메일
- 과거 해결 알람을 벡터 DB에서 검색(RAG)해 LLM으로 원인·조치 분석, LLM이 응답하지 않으면 규칙 기반 조치만 담아 메일이 항상 나가도록 설계
- 일·주·월 알람 통계 SQL 작성, MockMvc 테스트 수정, Postman으로 API 점검

**트러블슈팅** · Postman 테스트 중 통계 API 오류를 발견해 쿼리와 DB 컬럼 불일치를 추적·수정

### Auto BOM Inventory
<img width="1919" height="868" alt="579060511-79d3051e-0430-4f71-b50f-03c98a7e2255" src="https://github.com/user-attachments/assets/8e4648fa-bf8f-47e9-8d8a-00b7e276b363" />

`Vue 3` `Spring Boot` `MyBatis` `MySQL`

- 페이지별 요구사항을 정리하고 자재 관리 화면(Vue)부터 API(Spring), 테이블까지 구현
- 재고를 덮어쓰지 않고 시점별로 쌓아, 입출고 이력을 SQL 윈도 함수(LAG)로 계산
- 입고·출고·조정 유형 검증, `@Transactional` 처리, 0 미만 재고 거부

**트러블슈팅** · 재고 실사 결과를 반영할 수단이 없어 화면과 API를 입고·출고·조정으로 재설계했고, 테스트 중 조정 이력이 '출고'로 기록되는 오류를 발견해 저장 시점에 유형을 기록하도록 수정

### Digital Twin
<img width="1113" height="588" alt="image" src="https://github.com/user-attachments/assets/1ef5656e-068d-44e8-86a4-870940f46cea" />

`Unreal Engine 5` `Blueprint` `MQTT` `Node-RED` `MySQL`

- 팀장(PM)으로 일정·역할을 관리하고, 팀원별 기능을 하나의 공정 흐름으로 통합
- Node-RED 명령과 UE 설비의 완료 이벤트가 MQTT로 오가는 이벤트 기반 공정 설계
- 스테이션 상태 흐름(부품 요청 → 조립 → 용접 → 완료)과 조립·용접 로봇 애니메이션 구현

**트러블슈팅** · 작업이 끝나기 전에 컨베이어가 움직이는 문제를 모든 스테이션의 완료 이벤트를 확인한 뒤에만 움직이도록 바꿔, 차체 여러 대가 동시에 흘러도 공정 순서가 지켜지게 함

## Tech Stack

| 분야 | 기술 |
| --- | --- |
| Backend | `Java` `Spring Boot` `MyBatis` |
| Database | `MySQL` |
| Frontend | `Vue.js` |
| IoT | `MQTT` `Node-RED` |
| Digital Twin | `Unreal Engine 5` `Blueprint` |
| AI 응용 | `RAG` `LLM` `Vector DB (Qdrant)` |
| AI 개발 도구 | `Claude Code` `Codex` |
| 협업 | `Git/GitHub` |

## Education

- 정보통신공학과 졸업 (2019.03 ~ 2025.02)
- 현대오토에버 모빌리티 SW스쿨 스마트팩토리 3기 수료 (2025.12 ~ 2026.06)

## Certifications

- 정보처리기사
- SQLD
- TOEIC Speaking IH (2025.06 ~ 2027.06)
