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

|번호|구현 이미지|구현 내용|번호|구현 이미지|구현 내용|
|:-:|:------:|:-----|:-:|:------:|:-----|
|1|![첫화면](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639403564.png)|앱 실행시 나오는 첫 화면입니다.<br>이미 회원이라면 로그인을 할 수 있는 화면으로, 가입하지 않은 고객은 회원가입을 할 수 있는 화면으로 이동 가능하게 하는 버튼 2개가 있습니다.|2|![회원가입](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639452088.png)|계정이 없는 고객이 새 계정을 만들 수 있는 화면입니다.<br>회원가입을 위해 필요한 필수항목으로 아이디, 비밀번호, 전화번호, 이메일주소가 있습니다.<br>아이디 중복을 방지하기 위해 아이디 중복검사를 필수로 진행해야하며, 사용가능한 아이디인 경우 변경 불가능하도록 설계했습니다.<br>또한 터치 실수로 잘못 들어온 경우 뒤로가기 버튼이나 로그인 페이지로 넘어갈 수 있는 텍스트 문구를 터치하면 바로 넘어갈 수 있도록 구성했습니다.|
|3|![로그인화면](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639452081.png)|로그인을 할 수 있는 화면입니다.<br>계정 아이디와 비밀번호를 입력하고 로그인버튼을 누르게 되면 서버와 통신하게 됩니다.<br>이 때, 아이디 입력필드가 비어있거나 비밀번호가 잘못 입력된 경우, 사용자에게 알림(토스트) 메세지를 띄워주어 현재 상태를 알려줍니다.<br>정상적으로 로그인이 되었다면 연동된 계정목록을 보여주는 메인 페이지로 넘어갑니다.<br>만약 자신의 계정 비밀번호가 기억나지 않거나, 회원가입을 하지 않은 고객이 현재 화면에 있는 경우, 바로 이동할 수 있는 링크를 제공하여 유저 편의성을 높였습니다.|4|![비밀번호찾기](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639759542.png)|비밀번호가 기억나지 않는 경우 현재화면에서 비밀번호를 재발급 받을 수 있습니다.<br> 실제로 이메일을 제공하는 서비스를 구축하지 않았기 때문에 실제로 데이터가 전송되진 않습니다.<br>뒤로가기 버튼을 구성하여 사용자가 잘못 진입했을 경우를 대응했습니다.|
|5|![메인화면](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639452413.png)|메인화면에서는 연동된 계정을 보여주는 리스트뷰와 뒤로가기(로그아웃), 계정추가, 계정접속 버튼으로 구성되어 있습니다.<br>계정을 추가하고 싶다면 계정추가 버튼을 눌러 추가적인 작업을 수행할 수 있고, 계정을 삭제하고 싶다면 리스트뷰 내에 있는 X버튼을 눌러 삭제를 할 수 있습니다.<br>연동된 계정을 접속하고 싶다면 접속버튼을 눌러 경매장 서비스를 이용할 수 있습니다.<br>만약 로그아웃을 진행하고 싶다면 뒤로가기 버튼을 눌러 접속을 취소할 수 있습니다.|6|![게임목록](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639452416.png)|해당 화면에서는 서비스를 연동할 수 있는 게임 목록이 나옵니다.<br>연동 가능한 목록 역시 데이터베이스 상에 존재하므로 통신을 하게 됩니다. 목록이 나온 후에는 사용자가 진행하거나(로그인) 취소(뒤로가기) 할 수 있습니다.|
|7|![게임사로그인](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639452420.png)|해당 화면에서는 게임사 로그인을 진행할 수 있습니다.<br>사용자의 인식을 위해 자신이 접속하려는 게임이 어떤 것인지 로그인 문구 옆에 게임 이름을 제공하였습니다.<br>계정 로그인과 마찬가지로 로그인에 필요한 입력필드(아이디, 비밀번호)를 제대로 입력하지 않으면 상태 메세지와 함께 다음 화면(캐릭터 선택) 화면으로 넘어가지 않습니다.<br>로그인에 성공한 경우는 캐릭터 선택을 할 수 있는 페이지로 넘어갑니다.|8|![캐릭터선택](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639452428.png)|해당 화면에서는 계정 연동이 가능한 캐릭터 목록이 리스트뷰 형태로 제공됩니다. <br>기 연동된 목록도 같이 나오나, 실제 데이터베이스 상에는 등록이 되지 않습니다.<br>계정 연동을 원하는 경우 리스트 항목을 선택하고 버튼을 누르면 연동됩니다. 취소를 원하는 경우, 뒤로가기 버튼을 통해 취소가 가능합니다.|
|9|![경매장메인](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639764180.png)|해당 화면에서는 게임 경매장 시스템을 불러옵니다.<br>사용자는 원하는 검색어를 통해 항목을 필터링 할 수 있으며, 현재 경매장에 등록된 내 아이템-수정,삭제를 할 수 있고, 경매장에 올라온 아이템을 구매, 내 아이템을 경매장에 등록할 수 있습니다.|10|![아이템필터링](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639764762.png)|해당 화면에서는 경매장에 등록된 아이템을 필터링 하는 장면입니다. 사용자의 편의성을 위한 기능입니다.|
|11|![내경매장목록](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639764359.png)|해당 화면에서는 경매장에 등록된 나의 판매 아이템을 확인할 수 있습니다.<br>추가적으로 현 화면에서 수정, 삭제 버튼을 이용하여 경매장에 등록된 내 아이테을 관리할 수 있습니다.|12|![내아이템목록](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639777705.png)|해당 화면에서는 게임 내 캐릭터가 소유하고 있는 아이템을 확인할 수 있습니다.<br>사용자는 원하는 아이템을 선택하여 경매장에 등록할 수 있습니다.|
|13|![아이템구입](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639764356.png)|해당 화면에서는 경매장에 등록된 아이템을 구입하는 화면입니다.<br>경매장 데이터베이스에서 선택된 항목의 정보를 가져와 사용자에게 보여줍니다.<br>사용자는 구입을 취소하고 경매장 메인화면으로 돌아갈 수 있습니다.|14|![아이템삭제](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639780109.png)|해당 화면에서는 경매장에 등록된 나의 아이템을 삭제하는 화면입니다.<br>*내경매장목록*에서 나온 항목 중 사용자가 삭제버튼을 눌렀을 때 보여지는 화면입니다.<br>사용자는 선택한 항목을 삭제 또는 취소하고 메인화면으로 돌아갈 수 있습니다.|
|15|![아이템수정](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639780117.png)|해당 화면에서는 경매장에 등록된 나의 아이템 중 수정버튼을 눌렀을 때 나오는 화면입니다.<br> 수정할 부분을 사용자가 입력하고 데이터베이스에 정보를 전달할 수 있습니다.|16|![아이템판매](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639780133.png)|해당 화면에서는 *내 아이템*에서 사용자가 아이템 판매를 클릭했을 때 나오는 화면입니다.<br>사용자는 팔고자 하는 아이템의 가격과 수량을 입력하고 등록할 수 있습니다.|

### *구매하기 과정*
|아이템 선택|아이템 구입화면|아이템 구입성공 후 화면|
|:------:|:---------:|:----------------:|
|![아이템선택](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639811995.png)|![아이템구입화면](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639812094.png)|![아이템구입성공](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639812009.png)|

### *삭제하기 과정*
|아이템 선택|아이템 삭제화면|아이템 삭제성공 후 화면|
|:------:|:---------:|:----------------:|
|![아이템선택](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639812102.png)|![아이템삭제화면](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639812108.png)|![아이템삭제성공](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639812110.png)|

### *등록하기 과정*
|아이템 선택|아이템 등록화면|아이템 등록성공 후 화면|
|:------:|:---------:|:----------------:|
|![아이템선택](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639814300.png)|![아이템등록화면](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639814328.png)|![아이템등록성공](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639814334.png)|

### *수정하기 과정*
|아이템 선택|아이템 수정화면|아이템 수정성공 후 화면|
|:------:|:---------:|:----------------:|
|![아이템선택](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639814349.png)|![아이템수정화면](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639814358.png)|![아이템수정성공](https://github.com/ponopono0322/TeamAuction/blob/master/design/guide/Screenshot_1639814361.png)|


## Project Algorithm
### [MainStartActivity](./Docs#MainStartActivity)
#### Sudocode
```
Button button1, button2;          // 로그인, 회원가입 버튼
button1.click(){ moveLogin(); }   // 로그인 화면으로 전환
button2.click(){ moveSignup(); }  // 회원가입 화면으로 전환
```
#### Flowchart
![MainStartActivity](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/MainStartActivity.png)


### [MainLoginActivity](./Docs#MainLoginActivity)
#### Sudocode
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
#### Flowchart
![MainLoginActivity](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/MainLoginActivity.png)


### [MainSignupActivity](./Docs#MainSignupActivity)
#### Sudocode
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
#### Flowchart
![MainSignupActivity](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/MainSignupActivity.png)


### [MainPasswordActivity](./Docs#MainPasswordActivity)
#### Sudocode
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
#### Flowchart
`None`


### [MainActivity](./Docs#MainActivity)
#### Sudocode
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
#### Flowchart
![MainActivity](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/MainActivity.png)


### [GameListActivity](./Docs#GameListActivity)
#### Sudocode
```
Button button1, button2;               // 게임선택, 뒤로가기 버튼
Listview view1;                        // 연동가능한 게임목록을 보여주는 리스트뷰
view1.show();                          // 게임목록을 띄워줌
button1.click() { moveGameLogin(); }   // 게임사 로그인페이지로 이동
button2.click() { moveBack(); }        // 뒤로가기
```
#### Flowchart
![GameListActivity](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/GameListActivity.png)


### [GameLoginActivity](./Docs#GameLoginActivity)
#### Sudocode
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
#### Flowchart
![GameLoginActivity](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/GameLoginActivity.png)


### [GameChActivity](./Docs#GameChActivity)
#### Sudocode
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
#### Flowchart
![GameChActivity](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/GameChActivity.png)


### [AuctionScreen](./Docs#AuctionScreen)
#### Sudocode
```
Button button1, button2, button3, button4;   // 뒤로가기, 구매하기, 판매중, 내 아이템 버튼
Text text1;                                  // 경매장 검색 입력필드
Listview view1;                              // 경매장에서 판매하는 아이템을 보여주는 리스트뷰
view1.show();                                // 리스트뷰에 연동된 경매장 목록들을 보여줌
button1.click(){ moveBack(); }               // 뒤로가기
button2.click(){ moveBuyingScreen(); }       // 구매하기 화면으로 이동
button3.click(){ moveSellingItemScreen(); }  // 판매중 화면으로 이동
button4.click(){ moveItemCheckScreen(); }    // 내 아이템 화면으로 이동
```
#### Flowchart
![AuctionScreen](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/AuctionScreen.png)

### [BuyingScreen](./Docs#BuyingScreen)
#### Sudocode
```
Button button1, button2                         // 구매, 취소 버튼
Text text1;                                     // 수량 입력필드
button1.click(){ buy(); }                       // 구매하기  
button2.click(){ moveBack(); }                  // 취소하기
```
#### Flowchart
![BuyingScreen](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/BuyingScreen.png)


### [SellingItemScreen](./Docs#SellingItemScreen)
#### Sudocode
```
Button button1, button2, button3;             // 뒤로가기, 삭제하기, 수정하기 버튼
Listview view1;                               // 판매중인 아이템을 보여주는 리스트뷰
view1.show();                                 // 리스트뷰에 연동된 판매중인 아이템 목록들을 보여줌
button1.click(){ moveBack(); }                // 뒤로가기
button2.click(){ moveBuyingScreen(); }        // 삭제하기 화면으로 이동
button3.click(){ moveSellingItemScreen(); }   // 수정하기 화면으로 이동
```
#### Flowchart
![SellingItemScreen](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/SellingItemScreen.png)


### [DeleteScreen](./Docs#DeleteScreen)
#### Sudocode
```
Button button1, button2                         // 삭제, 취소 버튼
button1.click(){ delete(); }                    // 삭제하기  
button2.click(){ moveBack(); }                  // 취소하기
```
#### Flowchart
![DeleteScreen](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/DeleteScreen.png)


### [FixScreen](./Docs#FixScreen)
#### Sudocode
```
Button button1, button2                         // 삭제, 취소 버튼
Text text1, text2;                              // 수량,가격 입력필드
button1.click(){ fix(); }                       // 수정하기
button2.click(){ moveBack(); }                  // 취소하기
```
#### Flowchart
![FixScreen](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/FixScreen.png)


### [ItemCheckScreen](./Docs#ItemCheckScreen)
#### Sudocode
```
Button button1, button2;                          // 뒤로가기, 판매하기 버튼
Listview view1;                                   // 내 아이템을 보여주는 리스트뷰
view1.show();                                     // 리스트뷰에 내 아이템 목록들을 보여줌
button1.click(){ moveBack(); }                    // 뒤로가기
button2.click(){ moveSellingScreen(); }           // 판매하기 화면으로 이동
```
#### Flowchart
![ItemCheckScreen](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/ItemCheckScreen.png)


### [SellingScreen](./Docs#SellingScreen)
#### Sudocode
```
Button button1, button2                         // 판매, 취소 버튼
Text text1, text2;                              // 수량,가격 입력필드
button1.click(){ sell(); }                      // 판매하기
button2.click(){ moveBack(); }                  // 취소하기
```
#### Flowchart
![SellingScreen](https://github.com/ponopono0322/TeamAuction/blob/master/design/algo/SellingScreen.png)