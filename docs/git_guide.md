# 팀 Git 상황별 사용 가이드

필요한 상황을 목차에서 골라 사용
Git 설치 · 계정 생성 · 최초 복제 · 기본 용어 설명은 생략
GitHub 화면 이름은 영문 UI 기준이며 위치가 다르면 같은 이름의 메뉴를 찾음

## 바로가기

- [오늘 작업을 시작할 때](#start)
- [수정 중인 파일을 보존할 때](#save)
- [새 작업 브랜치를 만들 때](#new)
- [팀원이 병합한 main을 가져올 때](#main)
- [내 작업 브랜치에 최신 main을 반영할 때](#sync)
- [내 코드를 팀원에게 올릴 때](#upload)
- [웹에서 문서를 수정할 때](#web)
- [팀원 브랜치와 완성된 파일을 볼 때](#view)
- [변경 전후를 비교할 때](#diff)
- [PR을 만들고 검토 · 병합할 때](#pr)
- [이미 올린 PR을 추가 수정할 때](#update)
- [기존 의견을 남기고 새 안을 만들 때](#proposal)
- [PR 상태를 되돌릴 때](#state)
- [병합한 브랜치를 정리할 때](#cleanup)
- [오류나 충돌이 발생했을 때](#errors)

## 명령어를 실행하기 전

각자 사용하는 터미널에서 **복제한 DA15-P4 폴더**로 이동하고 실행
특정 편집기를 사용할 필요는 없음
아래 명령어는 한 문장씩 실행하고 오류가 나면 다음 명령으로 넘어가지 않음
예시의 jay/dim-user는 본인의 실제 브랜치 이름으로 바꿈

```sh
git rev-parse --show-toplevel
git remote -v
git branch --show-current
git status
```

**확인:** 프로젝트 폴더가 맞고 origin이 YT-Jay/DA15-P4를 가리키며 현재 브랜치 이름이 표시되는지 확인
원격 주소에 인증정보가 들어 있다면 화면을 공유하지 않음
GitHub 웹만 사용하는 사람은 터미널 절차 대신 웹 수정 · PR 항목을 사용

<a id="start"></a>
## 오늘 작업을 시작할 때

**목적:** 기존 작업을 보존하고 알맞은 브랜치에서 시작

1. 편집 중인 파일을 먼저 저장
2. 위 명령으로 폴더 · 원격 · 현재 브랜치 · 변경 상태 확인
3. git status에서 수정 또는 새 파일이 나오면 [작업 보존](#save)부터 진행
4. 아래 표에서 상황 선택

| 상황 | 다음 행동 |
| --- | --- |
| 새로운 작업 | [최신 main 가져오기](#main) 후 [새 브랜치 만들기](#new) |
| 기존 로컬 작업 브랜치 계속 사용 | 해당 브랜치로 이동하고 아래 절차로 원격 변경 확인 |
| GitHub에만 있는 작업 브랜치 사용 | [팀원 브랜치 보기](#view)의 로컬 절차 |
| GitHub 웹에서만 편집 | [웹 수정](#web)으로 이동 · 로컬 pull은 필요 없음 |

기존 작업을 계속할 때, 작업 상태가 깨끗하면 실행

```sh
git switch jay/dim-user
git fetch origin
git branch -vv
```

**같은 이름의 원격 브랜치가 존재하는 경우에만** 다음 실행

```sh
git pull --ff-only origin jay/dim-user
```

원격 브랜치가 아직 없으면 위 pull은 생략하고 로컬 작업을 계속
원격 브랜치가 삭제된 경우에는 병합 여부부터 확인하고 임의로 같은 브랜치를 다시 푸시하지 않음
main의 새 내용도 필요하면 [작업 브랜치 동기화](#sync)를 별도로 진행

**완료 확인:** 현재 브랜치가 본인 작업 브랜치이며 명령이 성공하거나 Already up to date가 표시됨
**주의:** 매일 무조건 새 브랜치를 만들 필요 없음 · 끝나지 않은 작업은 같은 브랜치에서 계속 진행

<a id="save"></a>
## 수정 중인 파일을 보존할 때

**먼저 확인:** 브랜치 이동 · pull · merge 전에 처리
파일 저장만으로는 커밋이 되지 않음

### 작업 브랜치에 기록할 수 있는 경우

[업로드 절차](#upload)의 파일 선택과 커밋까지 수행하면 로컬에 이력이 남음
푸시는 별도이며 임시 커밋을 만들었다고 자동 공개되지 않음
실수로 main에서 수정했다면 먼저 새 작업 브랜치로 변경을 가져갈 수 있음

```sh
git switch -c jay/rescue-work
```

성공 후 현재 브랜치와 파일 내용을 확인하고 필요한 파일만 커밋
이미 같은 이름이 있거나 이동이 거절되면 강제 전환하지 말고 다른 고유 이름 또는 원인 확인

### 아직 커밋하기 어려운 경우

```sh
git stash push -u -m "진행 중 작업 임시 보관"
git stash list
git status
```

**완료 확인:** 보관 항목이 만들어지고 작업 상태가 깨끗해짐
-u는 새 파일도 포함하지만 .gitignore로 제외된 파일과 편집기에 저장하지 않은 내용은 보관하지 않음
비밀번호와 원본 데이터는 별도로 안전하게 보관하고 Git에 넣지 않음

원래 작업 브랜치로 돌아온 뒤, 목록에서 해당 보관 항목을 확인해서 복원

```sh
git stash list
git stash apply 'stash@{0}'
git status
```

stash@{0}은 가장 최근 항목의 예시이므로 실제 항목 번호를 확인
apply는 보관 항목을 남겨 둠 · 복원한 내용을 검토하기 전에 보관 항목을 삭제하지 않음
충돌이 발생하면 apply를 반복하지 말고 파일별로 확인

<a id="main"></a>
## 팀원이 병합한 main을 내 컴퓨터로 가져올 때

**먼저 확인:** [작업 보존](#save)이 끝났으며 git status가 깨끗한 상태

```sh
git switch main
git pull --ff-only origin main
git status
```

**완료 확인:** Updating과 변경 내역 또는 Already up to date가 표시됨
--ff-only는 로컬과 원격에 각각 다른 변경이 있으면 자동 병합하지 않고 멈춤
이 경우 [오류 대처](#errors)를 따르고 reset --hard로 덮어쓰지 않음

**주의:** GitHub main에 병합돼도 내 컴퓨터는 자동으로 갱신되지 않음
이 작업은 로컬 main만 갱신하며 개인 작업 브랜치를 자동 갱신하지 않음
main을 아직 로컬에 만들지 않았다면 fetch 후 git switch --track origin/main으로 생성 가능
같은 이름이 이미 존재하면 새로 생성하지 않음

<a id="new"></a>
## 새 마트 작업 브랜치를 만들 때

**목적:** 최신 공통 구조에서 본인 작업을 분리
먼저 [main 갱신](#main) 완료

```sh
git switch -c jay/dim-user
git branch --show-current
```

**완료 확인:** jay/dim-user가 표시됨
이름은 담당자/작업내용으로 구분 · 하나의 작업은 하나의 브랜치와 PR에서 관리
기존 브랜치를 계속 쓰려면 -c 없이 git switch jay/dim-user 사용
브랜치가 이미 있다는 오류가 나오면 기존 브랜치를 삭제하지 말고 사용 목적부터 확인

<a id="sync"></a>
## 내 작업 브랜치에 최신 main을 반영할 때

**상황:** 팀원이 다른 마트를 병합했고 내 작업에서도 그 변경이 필요함
**먼저 확인:** 본인 작업 커밋 또는 임시 보관 완료 · 현재 브랜치가 main이 아님

```sh
git switch jay/dim-user
git fetch origin
git merge --no-edit origin/main
git status
```

**완료 확인:** 병합 성공 또는 Already up to date
병합 후 노트북과 관련 코드를 확인하고 필요한 검증 실행
이미 원격에 공유하는 브랜치라면 검토 후 git push origin jay/dim-user 실행

**주의:** 이 방향은 main의 내용을 내 브랜치에 가져오는 것 · GitHub main에는 변화 없음
충돌이 나오면 다음 명령을 이어 실행하지 말고 [충돌 처리](#errors)로 이동
같은 노트북을 여러 사람이 수정한 경우에는 실행 결과까지 확인

<a id="upload"></a>
## 수정한 코드를 팀원에게 올릴 때

**먼저 확인:** 본인 작업 브랜치이며 올릴 파일이 팀 공유 대상인지 확인

```sh
git status
git diff --stat
git diff
```

git diff는 주로 이미 추적 중인 파일의 아직 스테이징하지 않은 변경을 보여줌
새 파일은 직접 열어서 확인
필요한 파일만 지정해서 선택 · 아래 경로는 예시

```sh
git add notebooks/01_dim_user.ipynb
git diff --cached --stat
git diff --cached
git commit -m "dim_user 마트 생성과 핵심 검증 추가"
git push -u origin jay/dim-user
```

**완료 확인:** 푸시 성공 후 GitHub에서 해당 브랜치와 파일 확인
같은 브랜치로 계속 올릴 때도 파일 선택 → 커밋 → 푸시를 반복

**주의**
- git add .로 전체를 올리기보다 대상 파일을 지정
- 원본 덤프 · 완성 마트 데이터 · CSV · 비밀번호 · 개인 메모는 제외
- 노트북 출력에도 사용자별 데이터나 인증정보가 없는지 확인
- .gitignore는 이미 추적 중인 파일을 자동으로 제외하지 않음
- SQL/Python 코드 업로드는 DB 실행이나 분석 성공을 뜻하지 않음
- 푸시하면 해당 레포 접근 권한이 있는 팀원이 브랜치 내용을 볼 수 있음

<a id="web"></a>
## GitHub 웹에서 문서를 바로 수정할 때

1. [팀 레포](https://github.com/YT-Jay/DA15-P4) → Code
2. 파일 목록 위 브랜치 선택에서 작업 브랜치 선택
3. 수정할 파일 → 연필 모양 Edit this file
4. Edit에서 수정하고 Preview에서 표시 확인
5. Commit changes → 변경 내용을 설명하는 제목 작성
6. 대상 브랜치를 확인하고 최종 Commit changes 클릭

| 팝업 선택 | 결과 |
| --- | --- |
| Commit directly to 현재 작업 브랜치 | 같은 브랜치에 추가 기록 · 해당 브랜치의 열린 PR에도 반영 |
| Create a new branch ... | 별도 브랜치에 기록 · 새 PR 생성 흐름으로 이동 |

**완료 확인:** 파일 화면으로 돌아오고 최신 커밋 제목과 수정 내용이 보임
**주의:** main을 열고 있다면 직접 커밋하지 말고 새 브랜치를 선택
웹에서 커밋하면 이미 원격에 반영되므로 별도 push 불필요
입력만 하고 최종 커밋을 하지 않은 내용은 팀원에게 보이지 않음
로컬에서 같은 브랜치 작업을 재개하기 전에는 작업 보존 후 원격 변경을 가져옴

<a id="view"></a>
## 팀원 브랜치와 완성된 문서를 볼 때

### GitHub에서 보기

- 팀 레포 → Code → 파일 목록 위 브랜치 선택 → 팀원 브랜치 검색 → 파일 열기
- 또는 Pull requests → 해당 PR → 제목 아래 from 오른쪽 브랜치 이름 클릭 → 파일 열기
- Markdown은 Preview에서 완성된 문서로 읽기

**완료 확인:** 파일 화면의 브랜치 이름이 원하는 브랜치인지 확인
레포 기본 화면의 main에는 아직 병합되지 않은 작업이 보이지 않을 수 있음
보기만 하는 것으로 파일이나 PR 상태가 변경되지 않음

### 내 컴퓨터에서 보기

작업 보존 후 실행

```sh
git fetch origin
git branch -a
```

로컬에 없는 브랜치라면 아래 예시처럼 생성하여 연결

```sh
git switch --track origin/jay/dim-user
```

이미 로컬에 있으면 git switch jay/dim-user 후 해당 브랜치 pull
**주의:** 팀원 브랜치에서 확인만 할 때 임의로 수정 · 푸시하지 않음
직접 시험할 변경이 필요하면 별도 브랜치 생성
브랜치 이동 시 편집기에 열린 파일 내용도 달라질 수 있음

<a id="diff"></a>
## 수정 전후 차이를 확인할 때

1. 팀 레포 → Pull requests → 원하는 PR
2. Files changed 클릭
3. 왼쪽 파일 목록 또는 화면에서 대상 파일 선택
4. 초록색 +는 추가, 빨간색 -는 삭제 · 수정은 둘이 함께 표시될 수 있음

| 보고 싶은 것 | 위치 |
| --- | --- |
| PR 전체가 main에 반영할 변경 | Files changed |
| 특정 수정 한 번 | Commits → 해당 커밋 |
| 완성된 파일 | PR 제목 아래 브랜치 이름 → 파일 |
| 두 브랜치 간 추가 차이 | 레포 Compare 화면의 base와 compare 선택 |

비교 주소의 형식은 /compare/기준브랜치...작업브랜치
오래 유지할 근거 비교는 PR 설명에 기록된 커밋 기준 링크 사용
기존 작업 브랜치에서 새 브랜치를 만들었다면 main 대비 차이에 이전 작업까지 포함될 수 있음
노트북 비교가 복잡하면 완성된 셀도 함께 읽고 JSON 변경만으로 실행 성공을 판단하지 않음

<a id="pr"></a>
## 내 작업을 검토받고 main에 반영할 때

### PR 생성

1. 작업 브랜치 푸시 완료
2. 팀 레포 → Pull requests → New pull request
3. base: main, compare: 본인 작업 브랜치 선택
4. 변경 파일과 삭제 파일이 의도한 범위인지 확인
5. Create pull request → 제목과 설명 작성
6. 아직 작업 중이면 버튼 옆 메뉴에서 Create draft pull request 선택

설명 예시

```text
변경 내용:
실행 방법:
확인한 결과:
미실행 항목:
팀 결정이 필요한 사항:
```

**완료 확인:** PR 제목 아래 into main from 본인브랜치 확인

### 리뷰와 병합

1. 검토자는 Files changed에서 코드와 문서 확인
2. 특정 부분은 행 옆 +로 의견 작성 · 전체 의견은 Conversation
3. Review changes에서 Comment / Approve / Request changes 중 목적에 맞게 선택
4. 작성자는 의견 반영 후 같은 브랜치에 추가 푸시
5. Draft이면 Ready for review로 전환
6. 팀 검토와 최신 변경 확인 후 Merge pull request → Confirm merge

**주의**
- 작성자는 자기 PR을 승인할 수 없으므로 다른 팀원이 검토
- Approve와 Ready for review는 병합이 아님
- 승인 강제 설정이 없다면 승인 없이 병합 가능한 경우도 있으나 팀 검토 원칙은 유지
- No conflicts는 자동 병합 가능이라는 뜻이지 분석 정확성 보증이 아님
- 병합은 공통 출발점 이후의 추가 · 수정 · 삭제를 반영하며 폴더 전체를 무조건 덮어쓰지 않음
- 해당 노트북만 수정했다면 그 변경만 반영되지만 PR 전체 변경 범위를 반드시 확인
- 병합 방식 메뉴에서 다른 방식이 선택돼 있으면 화면 문구가 달라질 수 있음
- main 병합은 DB 실행이나 최종 제출 완료가 아님
- 팀원 컴퓨터는 [main pull](#main) 후 갱신

<a id="update"></a>
## 이미 올린 PR을 추가 수정할 때

새 PR을 만들지 않고 기존 PR의 작업 브랜치에서 수정
[코드 업로드](#upload) 또는 [웹 수정](#web) 절차로 같은 브랜치에 커밋
열린 PR에는 새 커밋과 변경 내용이 반영됨
**완료 확인:** PR의 Commits와 Files changed에 최신 수정이 표시됨
**주의:** 이미 병합된 PR에 이어 같은 브랜치를 재사용하지 말고 최신 main에서 새 작업 브랜치 생성
리뷰 이후 내용이 달라졌다면 검토자에게 추가 변경 범위를 알려 재확인

<a id="proposal"></a>
## 기존 의견을 보존하고 별도 수정안을 만들 때

**먼저 확인:** 원본 브랜치와 커밋을 PR 설명에 기록 · 현재 수정 파일 보존

```sh
git fetch origin
git switch -c docs/new-proposal origin/docs/integrate-team-feedback
```

위 원본 이름은 예시이며 실제 보존할 브랜치를 지정
새 브랜치에서 수정 · 커밋 · 푸시하고 원본 브랜치는 그대로 유지

| PR 대상 | 표시되는 범위 |
| --- | --- |
| base가 main | main에 아직 없는 원본 작업과 새 변경 모두 |
| base가 원본 브랜치 | 원본 이후 추가한 변경 중심 |

main에 최종 병합할 예정이면 base를 main으로 두고 원본 대비 비교 링크를 PR 설명에 추가하는 방식 권장
원본 브랜치 삭제가 새 브랜치의 이력을 지우지는 않지만 비교와 리뷰가 끝날 때까지 원본 보존
다른 사람의 커밋을 강제 푸시로 교체하지 않음

<a id="state"></a>
## PR 상태를 잘못 바꿨을 때

| 상황 | 경로와 동작 |
| --- | --- |
| PR을 실수로 닫음 | Pull requests → Closed → 해당 PR → Conversation 아래 Reopen pull request |
| 검토 준비 전으로 돌리기 | 열린 PR 오른쪽 영역의 Convert to draft → 확인 |
| 검토 요청 시작 | Draft PR의 Ready for review |
| 병합 없이 요청 종료 | Conversation 아래 Close pull request |

**주의:** Close는 브랜치 삭제나 병합 취소가 아님
Reopen이 보이지 않으면 작성 권한 · 브랜치 존재 · 이미 병합됐는지 확인
이미 병합된 PR은 Reopen으로 병합 전으로 돌아가지 않음
잘못 병합한 경우 새 되돌리기 PR을 검토해야 하므로 임의로 main 이력을 강제로 수정하지 않음

<a id="cleanup"></a>
## 병합이 끝난 브랜치를 정리할 때

**먼저 확인:** PR에 Merged 표시, 본인 브랜치에 병합 후 추가한 작업이 없는지 확인
팀원 작업과 원본 의견 비교가 필요한 브랜치는 삭제하지 않음

- GitHub: 병합된 PR의 Delete branch로 원격 작업 브랜치 삭제
- 삭제는 main에서 이미 반영된 내용을 제거하지 않음
- 로컬 브랜치는 별도로 남아 있음

로컬 main을 최신으로 가져온 뒤 실제 정리할 이름으로 실행

```sh
git switch main
git pull --ff-only origin main
git branch -d jay/dim-user
git fetch --prune origin
```

**완료 확인:** git branch에서 해당 로컬 브랜치가 사라짐
--prune은 삭제된 원격 추적 정보를 정리하며 다른 로컬 작업 브랜치를 삭제하지 않음
-d가 병합되지 않았다고 거절하면 강제 삭제하지 않음
Squash/Rebase 방식으로 병합한 경우에도 이력 형태 때문에 거절될 수 있으므로 PR과 파일을 대조
원격 삭제가 필요하더라도 다른 팀원의 브랜치를 임의 삭제하지 않음

<a id="errors"></a>
## 오류나 충돌이 발생했을 때

| 증상 | 확인과 대응 |
| --- | --- |
| not a git repository | 터미널이 복제한 팀 레포 내부인지 확인 |
| 404 / Repository not found | 초대 수락, 로그인 계정, 원격 주소, 접근 권한 확인 |
| 인증 실패 | 본인 환경에서 GitHub 로그인 · 비밀번호나 토큰을 채팅으로 공유하지 않음 |
| local changes would be overwritten | [수정 내용 보존](#save) 후 재시도 |
| branch already exists | 기존 작업을 확인하고 switch 사용 또는 새 고유 이름 선택 |
| couldn't find remote ref | 브랜치 이름과 원격 존재 여부 확인 · 아직 안 올렸는지, 병합 후 삭제됐는지 구분 |
| pull --ff-only 실패 | 로컬과 원격이 각각 변경됨 · 작업 보존 후 분기 이력을 확인 |
| push rejected / non-fast-forward | 웹 수정이나 팀원 변경으로 원격이 앞섰을 수 있음 · 강제 푸시 금지 |
| 파일이 올라가지 않음 | git status와 git check-ignore -v 파일경로로 제외 규칙 확인 · 원본 데이터는 강제 추가하지 않음 |
| 병합 버튼 비활성화 | Draft, 충돌, 필수 검사, 권한, 승인 조건 확인 |

### 같은 작업 브랜치의 push가 거절된 경우

**작업을 커밋하거나 보관하고**, 원격과 로컬이 동일한 작업 브랜치인지 확인한 뒤 실행

```sh
git fetch origin
git log --oneline --left-right HEAD...origin/jay/dim-user
```

의도한 같은 작업의 변경이면 아래로 원격 변경을 합침

```sh
git merge --no-edit origin/jay/dim-user
```

파일을 확인하고 검증 후 git push origin jay/dim-user
main에서 이 문제가 났다면 이 절차로 main에 임의 병합 · 푸시하지 말고 로컬 커밋을 보존한 뒤 팀과 확인

### merge 중 충돌한 경우

1. git status로 충돌 파일 확인
2. 담당자와 양쪽 변경 의도 확인
3. 텍스트 파일은 충돌 표시를 정리하고 최종 내용 저장
4. 노트북은 JSON 일부를 무작정 삭제하지 말고 셀 기준으로 비교하여 유효한 노트북으로 저장
5. 해결한 파일만 git add 파일경로
6. git diff --cached로 확인한 뒤 git merge --continue
7. 실행과 결과 확인 후 본인 작업 브랜치에 푸시

자동으로 한쪽 파일 전체를 선택하면 다른 팀원 작업이 빠질 수 있음
지금 해결하기 어렵고 git status가 **merge 진행 중**이라고 표시하면 다음으로 병합을 중단할 수 있음

```sh
git merge --abort
```

이 명령은 진행 중인 merge용이며 stash apply 충돌이나 모든 오류를 되돌리는 만능 명령이 아님
병합 시작 전에 미커밋 변경이 있었다면 완전 복구가 보장되지 않으므로 작업 보존을 먼저 수행
오류 공유 시 현재 브랜치 · 실행 명령 · 오류 문구만 전달하고 인증정보는 가림
원인을 모를 때 reset --hard, clean -fd, push --force, branch -D를 복사해서 실행하지 않음

## 참고한 공식 안내

- [Git 병합과 충돌 중단](https://git-scm.com/docs/git-merge)
- [Git 임시 보관](https://git-scm.com/docs/git-stash)
- [GitHub PR 만들기](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request)
- [PR의 초안과 검토 상태](https://docs.github.com/en/pull-requests/reference/pull-requests)

가이드 명령은 예시이며 실제 브랜치와 파일을 확인해 사용
문서에 적힌 절차가 자동 실행되거나 main 보호 설정을 대신하지 않음
