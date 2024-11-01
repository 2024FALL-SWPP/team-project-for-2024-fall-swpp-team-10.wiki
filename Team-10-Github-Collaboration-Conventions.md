# 요약
- 작성자: 최민준 (PM)
- 작성일: 2024년 10월 7일
- SWPP Team 10 Github 협업 컨벤션을 정의하고, 추후에 매뉴얼로 사용하기 위해 작성한 문서입니다.

***
# 설치 권장 Tool - Gitkraken <a name="gitkraken"></a>
[설치 링크](https://www.gitkraken.com/)에 접속, `Download Gitkraken Desktop Free` 클릭해서 다운로드 진행

***
# 자주 쓰이는 Git Command들 <a name="freq-git-commands"></a>
> Gitkraken을 사용한다면 굳이 아래 Command로 조회할 필요는 없습니다.

### git status
현 시점에서 unstaged / staged 파일 목록을 조회
```sh
git status
```
![Screenshot 2024-10-07 at 11 54 55 PM](https://github.com/user-attachments/assets/42572143-7b29-4901-b3ee-a77b7f55db1b)

### git diff
현 시점에서 unstaged 파일들의 코드 변경점 (Before & After)들을 조회. 아래 커맨드 입력 시 vim 창이 뜨며, 키보드에서 q를 누르면 종료됨
```sh
git diff  # 모든 unstaged 파일 대상으로 조회
git diff README.md  # 특정 파일 대상으로 조회
```
![Screenshot 2024-10-07 at 11 57 58 PM](https://github.com/user-attachments/assets/a4950288-73df-43ca-b2aa-463ddc6ef668)

### git restore
현 시점에서 unstaged 파일들의 코드 변경 내역들을 전부 원상복구. staged 파일의 변경 내역은 유지됨.
```sh
git restore .  # 모든 unstaged 파일 대상
git restore README.md  # 특정 파일 대상
```
***
# Github 협업 절차
## I. 내 작업물을 Github에 올리기
### 1. Create Issue
- [Issues 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-10/issues)에 접속, 우측 상단 초록색 `New Issue` 버튼 클릭
- 해당 Feature에서 다룰 개발 사항을 한줄요약 해서 이슈 제목으로 기입합니다.
- 더 디테일한 개발 사항들을 Description으로 기재합니다. (`e.g.,` As-is / To-be, 세부적인 개발 방법, 관련 슬랙 대화내역, etc.)
  - Tip: [Markdown 형식](https://gist.github.com/ihoneymon/652be052a0727ad59601)으로 작성하면 보기 편리하며, `Preview` 를 클릭하면 자신이 작성한 결과물을 미리 볼 수 있습니다.
![Screenshot 2024-10-07 at 11 29 57 PM](https://github.com/user-attachments/assets/01faa82b-0580-484d-afab-9282451c59ee)
- 우측 상단에 `Assignees`로 자기 자신과 함께 협업하는 인원을 등록합니다.
- 하단의 초록색 `Submit New Issue` 버튼을 클릭하여 Issue를 생성합니다.
- 생성된 Issue Number를 숙지합니다.
![Screenshot 2024-10-07 at 11 34 33 PM](https://github.com/user-attachments/assets/14e83f4f-e5dd-439b-b284-dab08ea1f492)

### 2. Create new branch (on local device)
- 로컬 디바이스에서 `main` 브랜치로 변경한 후, origin (=원격 Github)으로부터 `main` 브랜치의 최신 상태를 받아옵니다.
  - 다른 사람과의 작업이 병렬적으로 진행되고 있는 관계로 불가피한 경우, 다른 feature 브랜치의 HEAD로부터 시작
```sh
git switch main
git pull origin main
git switch feature/120  # 불가피한 경우
```
- 방금 생성한 Issue Number를 이용하여, 이제 개발을 할 새로운 브랜치를 생성합니다.
```sh
# if the issue number was 123
git switch -c feature/123
```
- Terminal Prompt 또는 Gitkraken 등을 통해 현재 브랜치가 변경된 것을 확인할 수 있습니다.

### 3. Develop
#### (1) Write Code
- 너무 많은 양의 작업(변경점)이 하나의 Commit에 몰리지 않도록 주의하면서, 적당한 작업량의 코드를 개발합니다.
- "적당한 작업량"의 예시: "PlayerController에서 플레이어의 점프 구현", "MoveLeft 스크립트에서 뒷배경이 왼쪽으로 움직이는 것을 구현" 등

#### (2) Add (stage) updated files
- 수업시간에 배운것처럼 Git에는 `Staged`라는 상태가 있습니다. 본인이 수정한 파일 중에 "당장의 수정이 완료되었다"고 생각되는 파일은 `git add` 커맨드 또는 Gitkraken을 통해 `Staged` 상태로 올려두는 습관을 추천합니다.
```sh
# ./scripts/PlayerController.cs 을 Stage 시키고 싶다면
git add ./scripts/PlayerController.cs
# 반대로, 현재 staged 된 파일을 unstage 시키고 싶다면,
git reset ./scripts/PlayerController.cs
```

#### (3) Commit
- 하나의 Commit을 이룰 코드 변경점들이 모두 Staged 된 상태라면, Commit 절차를 진행합니다.
```
# 방법1 - vim 창이 열리고 거기서 메시지를 입력하는 방법
git commit  # 이러면 vim 창이 열린다.

# 방법2 - 메시지를 커맨드의 인자로 입력하는 방법
git commit -m "My Commit Message"
```
- 이제 로컬 디바이스에서 커밋이 반영되었습니다. 아직 원격 Github (= Remote, Origin)에 반영은 안된 상태!

### 4. Push Commits to Origin
- 로컬 환경에는 적용되었지만 아직 Origin에 반영은 안된 커밋들을 Origin으로 Push 해줍니다.
- Tip: Gitkraken에서 아이콘 위에 마우스 커서를 갖다대면, 각 브랜치가 local / remote 기준으로 어디에 있는지 확인할 수 있습니다.
![Screenshot 2024-10-08 at 12 02 51 AM](https://github.com/user-attachments/assets/77a67374-4d23-4877-b911-3e17785bb459)
```sh
# feature/123 자리에는 push 할 브랜치 이름이 들어감
git push origin feature/123
```

### 5. Open Pull Request
- 로컬 환경에서 새로 만들어진 브랜치가 최초로 origin에 push 된 경우, [Pull Requests 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-10/pulls)에 들어가보면 `Compare & Pull Request` 버튼이 뜹니다. 이걸 눌러주세요.
![Screenshot 2024-10-08 at 12 08 24 AM](https://github.com/user-attachments/assets/d766013e-8366-4b90-bd13-8498712084f1)
- Issue 생성할 때와 비슷한 방법으로 Pull Request를 작성해줍니다.
  - (매우 권장) Description에 `closes #123` (123 자리에 issue number) 를 써주면, 추후에 해당 pull request가 merge 되었을 때 자동으로 issue도 close 되어 편리합니다.
  - Description에는 "Issue 생성할 때의 계획에서 달라진 점", "개발 원리 설명", "이 부분은 굳이 왜 이렇게 구현했는지" 등을 설명합니다. 딱히 없으면 skip.
- Reviewers에 PM (+ 추가로 코드리뷰를 했으면 하는 사람)을 등록해서, 코드리뷰를 요청합니다. Assignees는 Issue 생성할 때와 같습니다.
- 하단의 초록색 `Create Pull Request` 버튼을 누르면 Pull Request가 open (create) 됩니다.
  - 버튼 우측의 펼쳐보기 버튼을 눌러서, Draft Pull Request 기능을 이용할 수도 있습니다. 보통 "Pull Request로 나의 작업 기록을 남기고는 싶은데 아직 리뷰받을 준비가 안된" 경우에 Draft Pull Request를 open 하게 됩니다.
![Screenshot 2024-10-08 at 12 13 30 AM](https://github.com/user-attachments/assets/5eace34f-b699-479b-9fb6-bd363309a8a7)

### 6. (PM) Review Code & Merge Pull Request
- PM을 비롯한 Reviewer들이 코드를 리뷰하고 코드 구석구석에 코멘트를 달게 됩니다. Pull Request Assignee에는 해당 코멘트를 ASAP로 확인하고, 피드백을 반영하여야 합니다.
- Reviewer 모두가 Approve를 한 경우, PM이 최종적으로 Pull Request를 Merge 합니다. 이제 드디어 개발한 결과물이 `main` 브랜치에 반영된 것입니다! 🎊 

***
## II. 남의 작업물을 로컬 디바이스로 받아오기
### 1. git fetch
- `git fetch -pP`: origin (github)에 올라가있는 모든 브랜치의 상태를, 로컬 디바이스로 받아옵니다.
- `git fetch origin feature/123`: origin에 올라가있는 `feature/123` 브랜치의 상태를, 로컬 디바이스로 받아옵니다.

### 2. git switch
- 앞서 git fetch 기능을 사용하여 origin으로부터 브랜치 상태를 받아왔다면, 이제는 현재 브랜치를 그쪽으로 변경합니다.
- `git switch feature/123`: 현재 브랜치를 `feature/123`으로 변경합니다.
  - 주의: fetch를 하지 않은 경우, 로컬 디바이스는 해당 브랜치의 존재를 모르기 때문에 에러가 납니다. (에러 메시지: `fatal: invalid reference: feature/123`)

### 3. (필요시) git pull
- 주의: pull 하려는 브랜치로 반드시 먼저 변경해둬야 합니다. (git switch 사용) 잘못하면 git tracker가 꼬여서 예상치 못한 동작을 할 수 있습니다.
- `git pull origin feature/123`: 로컬 디바이스에서의 해당 브랜치 위치보다 origin에서의 위치가 앞서나간 경우, 해당 브랜치의 최신 상태를 로컬 디바이스로 불러옵니다.