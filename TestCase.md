# *HOW TO READ..*
## *[테스트 클래스 이름]()*
*테스트 클래스 이름을 누르면 테스트 결과 페이지로 넘어갑니다*
|Test Class Name|[테스트 클래스 이름]() *테스트 클래스 소스코드 파일로 넘어갑니다*|
|:--------:|:--------|
|Function|[함수이름]() *해당 클래스 내에 정의된 소스코드 라인으로 이동합니다*|
|목적|*테스트 목적이 서술됩니다*|
|테스트 조건|*테스트 조건이 서술됩니다*|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|*번호*|*입력값*|*예상 출력값*|*실행결과*|

# Class
## [GameAccountInfoTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/GameAccountInfoTest.pdf)

|Test Class Name|[GameAccountInfoTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/test/java/com/example/teamauction/GameAccountInfoTest.java)|
|:--------:|:--------|
|Function|[NameTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/test/java/com/example/teamauction/GameAccountInfoTest.java#L27)|
|목적|데이터 저장과 출력이 올바르게 이뤄지는 지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|name1,name1,name1,name1,name1,name1|name1,name1,name1,name1,name1,name1|Success|
|2|name2,name2,name2,name2,name2,name2|name2,name2,name2,name2,name2,name2|Success|
|3|name3,name3,name3,name3,name3,name3|name3,name3,name3,name3,name3,name3|Success|
---------------------------------------------
|Test Class Name|[GameAccountInfoTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/test/java/com/example/teamauction/GameAccountInfoTest.java)|
|:--------:|:--------|
|Function|[ResetTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/test/java/com/example/teamauction/GameAccountInfoTest.java#L46)|
|목적|데이터 초기화가 정상적으로 이뤄지는 지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|name1, name1, name1, name1, name1, name1|name1, name1,"","","",""|Success|
|2|name2, name2, name2, name2, name2, name2|name2, name2,"","","",""|Success|
|3|name3, name3, name3, name3, name3, name3|name3, name3,"","","",""|Success|

## [ListViewItemTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/ListViewItemTest.pdf)

|Test Class Name|[ListViewItemTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/test/java/com/example/teamauction/ListViewItemTest.java)|
|:--------:|:--------|
|Function|[CheckData](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/test/java/com/example/teamauction/ListViewItemTest.java#L25)|
|목적|데이터 저장과 출력이 올바르게 이뤄지는 지 확인|
|테스트 조건|입력 데이터(문자열, 부울)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|text1, message1, false|text1, message1, false|Success|
|2|text2, message2, true|text2, message2, true|Success|
|3|text3, message3, false|text2, message2, false|Success|

# Function

## [MainStartActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/MainStartActivityTest.pdf)

|Test Class Name|[MainStartActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainStartActivityTest.java)|
|:--------:|:--------|
|Function|[GoLoginClick](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainStartActivityTest.java#L24)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|
---------------------------------------------
|Test Class Name|[MainStartActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainStartActivityTest.java)|
|:--------:|:--------|
|Function|[GoSignupClick](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainStartActivityTest.java#L30)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|

## [MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/MainLoginActivityTest.pdf)

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginS](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L23)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"1", "1", ButtonClick|None|Success|
---------------------------------------------
|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L34)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"10", "10", ButtonClick|Error|Success|
---------------------------------------------
|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L46)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"1", "", ButtonClick|Error|Success|
---------------------------------------------
|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF3](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L58)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"", "", ButtonClick|Error|Success|
---------------------------------------------
|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[MissField](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L70)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|Error|Success|
---------------------------------------------
|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L76)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|
---------------------------------------------
|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[GoSignup](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L81)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|
---------------------------------------------
|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[GoPassword](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L86)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|

## [MainSignupActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/MainSignupActivityTest.pdf)

|Test Class Name|[MainSignupActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java)|
|:--------:|:--------|
|Function|[TextField](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java#L24)|
|목적|데이터 입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"name", "010", "email", "id", "pw", "pw"|"name", "010", "email", "id", "pw", "pw"|Success|
---------------------------------------------
|Test Class Name|[MainSignupActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java)|
|:--------:|:--------|
|Function|[ButtonDIS](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java#L51)|
|목적|버튼 비활성화 기능이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"10"|Object enable|Success|
---------------------------------------------
|Test Class Name|[MainSignupActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java)|
|:--------:|:--------|
|Function|[ButtonON](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java#L64)|
|목적|버튼 비활성화 기능이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"1"|Object disable|Success|
---------------------------------------------
|Test Class Name|[MainSignupActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java)|
|:--------:|:--------|
|Function|[Login](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java#L77)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[MainSignupActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainSignupActivityTest.java#L83)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [MainPasswordActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/MainPasswordActivityTest.pdf)

|Test Class Name|[MainPasswordActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainPasswordActivityTest.java)|
|:--------:|:--------|
|Function|[TextField](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainPasswordActivityTest.java#L23)|
|목적|데이터 입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"id"|"id"|Success|
---------------------------------------------
|Test Class Name|[MainPasswordActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainPasswordActivityTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainPasswordActivityTest.java#L30)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [MainActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/MainActivityTest.pdf)

|Test Class Name|[MainActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java)|
|:--------:|:--------|
|Function|[LogoutS](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java#L42)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[MainActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java)|
|:--------:|:--------|
|Function|[LogoutF](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java#L49)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|Error|Success|
---------------------------------------------
|Test Class Name|[MainActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java)|
|:--------:|:--------|
|Function|[ListClick](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java#L57)|
|목적|아이템이 정상적으로 반응 하는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[MainActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java)|
|:--------:|:--------|
|Function|[NewAccount](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainActivityTest.java#L65)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [GameListActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/GameListActivityTest.pdf)

|Test Class Name|[GameListActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java#L38)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[GameListActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java)|
|:--------:|:--------|
|Function|[ListCheck](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java#L44)|
|목적|리스트 항목 클릭이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[GameListActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java)|
|:--------:|:--------|
|Function|[ButtonClick1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java#L50)|
|목적|리스트 항목 클릭이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[GameListActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java)|
|:--------:|:--------|
|Function|[ButtonClick2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameListActivityTest.java#L56)|
|목적|리스트 항목 클릭이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [GameLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/GameLoginActivityTest.pdf)

|Test Class Name|[GameLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java#L37)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[GameLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java#L42)|
|목적|로그인이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|Error|Success|
---------------------------------------------
|Test Class Name|[GameLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java#L48)|
|목적|로그인이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"10", "10", Button Click|Error|Success|
---------------------------------------------
|Test Class Name|[GameLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF3](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java#L61)|
|목적|로그인이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"10", "", Button Click|Error|Success|
---------------------------------------------
|Test Class Name|[GameLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginS](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameLoginActivityTest.java#L74)|
|목적|로그인이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"8", "8", Button Click|None|Success|

## [GameChActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/GameChActivityTest.pdf)

|Test Class Name|[GameChActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java#L40)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[GameChActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java)|
|:--------:|:--------|
|Function|[ListCheck1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java#L46)|
|목적|리스트 아이템 터치 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[GameChActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java)|
|:--------:|:--------|
|Function|[ListCheck2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java#L52)|
|목적|리스트 아이템 터치 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[GameChActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java)|
|:--------:|:--------|
|Function|[ButtonClick1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java#L58)|
|목적|버튼 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|Error|Success|
---------------------------------------------
|Test Class Name|[GameChActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java)|
|:--------:|:--------|
|Function|[ButtonClick2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/GameChActivityTest.java#L64)|
|목적|버튼 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [AuctionScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/AuctionScreenTest.pdf)

|Test Class Name|[AuctionScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java#L41)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[AuctionScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java)|
|:--------:|:--------|
|Function|[ListCheck1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java#L47)|
|목적|리스트 아이템 터치 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[AuctionScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java)|
|:--------:|:--------|
|Function|[ListCheck2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java#L53)|
|목적|리스트 아이템 터치 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[AuctionScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java)|
|:--------:|:--------|
|Function|[ButtonClick1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java#L59)|
|목적|버튼 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|Error|Success|
---------------------------------------------
|Test Class Name|[AuctionScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java)|
|:--------:|:--------|
|Function|[ButtonClick2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/AuctionScreenTest.java#L65)|
|목적|버튼 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [BuyingScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/BuyingScreenTest.pdf)

|Test Class Name|[BuyingScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/BuyingScreenTest.java)|
|:--------:|:--------|
|Function|[QuntityBox](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/BuyingScreenTest.java#L37)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"123"|"123"|Success|
---------------------------------------------
|Test Class Name|[BuyingScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/BuyingScreenTest.java)|
|:--------:|:--------|
|Function|[Cancel](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/BuyingScreenTest.java#L43)|
|목적|터치 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [SellingItemScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/SellingItemScreenTest.pdf)

|Test Class Name|[SellingItemScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java#L41)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[SellingItemScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java)|
|:--------:|:--------|
|Function|[ListCheck1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java#L47)|
|목적|리스트 항목 터치 이벤트가 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[SellingItemScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java)|
|:--------:|:--------|
|Function|[ButtonClick1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java#L53)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[SellingItemScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java)|
|:--------:|:--------|
|Function|[DropButtonClick](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java#L59)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[SellingItemScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java)|
|:--------:|:--------|
|Function|[FixButtonClick](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingItemScreenTest.java#L66)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [DeleteScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/DeleteScreenTest.pdf)

|Test Class Name|[DeleteScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/DeleteScreenTest.java)|
|:--------:|:--------|
|Function|[Cancel](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/DeleteScreenTest.java#L37)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [FixScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/FixScreenTest.pdf)

|Test Class Name|[FixScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/FixScreenTest.java)|
|:--------:|:--------|
|Function|[PriceBox](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/FixScreenTest.java#L37)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"123"|"123"|Success|
---------------------------------------------
|Test Class Name|[FixScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/FixScreenTest.java)|
|:--------:|:--------|
|Function|[QuantityBox](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/FixScreenTest.java#L43)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"123"|"123"|Success|
---------------------------------------------
|Test Class Name|[FixScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/FixScreenTest.java)|
|:--------:|:--------|
|Function|[QuantityBox](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/FixScreenTest.java#L49)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [ItemCheckScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/ItemCheckScreenTest.pdf)
|Test Class Name|[ItemCheckScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java#L41)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[ItemCheckScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java)|
|:--------:|:--------|
|Function|[ListCheck1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java#L47)|
|목적|리스트 아이템 항목 입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[ItemCheckScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java)|
|:--------:|:--------|
|Function|[ButtonClick1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java#L53)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|
---------------------------------------------
|Test Class Name|[ItemCheckScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java)|
|:--------:|:--------|
|Function|[DropButtonClick](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/ItemCheckScreenTest.java#L59)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|

## [SellingScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/design/test/SellingScreenTest.pdf)
|Test Class Name|[SellingScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingScreenTest.java)|
|:--------:|:--------|
|Function|[PriceBox](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingScreenTest.java#L37)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"123"|"123"|Success|
---------------------------------------------
|Test Class Name|[SellingScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingScreenTest.java)|
|:--------:|:--------|
|Function|[QuantityBox](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingScreenTest.java#L43)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"123"|"123"|Success|
---------------------------------------------
|Test Class Name|[SellingScreenTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingScreenTest.java)|
|:--------:|:--------|
|Function|[Cancel](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/SellingScreenTest.java#L49)|
|목적|입력이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|Button Click|None|Success|