<b>[학습목표]<br>
1. Github에 코드를 공유할 수 있다.<br><br>
***

### A. Git 설치하기
step 1) Windows키 + R키를 누른다.<br>
step 2) 실행창에 'cmd'라고 입력한다.<br>
step 3) 검은 커맨드창에 'mkdir pythonproject' 라고 입력한다.<br>
step 4) 'cd pythonproject'라고 입력한다.<br>

### B. Github.com 가입하기
step 1) 회원가입을 한다. 계정 이름을 잘 생각해서 만든다.<br>
step 2) 이메일 확인을 한다.<br>
step 3) 원하는 이름의 repository(저장소)를 만든다. 예) 2018python<br>
step 4) 저장소를 만들고나서 생기는 다음과 같은 메세지를 복사해둔다.<br>
* 계정 이름, repository URL은 자신의 것으로 작성

`echo "print('hello world')" >> hello.py`<br>
`git init`<br>
`git add hello.py`<br>
`git commit -m "first commit"`<br>
`git remote add origin https://github.com/songsong18107/test.git`<br>
`git push -u origin master`<br>
<br>
### C. Github에 코드 올리기
step 1) A에서 만들었던 폴더로 이동한다. [Win + R] - [cmd 입력] - [cd pythonproject 입력]<br>
step 2) B에서 복사해둔 명령에 2줄을 추가해서 다음과 같이 명령을 작성한다.<br>
* 가급적 메모장 등에서 작성해서 복사해서 붙여넣기를 하는 것을 권장<br>

`git config --global user.name "이름"`<br>
`git config --global user.email "깃허브 메일주소" `<br>
<br>
`echo "print('hello world')" >> hello.py`<br>
`git init`<br>
`git add hello.py`<br>
`git commit -m "first commit"`<br>
`git remote add origin https://github.com/songsong18107/test.git`<br>
`git push -u origin master`<br>

