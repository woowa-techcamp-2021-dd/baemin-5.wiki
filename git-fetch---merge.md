> git fetch origin {branch_name}

fetch로 원하는 저장소의 브랜치 정보를 가져오면, 자동으로 FETCH_HEAD 라는 브랜치에 반영된다.

git checkout FETCH_HEAD로 해당 내용을 볼 수 있으며, 

git merge FETCH_HEAD로 현재 브랜치와 merge할 수 있다. 