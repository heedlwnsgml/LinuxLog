GitHub에 소스 올리기

● GitHub 저장소 작성(git init) 또는 복제(git clone)
● 파일의 생성/변경/삭제를 git 인덱스에 추가(git add)
● 변경 결과를 로컬 저장소에 커밋(git commit)
● 로컬 저장소를 원격 저장소에 반영(git push)

■ 로컬 저장소 생성하기
$ mkdir -p gittest && cd gittest
$ echo "code1" > source1.html

$ git init

■ 로컬 저장소에 소스 코드 추가하기(인텍스에 추가)
$ git add source1.html

■ 인텍스에 추가된 소스 코드를 로컬 저장소에 기록
$ git commit -m 'first source'
$ git status

■ 원격 저장소 정보 추가
$ git remote add origin https://gibhub.com/<USERNAME>/<REPO NAME>

■ 로컬 저장소 내용을 원격 저장소에 반영
$ git push origin master
● ID/PASS

4) 브랜치 사용

● 브랜치 생성 및 이동
● 브랜치 push
● 브랜치 pull
● 브랜치 병합
● 브랜치 삭제

■ 현재 브랜치 목록 확인
$ git branch

■ 하위 브랜치 생성 및 이동 
$ git branch sub1
$ git checkout sub1
or
$ git checkout -b sub1

■ 새로운 코드 작성
* source2.html

$ echo "code2" > source2.html

■ 로컬 저장소에 추가
$ git add source2.html
$ git commit -m "Add file source2.html"

■ 원격 저장소에 파일 push
$ git push origin sub1

■ 브랜치 pull
$ git pull
$ ls


5) 브랜치 병합

■ 현재 분기점을 master로 전환
$ git checkout master

■ sub1 브랜치 결과를 병합
$ git merge sub1

■ GitHub에 push
$ git push origin master


6) 브랜치 삭제

■ 사용하지 않는 브랜치 삭제
$ git branch -d sub1
$ git branch
