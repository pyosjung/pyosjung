# 표성중 | 제조 현장의 데이터를 업무 시스템으로 연결하는 개발자

요구사항 분석부터 화면, API, DB 설계까지 직접 맡아 설비 관제와 자재 관리 같은 제조 업무 시스템을 만들었습니다.

📫 sjpyo501@naver.com

## Projects

| 프로젝트 | 내용 | 내가 한 일 |
| --- | --- | --- |
| **[FactoryEye](https://github.com/sleeping-6eauty/BS-SCADA)**<br>2026.05 · 4인 | 자동차 차체 공정 설비 관제 시스템 | 알람 관리 API 및 RAG·LLM 기반 분석 메일 자동화 개발 |
| **[Auto BOM Inventory](https://github.com/sleeping-6eauty/auto-bom-inventory)**<br>2026.04 · 4인 | BOM 기반 자재·재고 관리 시스템 | 요구사항 분석, 가격·재고 DB 설계 및 자재 관리 화면·API 개발 |
| **[Digital Twin](https://github.com/sleeping-6eauty/Digital-Twin-Project)**<br>2026.06 · 4인 · 팀장(PM) | UE5 차체 공정 디지털트윈 | 공정 흐름 로직 설계, UE5 로봇 애니메이션 및 MQTT 연동 개발 |

### FactoryEye
- 건강 점수가 기준보다 낮은 알람을 주기적으로 찾아 담당자에게 분석 메일 발송, 이미 보낸 알람은 제외해 중복 방지
- LLM 응답 실패·지연 시 규칙 기반 분석으로 대체해 메일이 항상 나가도록 설계
- 일·주·월 알람 통계 SQL 작성, API 테스트 코드 수정

### Auto BOM Inventory
- 페이지별 요구사항을 정리하고 자재 관리 화면(Vue)부터 API(Spring), 테이블까지 구현
- 재고를 덮어쓰지 않고 시점별로 쌓아, 입출고 이력을 SQL 윈도 함수로 계산
- 입고·출고·조정 유형 검증과 트랜잭션 처리, 배포 시 CORS 설정 대응

### Digital Twin
- 팀장(PM)으로 일정·역할을 관리하고, 팀원별 기능을 하나의 공정 흐름으로 통합
- Node-RED 명령과 UE 설비의 완료 이벤트가 MQTT로 오가는 이벤트 기반 공정 설계
- 스테이션 상태 흐름(부품 요청 → 조립 → 용접 → 완료)과 조립·용접 로봇 애니메이션 구현

## Tech Stack

| 분야 | 기술 |
| --- | --- |
| Backend | `Java` `Spring Boot` `MyBatis` |
| Database | `MySQL` |
| Frontend | `Vue.js` |
| IoT | `MQTT` `Node-RED` |
| Digital Twin | `Unreal Engine 5` `Blueprint` |
| AI 응용 | `RAG` `LLM` `Vector DB (Qdrant)` |
| 협업·도구 | `Git/GitHub` `Claude Code` `Codex` |

## Education

- 정보통신공학과 졸업 (2019.03 ~ 2025.02)
- 현대오토에버 모빌리티 SW스쿨 스마트팩토리 3기 수료 (2025.12 ~ 2026.06)

## Certifications

- 정보처리기사
- SQLD
