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

## 프로젝트 Sudo code
### MainStartActivity
```
Button button1, button2;          // 로그인, 회원가입 버튼
button1.click(){ moveLogin(); }   // 로그인 화면으로 전환
button2.click(){ moveSignup(); }  // 회원가입 화면으로 전환
```

### MainLoginActivity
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

### MainSignupActivity
```

```