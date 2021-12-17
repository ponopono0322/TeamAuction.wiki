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

|Test Class Name|[GameAccountInfoTest]((https://github.com/ponopono0322/TeamAuction/blob/master/app/src/test/java/com/example/teamauction/GameAccountInfoTest.java))|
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

## MainStartActivityTest(https://github.com/ponopono0322/TeamAuction/blob/master/design/test/MainStartActivityTest.pdf)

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

## MainLoginActivityTest
## MainSignupActivityTest
## MainPasswordActivityTest
## MainActivityTest
## GameListActivityTest
## GameLoginActivityTest
## GameChActivityTest