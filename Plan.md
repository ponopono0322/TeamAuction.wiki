## 개발 계획서
- [개발 계획서(수정전)]
- [개발 계획서(수정후)]
## 프로젝트 UML
### 분석
- [순차 다이어그램(수정전)]
- [클래스 다이어그램(수정전)]
### 설계
- [유스케이스 모델링(수정전)]
- [순차 다이어그램 정제(수정전)]
- [클래스 다이어그램(수정전)]
- [사용자 인터페이스(수정전)]
### 구현

## Project Algorithm
### MainStartActivity

- Sudocode

```
Button button1, button2;          // 로그인, 회원가입 버튼
button1.click(){ moveLogin(); }   // 로그인 화면으로 전환
button2.click(){ moveSignup(); }  // 회원가입 화면으로 전환
```

- Flowchart

![MainStartActivity](https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/MainStartActivity.png)


### MainLoginActivity

- Sudocode

```
Button button1, button2, button3, button4;      // 로그인, 회원가입, 비밀번호 찾기, 뒤로가기 버튼
Text text1, text2;                              // 아이디, 비밀번호 입력필드
button1.click(){
  if( text1.correct() and text2.correct() ) {   // 아이디와 비밀번호 모두 잘 입력했을 때
    moveMain();                                 // 메인화면으로 이동
  }
  else if( text1.correct() or text2.correct() ){ // 아이디나 비밀번호를 잘못 입력했을 때
    loginFail();                                 // 로그인 실패
  }
  else {                                         // 입력이 없거나 그 외의 문제일 때
    print("no action");                          // 잘못된 행위라고 알려줌
  }
}   
button2.click(){ moveSignup(); }                 // 회원가입 화면으로 전환
button3.click(){ movePassword(); }               // 비밀번호 찾기 화면으로 전환
button4.click(){ moveBack(); }                   // 뒤로가기
```

- Flowchart
<img src="https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/MainLoginActivity.png">
![MainLoginActivity](https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/MainLoginActivity.png)

### MainSignupActivity

- Sudocode

```
Text email, password, pwck, name, phone, id;     // 회원가입시 필요한 항목들(입력필드)
bool check = false;                              // 아이디검사 했을 때 등록 가능한 아이디라면 true로 변경
Button button1, button2, button3, button4;       // 아이디검사, 회원가입, 로그인, 뒤로가기 버튼

button1.click() {                                // 아이디검사 버튼을 눌렀을 때
  if( id.correct() ) {                           // 아이디가 등록이 가능하면
    id.fix();                                    // 아이디 입력필드를 수정 불가능하게 바꾸고
    check = true;                                // 등록 가능한 상태로 변경
  else {                                         // 어떤 이유로 잘못된 경우는
    notice();                                    // 경고 알림
  }
}

button2.click() {
  // 모든 입력필드가 입력받았고, 사용 가능한 아이디라면
  if( (email, password, pw, pwck, name, phone, id) is good and check is true) {
    notice();                                    // 정상 등록을 알려주고
    moveStart();                                 // 첫 화면으로 이동함
  }
  // 비밀번호가 일치하지 않으면
  else if (pw != pwck) {
    notice();                                    // 잘못됨을 알려주고
    return;                                      // 다시 입력하게 함
  }
  // 아이디를 검증하게 함
  else if (check is not true) {
    notice();                                    // 잘못됨을 알려주고
    return;                                      // 다시 입력하게 함
  }
  // 하나라도 부족한 것이 있다면
  else {
    notice();                                    // 잘못됨을 알려주고
    return;                                      // 다시 입력하게 함
  }
}

button3.click(){ moveLogin(); }                  // 로그인 화면으로 전환
button4.click(){ moveBack(); }                   // 이전 화면으로 전환

```

- Flowchart
<img src="https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/MainSignupActivity.png">
![MainSignupActivity](https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/MainSignupActivity.png)

### MainPasswordActivity

- Sudocode

```
Button button1, button2;          // 재발급, 뒤로가기 버튼
Text text1;                       // 이메일 입력필드
button1.click() {                 // 재발급 버튼을 눌렀을 때
  if( text1.correct() ) {         // 입력필드 값이 데이터베이스에 있다면
    sendEmail();                  // 사용자에게 이메일을 발송
    notice();                     // 사용자에게 상황을 알려줌
    moveLogin();                  // 로그인화면으로 전환
  }
  else if( !text1.correct() ) {   // 입력필드 값이 데이터베이스에 없다면
    notice();                     // 잘못됨을 알려줌
  }
  else {                          // 그 외의 문제에 대해선
    notice();                     // 경고 메세지를 안내
  }
}

button2.click() { moveBack(); }   // 뒤로가기
```

- Flowchart
`None`

### MainActivity

- Sudocode

```
Button button1, button2, button3;    // 로그인, 계정추가, 뒤로가기 버튼
Listview view1;                      // 연동된 계정을 보여주는 리스트뷰

view1.show();                        // 리스트뷰에 연동된 계정들을 보여줌

button1.click() { moveAuction(); }   // 경매장으로 이동
button2.click() { moveGameList(); }  // 게임목록으로 이동

button3.click() {                    // 뒤로가기 버튼을 누르면
  notice();                          //알림창을 띄워주고
  if(yes) { moveLogin(); }           // 뒤로가고자 하면 로그인화면으로 가고
  else { stay(); }                   // 그것이 아니라면 현재화면 유지
}
```

- Flowchart
<img src="https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/MainActivity.png">
![MainActivity](https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/MainActivity.png)

### GameListActivity

- Sudocode

```
Button button1, button2;               // 게임선택, 뒤로가기 버튼
Listview view1;                        // 연동가능한 게임목록을 보여주는 리스트뷰
view1.show();                          // 게임목록을 띄워줌
button1.click() { moveGameLogin(); }   // 게임사 로그인페이지로 이동
button2.click() { moveBack(); }        // 뒤로가기
```

- Flowchart
<img src="https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/GameListActivity.png">
![GameListActivity](https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/GameListActivity.png)

### GameLoginActivity

- Sudocode

```
Button button1, button2;                        // 로그인, 회원가입, 비밀번호 찾기, 뒤로가기 버튼
Text text1, text2;                              // 아이디, 비밀번호 입력필드

button1.click(){
  if( text1.correct() and text2.correct() ) {   // 아이디와 비밀번호 모두 잘 입력했을 때
    moveMain();                                 // 메인화면으로 이동
  }
  else if( text1.correct() or text2.correct() ){ // 아이디나 비밀번호를 잘못 입력했을 때
    loginFail();                                 // 로그인 실패
  }
  else {                                         // 입력이 없거나 그 외의 문제일 때
    print("no action");                          // 잘못된 행위라고 알려줌
  }
}   

button2.click(){ moveBack(); }                   // 뒤로가기
```

- Flowchart
<img src="https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/GameLoginActivity.png">
![GameLoginActivity](https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/GameLoginActivity.png)
### GameChActivity

- Sudocode

```
Button button1, button2;            // 캐릭터 선택, 뒤로가기 버튼
Listview view1;                     // 연동가능한 캐릭터 목록을 보여주는 리스트뷰
view1.show();                       // 캐릭터 목록을 띄워줌

button1.click() {                   // 캐릭터 선택 버튼을 눌렀을 때  
  if(connection is OK) {            // 서버와 연결이 정상적이라면
    db.connect();                   // 데이터베이스에 등록
    notice();                       // 성공 메세지를 띄워줌
    moveMain();                     // 메인화면으로 이동
  }
  else {                            // 서버와 연결이 실패했으면
    notice();                       // 사용자에게 알려줌
  }
}
button2.click() { moveBack(); }     // 뒤로가기
```

- Flowchart
<img src="https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/GameChActivity.png">
![GameChActivity](https://github.com/ponopono0322/TeamAuction/blob/shin/design/algo/GameChActivity.png)