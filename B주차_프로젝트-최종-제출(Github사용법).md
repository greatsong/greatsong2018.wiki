<b>[학습목표]<br>
1. Github에 코드를 공유할 수 있다.<br>
2. 프로젝트를 설명한 Youtube 영상과 프로젝트 코드(.ipynb) 및 데이터(.csv)를 공유할 수 있다.<br>
***

### [A. Git 설치하기(다운받는데 시간이 조금 걸릴 수 있음)](https://youtu.be/GMWKnbpatns)<br>
step 1) [https://git-scm.com/download/](https://git-scm.com/download/) 에 들어간다.<br>
step 2) 운영체제에 맞는 버전을 다운받는다.<br>
step 3) Next > Next 하면서 설치한다.<br>

### [B. Github.com 가입하기](https://youtu.be/dKskB65zIZQ)<br>
step 1) 회원가입을 한다. 계정 이름을 잘 생각해서 만든다.<br>
step 2) 이메일 확인을 한다.<br>
step 3) 원하는 이름의 repository(저장소)를 만든다. 예) python2018<br>

### [C. 코드를 공유할 폴더(디렉토리) 준비하기](https://youtu.be/FO9QFDus0ww)<br>
step 1) Windows키 + R키를 누른다.<br>
step 2) 실행창에 'cmd'라고 입력한다.<br>
step 3) 검은 커맨드창에 'mkdir pythonproject' 라고 입력한다.<br>
step 4) 'cd pythonproject'라고 입력한다.<br>

### [D. Github 초기 세팅하기(처음 딱 한 번의 세팅만 복잡함)](https://youtu.be/5nOT4kcUbiw)<br>
step 1) 메모장을 연다.([Win + R] - [notepad 입력])<br>
step 2) 다음의 명령을 복사해서 수정한다.<br>

`git config --global user.name "자신의이름"`<br>
`git config --global user.email "자신의이메일주소" `<br>
<br>
`echo "print('hello world')" >> hello.py`<br>
`git init`<br>
`git add hello.py`<br>
`git commit -m "first commit"`<br>
`git remote add origin https://github.com/아이디/레파지토리이름.git`<br>
`git push -u origin master`<br>

step 3 ) 수정한 위의 내용을 cmd창에 복사해서 붙여넣는다.<br>
step 4 ) 아이디와 비밀번호를 물어보면 가입한 정보를 입력한다.<br>
<br>
<br>
### [E. Github에 코드와 데이터 올리기](https://youtu.be/7GDucVqS1x4)<br>
step 1) 윈도우 탐색기에서 C에서 만들었던 폴더로 이동한다.<br>
step 2) 공유할 코드와 데이터를 해당 폴더에 이동(또는 복사)한다.<br>
step 3) cmd창을 열어서 코드가 있는 폴더로 이동한 후 다음 명령을 작성한다.<br>

`git add .`<br>
`git commit -m "코드버전에대한설명작성"`<br>
`git push -u origin master`<br>
- 앞으로는 위의 3줄의 명령만 작성하면 자신의 Github 레파지토리에 코드와 데이터가 업데이트된다.<br>

### [**** 프로젝트 최종 제출 양식 ****](https://youtu.be/0R9pOiQGnd0)<br>
[[프로젝트 최종 제출 양식]](https://docs.google.com/forms/d/e/1FAIpQLSe9Km-8Rn0P7Gcd4IUb5cmuFXu2IUk5AAjfm0HwcIpd6vyx5A/viewform?usp=sf_link)<br>
- 제출 마감일 : 1-7(6/6(수)까지), 1-1,1-2,1-3,1-5,1-6(6/15(금)까지), 1-4(6/20(수)까지)<br>
- 제출 마감일이 지나면(제출 기록 기준) 과정 점수에서 감점이 됩니다.