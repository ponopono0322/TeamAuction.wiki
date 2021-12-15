## Class
### GameAccountInfo
* 정의

  `Intent에 객체를 넣어 전송하기 위한 클래스`

* 선언

  [`GameAccountInfo()`]()

* 변수
```java
private String LoginID;        // 계정 아이디
private String LoginPW;        // 계정 비밀번호
private String gameName;       // 게임 이름
private String characterName;  // 게임 캐릭터 이름
private String gamePublisherID;// 게임 계정 아이디
private String gamePublisherPW;// 게임 계정 비밀번호
```
* 메소드

  [`setGameName(gameName)`]()
[`setCharacterName(characterName)`]()
[`setGamePublisherID(setGamePublisherID)`]()
[`setGamePublisherPW(gamePublisherPW)`]()
[`setLoginID(loginID)`]()
[`setLoginPW(loginPW)`]()
[`getGameName()`]()
[`getCharacterName()`]()
[`getGamePublisherID()`]()
[`getGamePublisherPW()`]()
[`getLoginID()`]()
[`getLoginPW()`]()
[`resetData()`]()

### RecyclerViewAdapter
* 정의

  `리사이클러 뷰 정의를 위한 클래스`
* 선언

  [`RecyclerViewAdapter(ArrayList<ListViewItem> list)`]()
* 변수
```java
private ArrayList<RecyclerItem> mData = null;
// 리스너 객체 참조를 저장하는 변수
private OnItemClickListener mListener = null;
// 체크박스 하나만 고르게 하는 것들
private static CheckBox lastChecked = null;
protected static int lastCheckedPos = 0;
```
* 메소드

  [`setOnItemClickListener(OnItemClickListener listener)`]()
[`onBindViewHolder(SimpleTextAdapter.ViewHolder holder, int position)`]()
[`getItemCount()`]()
[`BoxChanger(SimpleTextAdapter.ViewHolder holder, int position)`]()
[`removeAt(int position)`]()

### ViewHolder
* 정의

  `RecyclerViewAdapter 클래스 아래 정의된 리사이클러 뷰 홀더`

* 선언

  [`ViewHolder(View itemView)`]()

* 변수

```java
TextView title, desc;
CheckBox checkBox;
ImageButton deleteBox;
```
* 메소드

  `None`

### PHPRequest
* 정의

  `php 통신을 위해 HashMap을 만드는 클래스. 혹은 엑티비티간에 intent 객체 전송을 위한 클래스.`

* 선언

  [`PHPRequest(url, listener)`]()
[`PHPRequest(url, userID, listener)`]()
[`PHPRequest(url, userID, userPW, listener)`]()
[`PHPRequest(url, gameName, userID, userPW, listener)`]()
[`PHPRequest(url, userName, userPhone, userEmail, userID, userPassword, listener)`]()
[`PHPRequest(url, userID, userPW, gameName, gameID, gamePW, userCh, listener)`]()

* 변수
```java
private Map<String, String> map;
```
* 메소드
  [`getParams`]()













## Function

### MainStartActivity
* 정의

  `앱 시작시 첫 화면. 로그인과 회원가입을 선택할 수 있다`

* 변수
```java
Button goLoginButton = findViewById(R.id.go_login);
Button goSignupButton = findViewById(R.id.go_signup);
```

* 기능
```java
@Override
public void onClick(View view) { // code... };
```

## Static Variables
### lastChecked
* 정의

  `리사이클러뷰에서 사용되는 체크박스 집합`

* Object type

  `CheckBox`
### lastCheckedPos
* 정의

  `리사이클러뷰에서 사용되는 선택 위치. 사용자가 마지막으로 선택한 항목의 위치.`
* Object type

  `int`