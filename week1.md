Git 기초 개념
Git은 파일의 변경 사항을 추적하고 여러 사용자 간의 작업을 조율하기 위한 분산 버전 관리 시스템입니다.

작업 흐름 (Working Flow)
Git에서 작업물은 일반적으로 다음의 세 단계를 거쳐 기록됩니다.

Working Directory (작업 공간): 현재 작업 중인 파일들이 있는 공간입니다.

Staging Area (스테이징 공간): 커밋할 파일들을 임시로 올려두는 공간입니다.

Local Repository (로컬 저장소): 커밋된 변경 사항이 영구적으로 기록되는 공간입니다.

핵심 명령어
1. Staging Area로 이동

git add <파일 이름>

설명: Working Directory에 있는 변경 사항을 Staging Area로 이동시킵니다.

2. Local Repository에 기록 (Commit)

git commit -m “<메시지>”

설명: Staging Area에 있는 변경 사항을 Local Repository에 영구적으로 기록합니다. 이 때, <메시지>는 작업 내용을 요약하는 설명입니다.

3. 원격 저장소에 반영 (Push)

git push origin <브랜치 이름>

설명: Local Repository에 기록된 커밋을 원격 Repository에 최종적으로 반영합니다.

브랜치 (Branch)
브랜치는 하나의 레퍼지토리에서 서로에게 영향을 주지 않고 독립적인 작업을 진행하기 위한 개념입니다.

브랜치 관련 명령어

새로운 브랜치 생성:
git branch <브랜치 이름>

작업 브랜치 변경:
git switch <브랜치 이름>