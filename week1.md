## Git의 정의와 사용 목적
* Git: 파일의 변경 사항을 추적하고, 여러 사용자 간 해당 파일들의 작업들을 조율하기 위한 분산 버전 관리 시스템.
    - 파일의 변경 시점과 그 내용을 기록하여 이전 내용을 언제든지 찾을 수 있음
    - 협업 시 원격에 있는 파일을 사용자의 로컬에서 접근하여 개별적으로 작업하고 공동으로 내용을 공유할 수 있음
    - 각자가 개별적으로 작업한 것을 기록하여 버전으로 반영할 수 있음

## 파일의 관리
Repository(저장소): 작업하는 파일들이 저장되는 폴더와 같은 개념 / Local Repository, Remote Repository로 구분
* Working Directory: 내가 현재 작업하고 있는 공간. 이 안의 파일들은 기본적으로 모두 추적되지만, .gitignore로 처리된 파일은 추적되지 않음
* Staging Area: modified된 파일 중 선택적으로 파일을 커밋하기 위해 파일을 add한 공간. add한 파일은 staged 상태가 됨
* Local Repository: 커밋을 통해 파일의 변경 사항을 기록하는 곳. staged 상태의 파일들을 커밋을 통해 Local Repo에 반영할 수 있음 (push 명령어)

## Git의 사용
1. 원격 레포 생성, 로컬 레포와 연결
원격 레포 생성 후, 로컬 레포와 연결하기 위해 원하는 폴더 위치에서 터미널을 실행하여 아래 코드를 입력한다.
```git clone (레포지토리 주소)```
2. .gitignore 통해 파일 추적되지 않게 관리
폴더에서 터미널을 실행하고 다음 코드를 입력한다.
```touch .gitignore```
생성된 .gitignore 파일을 열고, 파일명을 작성한 뒤 저장한다.
특정 확장자 또는 특정 폴더를 추적 해제하고 싶다면 ```*.(확장자 이름)``` 또는 ```(폴더 이름)/``` 을 작성한다.
3. add, commit, push로 파일 추적 상태 관리
```git add .``` : 모든 파일 staged
```git add (파일이름)``` : 특정 파일 staged
```git commit -m "커밋메시지"``` : 커밋하여 staged된 파일들의 변경 사항 로컬 레포에 반영
```git push origin (브랜치이름)``` : 로컬 레포에 반영된 내용을 원격 레포에 push
origin은 원격 레포지토리의 URL을 담고 있는 키워드.
4. 파일 상태 확인
```git status``` : 파일의 상태를 확인할 수 있음.

## 브랜치(branch)
1. 브랜치: 작업하는 독립적인 영역. 
한 시점에서 서로 영향을 주지 않는 작업을 진행하기 위해 사용 -> 주로 기능 단위로 분리
이후 브랜치를 합치면 원래 브랜치와 합쳐진 브랜치의 내용이 모두 나타난다.
레포 생성 시 main 브랜치가 기본 브랜치로 설정되어 있다.
2. 브랜치 만들고 전환
```git branch (브랜치이름)``` : 브랜치 생성
```git switch (브랜치이름)``` : 브랜치 간 이동
Git은 잠재적 충돌이 감지되면 커밋하지 않고 브랜치 이동 시 에러 발생시킴 -> 커밋 후 switch 진행
3. merge
```git merge (병합할 브랜치)```
현재 브랜치에서 다른 브랜치의 변경사항을 현재 브랜치에 적용.
그러나 충돌의 위험이 상당하기 때문에, 보통 merge를 통해 병합하지 않고 Pull Request를 작성

## 커밋 기록 확인
1. git log 조회
```git log``` : 그동안 남겼던 커밋 로그 조회 가능
커밋 구성: 해시, 생성자, 일시, 메시지
2. HEAD: 현재 브랜치의 최신 커밋 참조하는 값
A로 브랜치를 스위치, B라는 커밋 진행 -> (HEAD -> A)은 현재 HEAD는 A 브랜치의 B 커밋을 가리키고 있다는 것을 의미함.
그러나 main 브랜치의 최신 커밋은 B가 아니라 main에서 마지막으로 한 커밋.

## Issue, PR
1. Issue: 기능별 작은 목표 설정
제목: 대략적인 작업 요약
내용: 작업 내용. To-Do, 작업할 브랜치 등
Assignees: 이슈 작업 담당자가 할당되는 부분
Labels: 작업 태그 할당되는 부분
Projects, Milestone: 더 큰 단위의 작업 내용 작성
Development: 이슈와 연결된 브랜치 또는 PR 연결
Github 레포 접속 -> Issus -> New Issue로 생성 가능
2. Pull Request: 메인 브랜치에게 Pull 받아줄 것을 요청하는 것
Issue와 비슷하게 제목, 내용, Assignees, Labels, Reviewers, Projects, Milestone, Development가 포함됨
공동 작업작들이 직접 변경사항 파악하고 코드리뷰할 수 있고, Reviewers에서 필요한 리뷰어를 추가할 수 있다.
Github 레포 접속 -> Pull requests -> New pull request로 작성 가능