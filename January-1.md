git에 내 활동내역 올리기 간단 명령어

git add .

git commit -m "내가 사용할 메시지"

git push
+++++++++++++++++++++++++++++
remote - 외딴

git remote - 현재 원격저장소 파악 (default는 origin)


git remote show 저장소 - 해당 저장소의 상태를 보여줌

git remote -v - 전체 원격저장소 파악

git remote add 추가할 저장소이름 git repogitory(주소)
- 원하는 repository에 원격저장소 추가하기

git remote rm 제거할저장소이름 - 원격저장소 제거

++++++++++++++++++++++++++++

git log - 최신순서대로 각 commit내용들을 파악
- "q" 를 눌러서 빠져나올수 있음

git log --stat - 각 commit에대한 통계정보 출력

+++++++++++++++++++++++++++++
11강 중요! git hub사용할때 적용 오늘부터!!
프로젝트 소개글 작성하기 README.md

이에사용하는 마크다운 언어의 간단한 형태

머릿글 - #에 비례하여 작아진다. 최대5개

소스코드를 사용할때
 '''사용하는 언어

소스코드 부분
	            
 '''
링크 삽입 - [사용할 이름](해당링크)

순서없는 목록 - "*" 사용

인용구문 - ">" 사용

강조 구문 - " **강조** ", " ~~ 취소선 ~~ "

++++++++++++++++++++++++++++++
중요!!

git프로젝트에서 소스코드만 복사하고싶을때

git archive --format=zip master -o Master.zip

git archive --format=압축방법, 브랜치, -아웃풋 ../(경로) 
압축 파일이름.zip

+++++++++++++++++++++++++++++++

git rebase - commit 수정/삭제

- 특정 commit을 지워서 아예 사용하지 않았던것처럼
할수있다

++++++++++++++++++++++++++++++++

git config

++++++++++++++++++++++++++++++++

git commit 날짜 변경

git rebase 명령어 사용.

git rebase -i 수정하고싶은 commit 이전 해시값
그후 pick 돼있는 수정하고싶은 commit을 edit  으로 바꿔준후 wq! 로빠져나온다.

- 날짜변경 명령어 및 순서

GIT_COMMITER_DATE="Oct 1 10:00:00 2018 +0000"
git commit --amend -no-edit --date "월 일 시간 년 +0000"

git rebase --continue - 변경사항 적용

++++++++++++++++++++++++++++++++++
 





++++++++++++++++++++++++++++++++