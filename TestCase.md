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

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF1](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L34)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"10", "10", ButtonClick|Error|Success|

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF2](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L46)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"1", "", ButtonClick|Error|Success|

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[LoginF3](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L58)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|"", "", ButtonClick|Error|Success|

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[MissField](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L70)|
|목적|로그인과 페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(문자열, 클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|Error|Success|

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[GoBack](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L76)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[GoSignup](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L81)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|

|Test Class Name|[MainLoginActivityTest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java)|
|:--------:|:--------|
|Function|[GoPassword](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/androidTest/java/com/example/teamauction/MainLoginActivityTest.java#L86)|
|목적|페이지 이동이 정상적으로 이뤄지는지 확인|
|테스트 조건|입력 데이터(클릭)을 입력함|

|단계|입력값|예상 출력값|실행결과|
|:--------:|:--------:|:--------:|:--------:|
|1|ButtonClick|None|Success|

## MainSignupActivityTest
## MainPasswordActivityTest
## MainActivityTest
## GameListActivityTest
## GameLoginActivityTest
## GameChActivityTest