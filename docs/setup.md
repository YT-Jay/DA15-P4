# 환경 준비

## VS Code와 Git

팀 폴더 예시: C:\Projects\DA15-P4
개인 분석 폴더 전체를 복사하거나 업로드하지 않음
각 팀원은 GitHub에서 초대 수락 후 VS Code의 Git: Clone 명령으로 https://github.com/YT-Jay/DA15-P4.git 복제
VS Code에서 복제된 폴더를 열어 작업
Git 작성자 이름과 이메일은 각자 확인하며 이메일은 GitHub에 등록한 주소 또는 본인의 GitHub 비공개 이메일 사용

## SQL · MySQL

SQL 기준 도구는 MySQL과 VS Code SQLTools로 제안
기존 개인 환경은 MySQL 8.4 계열이며 팀 공통 세부 버전은 확인 후 기록
프로젝트 폴더를 먼저 열고 SQLTools의 저장된 Bootcamp Local MySQL 연결 선택
이 연결은 팀 레포에 자동 생성되지 않으므로 없는 팀원은 SQLTools에서 본인의 로컬 MySQL 연결을 등록하고 같은 이름으로 저장
비밀번호 입력을 요청하면 VS Code에서만 입력
SQL 파일을 열어 한 문장을 선택한 뒤 실행
조회 SQL은 표 형태 결과가 나오며 연결 목록이 비어 있으면 프로젝트 폴더를 열었는지와 연결 등록 여부 확인
실제 비밀번호가 포함될 수 있는 .vscode/settings.json은 공유하지 않음
DB 복원은 별도 합의된 원본으로 진행하고 이 레포 설정 과정에서 자동 실행하지 않음
votes · hackle 원본은 보존하고 결과 스키마는 팀 결정 후 별도 사용

## Python

현재 Python 실행 코드와 패키지 설치 없음
사용 시작 시 팀 공통 Python 버전과 필요한 패키지를 합의하고 requirements.txt에 검증한 버전을 추가
각자 프로젝트 내부 .venv를 만들며 가상환경은 Git에 올리지 않음
.env.example은 설정 항목 예시일 뿐이며 SQLTools나 Python이 자동으로 읽는 설정이 아님
Python DB 연결을 구현할 때 환경변수 읽기와 연결 처리를 별도 구현

## GitHub 권한

main 보호와 승인 강제는 별도 설정 필요
GitHub Free 개인 비공개 레포에서는 브랜치 보호를 지원하지 않으므로 요금제 확인 전 보호 활성화로 간주하지 않음
