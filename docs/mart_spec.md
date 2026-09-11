# 마트 명세

마트 이름은 팀원이 제시한 구성 · 정의와 담당자는 아직 미확정

| 마트 | 담당자 | 기준 코드 위치 | 선행 입력과 실행 순서 | 한 행의 의미 | 연결 키 | 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| dim_user | 미정 | 담당 언어 확정 후 기록 | 미정 | 미정 | 미정 | 틀만 준비 |
| bridge_session_user | 미정 | 담당 언어 확정 후 기록 | 미정 | 미정 | 미정 | 틀만 준비 |
| user_daily_behavior | 미정 | 담당 언어 확정 후 기록 | 미정 | 미정 | 미정 | 틀만 준비 |
| hackle_user_event | 미정 | 담당 언어 확정 후 기록 | 미정 | 미정 | 미정 | 틀만 준비 |
| payment_event | 미정 | 담당 언어 확정 후 기록 | 미정 | 미정 | 미정 | 틀만 준비 |
| dim_question | 미정 | 담당 언어 확정 후 기록 | 미정 | 미정 | 미정 | 틀만 준비 |

## 마트별 상세 작성 양식

마트 이름:
입력 테이블과 원본 버전:
기준 코드 위치와 커밋:
선행 마트와 실행 순서:
분석 기간과 모집단:
한 행의 의미와 연결 키:
원본 역할별 사용자 ID:
SQL 엔진 또는 Python 패키지:
출력 형태:
검증 코드 위치:

| 열 이름 | 의미 | 자료형 | NULL 의미 | 단위와 시간대 |
| --- | --- | --- | --- | --- |

사용자 ID와 날짜를 다른 테이블의 사건 연결 키로 자동 가정하지 않음
마트를 합칠 때는 한 행 기준과 관계를 먼저 확인



==============================================================================================================


# Data Mart Specification

Service DB와 Hackle 행동 로그를 분석하기 위한 6개의 공통 데이터마트를 구축.

## 1. dim_user

- Grain: 사용자 1명
- 주요 Source Table
  - accounts_user
  - accounts_group
  - accounts_school

사용자의 기본 정보와 현재 학급·학교 정보를 연결.

---

## 2. bridge_session_user

- Grain: Hackle Session 1개
- 주요 Source Table
  - hackle_properties
  - accounts_user
  - hackle_events (Session coverage 검증)

Hackle session_id와 Service DB user_id의 연결 관계를 정의.

---

## 3. user_daily_behavior

- Grain: 사용자 1명 × 날짜 1일
- 주요 Source Table
  - polls_questionset
  - accounts_userquestionrecord
  - accounts_friendrequest
  - accounts_pointhistory
  - accounts_blockrecord
  - polls_questionreport

사용자의 Service DB 행동을 날짜 단위로 집계.

---

## 4. hackle_user_event

- Grain: Hackle Event 1건
- 주요 Source Table
  - hackle_events
  - bridge_session_user

Hackle Event에 연결 가능한 Service user_id를 결합.

---

## 5. payment_event

- Grain: 결제 성공 또는 실패 Event 1건
- 주요 Source Table
  - accounts_paymenthistory
  - accounts_failpaymenthistory
  - hackle_properties

결제 성공·실패 기록을 동일한 구조로 통합.

---

## 6. dim_question

- Grain: Question ID 1개
- 주요 Source Table
  - polls_question

질문 ID와 질문 내용을 연결하는 Master Mart.
