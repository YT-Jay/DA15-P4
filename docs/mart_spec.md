# 마트 명세

Service DB와 Hackle 행동 로그 분석을 위한 6개 공통 데이터마트의 구성 기준
팀원 의견과 사용자 확인 사항을 명세에 반영했으며 실제 구축 · 실행 · 검증 완료를 뜻하지 않음
담당자 · 기준 코드 위치 · 실제 연결 열 · 출력 열은 확인 후 작성

| 마트 | 한 행의 의미 | 담당자 | 기준 코드 위치 | 실제 연결 열 | 상태 |
| --- | --- | --- | --- | --- | --- |
| dim_user | 사용자 1명 | 미정 | 미정 | 미정 | 명세 반영 · 구축 미확인 |
| bridge_session_user | Hackle 세션 1개 | 미정 | 미정 | 미정 | 명세 반영 · 구축 미확인 |
| user_daily_behavior | 사용자 1명 × 날짜 1일 | 미정 | 미정 | 미정 | 명세 반영 · 구축 미확인 |
| hackle_user_event | Hackle 이벤트 1건 | 미정 | 미정 | 미정 | 명세 반영 · 구축 미확인 |
| payment_event | 결제 성공 또는 실패 이벤트 1건 | 미정 | 미정 | 미정 | 명세 반영 · 구축 미확인 |
| dim_question | 질문 ID 1개 | 미정 | 미정 | 미정 | 명세 반영 · 구축 미확인 |

## 마트별 입력과 목적

| 마트 | 주요 입력 | 목적과 관계 |
| --- | --- | --- |
| dim_user | accounts_user, accounts_group, accounts_school | 사용자 기본 정보와 현재 학급 · 학교 정보를 연결 |
| bridge_session_user | hackle_properties, accounts_user, hackle_events | Hackle session_id와 Service DB user_id의 연결 관계 정의 · hackle_events는 세션 포함 범위 검증에 사용 |
| user_daily_behavior | polls_questionset, accounts_userquestionrecord, accounts_friendrequest, accounts_pointhistory, accounts_blockrecord, polls_questionreport | 사용자의 Service DB 행동을 날짜별로 집계 |
| hackle_user_event | hackle_events, bridge_session_user | 이벤트에 연결 가능한 Service DB user_id를 결합 · bridge_session_user 결과가 선행 입력 |
| payment_event | accounts_paymenthistory, accounts_failpaymenthistory, hackle_properties | 결제 성공 · 실패 기록을 동일 구조로 통합 |
| dim_question | polls_question | 질문 ID와 질문 내용을 연결하는 기준 마트 |

표는 주요 입력 후보와 관계를 기록한 것이며 구체적인 조인 방식과 전체 실행 순서는 코드 확인 후 명시
payment_event의 hackle_properties 활용 방식도 연결 근거와 함께 구체화 필요
사용자 ID와 날짜를 서로 다른 테이블의 사건 연결 키로 자동 가정하지 않음
마트를 합칠 때는 한 행 기준과 관계를 먼저 확인

## 마트별 추가 작성 항목

실제 작업을 인수할 때 아래 항목을 마트별로 채움

- 마트 이름과 담당자
- 입력 테이블과 원본 버전
- 기준 코드 위치와 커밋
- 선행 마트와 실행 순서
- 분석 기간과 모집단
- 실제 연결 열과 원본 역할별 사용자 ID
- SQL 엔진 또는 Python 패키지
- 출력 형태와 검증 코드 위치

| 마트 | 열 이름 | 의미 | 자료형 | NULL 의미 | 단위와 시간대 |
| --- | --- | --- | --- | --- | --- |

[예시]
| 마트 | 열 이름 | 의미 | 자료형 | NULL 의미 | 단위와 시간대 |
|---|---|---|---|---|---|
| dim_user | user_id | 사용자를 식별하는 ID | BIGINT | 허용하지 않음 · 발생 시 확인 필요 | 식별자 · 시간대 해당 없음 |
| dim_user | school_id | 사용자에게 연결된 현재 학교 ID | BIGINT | 학교 정보가 없거나 연결되지 않음 | 식별자 · 가입 당시 학교로 해석하지 않음 |
| user_daily_behavior | activity_date | 행동이 발생한 분석 기준 날짜 | DATE | 허용하지 않음 · 발생 시 확인 필요 | 일 · KST 기준 |

## 연결과 시점 기준

세션은 숫자형 사용자 ID 후보의 고유 개수로 연결 상태를 판단
사용자 연결이 불가능한 Hackle 이벤트도 원본 이벤트 자체는 유지
현재 학급 · 학교 등 현재 상태를 과거 시점의 상태로 자동 해석하지 않음
시간대 · 운영 계정 · 중복 · 세션 연결의 상세 기준은 [전처리 규칙](preprocessing_rules.md)을 따름
