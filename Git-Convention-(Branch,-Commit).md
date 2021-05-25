### Branch Naming Convention (examples)
***
* feat/add-new-feature
* chore

### Commit Process
***
1. local master와 origin master 동기화 git checkout master && git pull origin master
1. master 기준으로 브랜치 생성 `git checkout -b [branch_name] master`
1. 최신 master 내려받기 `git checkout master && git pull origin master`
1. 개발 브랜치로 전환 후 master에 `rebase git checkout [branch_name] && git rebase master`
1. 충돌 파일 적절히 변경 후 저장 `git add .`
1. rebase 진행 `git rebase --continue`
1. master에서 개발 브랜치 병합 `git checkout master && git merge [branch_name]`
1. remote도 변경 `git push origin master`

### Commit Message Convention
***
Udacity Style Guide

한국어 설명: https://webruden.tistory.com/486