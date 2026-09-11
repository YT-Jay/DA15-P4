# DA15-P4

코드잇 데이터 분석 15기 Part 4 팀 프로젝트 / 익명 SNS 서비스 앱 이용패턴 분석

## 현재 상태

이 브랜치는 팀 작업용 구조와 문서 및 노트북 틀을 준비한 상태
실제 전처리 · 마트 구축 · 데이터 검증 · 분석은 아직 포함하지 않음
마트 이름 6개는 팀원이 제시한 구성을 사용하며 열과 키 및 담당자는 팀 확인 후 작성

## 구조

```text
DA15-P4/
├─ README.md
├─ .gitignore
├─ .env.example
├─ requirements.txt
├─ docs/
│  ├─ mart_spec.md
│  └─ preprocessing_rules.md
├─ notebooks/
│  ├─ 01_dim_user.ipynb
│  ├─ 02_bridge_session_user.ipynb
│  ├─ 03_user_daily_behavior.ipynb
│  ├─ 04_hackle_user_event.ipynb
│  ├─ 05_payment_event.ipynb
│  └─ 06_dim_question.ipynb
├─ sql/
│  └─ .gitkeep
└─ submission/
   └─ DA15-P4_final.ipynb
```

SQL 담당자가 실제 코드를 추가할 때 sql/마트명/ 아래에 배치
노트북 앞 번호는 정렬용이며 실행 의존 순서는 아님

## 환경 준비

1. GitHub 팀 초대를 수락하고 개인 폴더와 별도로 이 레포를 복제
2. VS Code에서 DA15-P4 폴더 전체를 열어 작업
3. 각자 Git 작성자 이름과 이메일을 확인하고 본인 정보 사용
4. 승인된 원본 데이터는 팀에서 안내한 별도 경로에서 준비
5. 실제 실행 코드가 도착하면 팀 공통 버전과 실행 순서를 아래에 기록

| 항목 | 기준 |
| --- | --- |
| Python | 공통 버전 미확정 · 아직 패키지 설치 없음 |
| MySQL | 기존 개인 환경은 8.4 계열 · 팀 공통 세부 버전 확인 필요 |
| Python 패키지 | requirements.txt에 검증한 패키지와 버전만 추가 |
| 데이터 입력 | 제공 위치 · 원본 파일명 · 체크섬 · 읽기 방법을 팀 확인 후 기록 |
| 마트 실행 순서 | docs/mart_spec.md에 선행 입력과 기준 코드 위치 기록 |

Python 사용 시작 시 각자 .venv를 만들고 선택한 환경에서 다음 명령 실행

```text
python -m pip install -r requirements.txt
```

현재 requirements.txt는 주석만 있는 준비 파일
.env.example은 비어 있는 접속 항목 예시이며 자동으로 읽히지 않음
SQLTools 접속 설정이나 Python의 환경변수 읽기는 실제 사용 시 별도 구성
비밀번호는 레포나 채팅에 기록하지 않음

### SQLTools 연결과 SQL 실행

My ex)
VS Code에서 SQLTools 선택 -> Local MySQL 연결 후 진행

원본 votes · hackle을 보존하며 결과 스키마와 실제 생성 순서는 팀 확인 후 사용
SQL 업로드는 DB 실행과 별개이며 이 초기 구조에는 자동 실행 기능 없음

## 담당자별 업로드

- Python: 해당 마트 노트북에 입력 준비 · 전처리 · 마트 생성 · 핵심 검증 · 해석 작성
- SQL: sql/마트명/에 생성 코드와 조회용 검증 SQL 작성
- SQL 파일 앞에 목적 · 입력 · 출력 · 실행 순서 · 재실행 동작 · 원본 변경 여부를 주석으로 기재
- 동일 SQL을 노트북에도 중복 작성하지 않고 mart_spec.md에 기준 코드 위치 기록
- 원본 덤프 · 사용자별 데이터 · 완성 CSV와 마트 데이터는 Git에 올리지 않음
- 개인 메모 · 회의 원본 · 비밀번호 · 노트북의 사용자별 출력도 공유 대상에서 제외
- 데이터가 필요한 경우 로컬 data/를 사용하며 Git에는 포함되지 않음

## 마트별 핵심 검증

별도 validation 파일 대신 각 마트 노트북 마지막에 검증 코드와 결과 및 해석 포함
SQL 담당자는 조회용 검증문을 함께 전달하고 통합 담당자가 최종 코랩에 연결
행 수 · 한 행 기준의 키 결측과 중복 · 자료형 · 주요 집계값을 마트별로 확인
사용자 1명당 1행인지 사용자와 날짜별 1행인지에 맞춰 키 지정
조회와 assert는 데이터를 고치지 않으며 실패하면 결과를 수정하지 말고 원인을 확인
검증 결과와 예상값은 실제 실행 근거로 기록하며 미실행 상태를 통과로 표시하지 않음

## Git 협업

최신 main → 담당자/작업명 브랜치 → 수정 → 커밋 → 푸시 → PR → 팀원 검토 → 병합
main 직접 푸시와 강제 푸시는 사용하지 않는 운영 원칙
브랜치도 팀원이 볼 수 있으므로 개인 자료 보관용으로 사용하지 않음
PR에는 변경 내용 · 실행 방법 · 확인 결과 · 남은 질문 작성
검토 후 main에 병합하며 이후 팀원은 최신 main을 가져옴
이 문서만으로 main 보호가 강제되는 것은 아니며 보호 설정은 별도
같은 노트북을 동시에 수정하지 않도록 담당자끼리 조율

## 단일 코랩 제출

submission/DA15-P4_final.ipynb 하나에 환경 준비부터 전처리 · EDA · 마트 구축과 검증 · 분석 · 해석 · 결론을 포함
작업용 코드는 각 마트에서 관리하고 통합 담당자가 기준 버전을 확인해서 필요한 코드를 제출본 셀에 포함
별도 작업 노트북 실행이나 개인 PC의 변수에 의존하지 않도록 입력 준비부터 연결
원본 데이터 제공 방법은 별도 명시하고 완성 마트만 읽는 것으로 전처리를 대신하지 않음
SQL 실행 엔진과 MySQL 문법 변환은 실제 코드로 시험한 후 결정 · 아직 DuckDB 등 설치 없음
마지막에는 새 코랩 실행 환경에서 전체 실행과 원래 마트 대비 결과 비교 필요
현재 제출 파일은 목차 틀이며 실행이나 제출 가능한 완성본이 아님




========================================================================================================


# Codeit High Project - Team 5

Codeit 고급 데이터 분석 프로젝트 5팀의 공동 분석 Repository입니다.

Service DB와 행동 로그를 기반으로 공통 데이터마트를 구축하고, Git/GitHub를 통해 팀 단위로 분석 코드를 관리합니다.

## Data Marts

1. `dim_user`
2. `bridge_session_user`
3. `user_daily_behavior`
4. `hackle_user_event`
5. `payment_event`
6. `dim_question`

자세한 Mart 정의는 `docs/mart_spec.md`를 참고합니다.

## Repository Structure

```text
docs/       데이터마트 및 전처리 기준
notebooks/  데이터마트 생성 및 검증 Notebook
sql/        데이터마트 생성에 사용하는 SQL
