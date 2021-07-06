## Branch Convention

{FE/BE/iOS}/{branch header}/{short description}/#{issue number}

- branch header rule

  - main : 배포 가능한 상태의 브랜치 -> team10, dev, backend, frontend
  - dev : 개발을 진행하는 브랜치 -> 이 프로젝트에서는 master 브랜치와 동일하므로 생략
  - feature : 새로운 기능 개발 및 버그 수정이 필요할 때마다 develop 브랜치로부터 분기 -> 하지만 develop대신에 새로운 기능 개발 시 그냥 feature 사용
  - release : 이번 출시 버전을 준비하는 브랜치, 이번 프로젝트에서는 사용 ?


- example : FE/feature/login/#10



## Commit Convention

`{commit header}:#{issue number} {commit title}`

- commit header rule
    - feat : 새로운 기능에 대한 커밋
    - fix : 버그 수정에 대한 커밋
    - chore : 그 외 자잘한 수정에 대한 커밋
    - docs : 도큐먼트에 수정에 대한 커밋
    - style : 코드 문법 또는 포맷에 대한 수정에 대한 커밋
    - refactor : 코드 리팩토링에 대한 커밋
- example : `feat:(#12) 카드 생성 기능 추가`