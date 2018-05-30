<b>[학습목표]<br>
1. Github에 코드를 공유할 수 있다.<br><br>
***

### A. Git 설치하기(다운받는데 시간이 조금 걸릴 수 있음)
step 1) [https://git-scm.com/download/](https://git-scm.com/download/) 에 들어간다.<br>
step 2) 운영체제에 맞는 버전을 다운받는다.<br>
step 3) Next > Next 하면서 설치한다.<br>

### B. Github.com 가입하기
step 1) 회원가입을 한다. 계정 이름을 잘 생각해서 만든다.<br>
step 2) 이메일 확인을 한다.<br>
step 3) 원하는 이름의 repository(저장소)를 만든다. 예) 2018python<br>

### C. 코드를 공유할 폴더(디렉토리) 준비하기
step 1) Windows키 + R키를 누른다.<br>
step 2) 실행창에 'cmd'라고 입력한다.<br>
step 3) 검은 커맨드창에 'mkdir pythonproject' 라고 입력한다.<br>
step 4) 'cd pythonproject'라고 입력한다.<br>

### D. Github 초기 세팅하기(처음 딱 한 번의 세팅만 복잡함)
step 1) 메모장을 연다.([Win + R] - [notepad 입력])<br>
step 2) 다음의 명령을 복사해서 수정한다.<br>

`git config --global user.name "이름"` # 자신의 영문 이름 입력<br>
`git config --global user.email "이메일주소" ` # 가입했던 이메일주소 입력 <br>
<br>
`echo "print('hello world')" >> hello.py`<br>
`git init`<br>
`git add hello.py`<br>
`git commit -m "first commit"`<br>
`git remote add origin [ https://github.com/songsong18107/test].git` # 자신의 레파지토리 주소 입력<br>
`git push -u origin master`<br>

step 3 ) 아이디와 비밀번호를 물어보면 가입한 정보를 입력한다.<br>
<br>
<br>
### E. Github에 코드와 데이터 올리기
step 1) C에서 만들었던 폴더로 이동한다.<br>
step 2) 공유할 코드와 데이터를 이동한다.<br>
step 3) 다음 명령을 작성한다.<br>

`git add .`<br>
`git commit -m "코드버전에대한설명작성"`<br>
`git push -u origin master`<br>
* 앞으로 코드를 수정할 때마다 위의 3줄의 명령을 작성하면 자신의 Github 레파지토리에 코드와 데이터가 업데이트된다.<br>

### **** 프로젝트 최종 제출 양식 ****
[[프로젝트 최종 제출 양식]](https://docs.google.com/forms/d/e/1FAIpQLSe9Km-8Rn0P7Gcd4IUb5cmuFXu2IUk5AAjfm0HwcIpd6vyx5A/viewform?usp=sf_link)<br>