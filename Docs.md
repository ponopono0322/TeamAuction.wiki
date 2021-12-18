# *HOW TO READ..*
## 분류(클래스만 정의된 파일(Class)/상호작용형 파일(Function)
### [파일이름]() *해당 파일 소스코드 링크입니다*
* 정의

  `사용 이유에 대해 기술합니다`

* 선언

  [`생성자`]() *해당 파일의 소스코드 선언 라인으로 이동합니다*

* 변수
```
// 사용된 변수들을 기술합니다
```

* 메소드
```
// 파일 내부에 정의된 함수들이 나열됩니다
// 각각의 함수명마다 선언 위치(라인) 링크로 연결됩니다
```

## Class
### [GameAccountInfo](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java)
* 정의

  `Intent에 객체를 넣어 전송하기 위한 클래스`

* 선언

  [`GameAccountInfo()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L17)

* 변수
```java
private String LoginID;            // 계정 아이디
private String LoginPW;            // 계정 비밀번호
private String gameName;           // 게임 이름
private String characterName;      // 게임 캐릭터 이름
private String gamePublisherID;    // 게임 계정 아이디
private String gamePublisherPW;    // 게임 계정 비밀번호
```
* 메소드

  [`setGameName(gameName)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L19)
[`setCharacterName(characterName)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L22)
[`setGamePublisherID(setGamePublisherID)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L25)
[`setGamePublisherPW(gamePublisherPW)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L26)
[`setLoginID(loginID)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L27)
[`setLoginPW(loginPW)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L28)
[`getGameName()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L30)
[`getCharacterName()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L33)
[`getGamePublisherID()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L34)
[`getGamePublisherPW()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L37)
[`getLoginID()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L40)
[`getLoginPW()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L41)
[`resetData()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L43)

### [RecyclerViewAdapter](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java)
* 정의

  `리사이클러 뷰 정의를 위한 클래스`
* 선언

  [`RecyclerViewAdapter(ArrayList<ListViewItem> list)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java#L21)
* 변수
```java
private ArrayList<RecyclerItem> mData;       // 리스너 객체 참조를 저장하는 변수
private OnItemClickListener mListener;       // 리스너
private static CheckBox lastChecked;         // 체크박스 하나만 고르게 하는 것
protected static int lastCheckedPos;         // 체크박스 하나만 고르게 하는 것
```
* 메소드

  [`setOnItemClickListener(OnItemClickListener listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java#L30)
[`onBindViewHolder(SimpleTextAdapter.ViewHolder holder, int position)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java#L112)
[`getItemCount()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java#L124)
[`BoxChanger(SimpleTextAdapter.ViewHolder holder, int position)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java#L128)
[`removeAt(int position)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java#L162)

### ViewHolder
* 정의

  `RecyclerViewAdapter 클래스 아래 정의된 리사이클러 뷰 홀더`

* 선언

  [`ViewHolder(View itemView)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewAdapter.java#L46)

* 변수

```java
TextView title, desc;
CheckBox checkBox;
ImageButton deleteBox;
```
* 메소드

  `None`

### [PHPRequest](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java)
* 정의

  `php 통신을 위해 HashMap을 만드는 클래스. 혹은 엑티비티간에 intent 객체 전송을 위한 클래스`

* 선언

  [`PHPRequest(url, listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L73)
[`PHPRequest(url, userID, listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L65)
[`PHPRequest(url, userID, userPW, listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L56)
[`PHPRequest(url, gameName, userID, userPW, listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L46)
[`PHPRequest(url, userName, userPhone, userEmail, userID, userPassword, listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L34)
[`PHPRequest(url, userID, userPW, gameName, gameID, gamePW, userCh, listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L20)
[`PHPRequest(url, GameName, ItemName, ItemQuantity, ItemPrice, GameID, GameNickname, listener)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L80)

* 변수
```java
private Map<String, String> map;
```
* 메소드

  [`getParams`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PHPRequest.java#L94)

### [CheckableLinearLayout](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/CheckableLinearLayout.java)
* 정의

  `체크박스에 관해서 직접 설정하기 위해 만든 클래스`

* 선언

  [`CheckableLinearLayout(Context context, AttributeSet attrs)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/CheckableLinearLayout.java#L17)

* 변수
```java
// 변수 없음
```

* 메소드
  [`isChecked()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/CheckableLinearLayout.java#L24)
[`toggle()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/CheckableLinearLayout.java#L32)
[`setChecked(boolean checked)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/CheckableLinearLayout.java#L40)

### [ListViewAdapter](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java)
* 정의

  `리스트뷰 어뎁터를 정의하는 클래스`

* 선언

  [`ListViewAdapter()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L26)

* 변수
```java
private ArrayList<ListViewItem> listViewItemList; // Adapter에 추가된 데이터를 저장하기 위한 ArrayList
private ArrayList<ListViewItem> filteredItemList; // 필터링된 결과 데이터를 저장하기 위한 ArrayList
Filter listFilter;
final int pos;
final Context context;
ListViewItem listViewItem;
```

* 메소드

  [`getCount()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L32)
[`getView(int position, View convertView, ViewGroup parent)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L38)
[`getItemId(int position)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L66)
[`getItem(int position)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L72)
[`addItem(Drawable icon, String text, String msg)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L77)
[`getFilter()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L89)
[`publishResults(CharSequence constraint, FilterResults results)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L124)
[`addAuctionItem(Drawable icon, String text, String msg, String uninum, String regnum)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L138)
[`performFiltering(CharSequence constraint)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewAdapter.java#L100)

### [ListViewItem](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java)
* 정의

  `리스트뷰 안에 들어가는 항목들을 정의하는 클래스`

* 선언

  [`ListViewItem()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L5)

* 변수
```java
private Drawable icon;      // 이미지
private String text;        // 텍스트 1
private String massage;     // 텍스트 2
private String uninumber;   // 텍스트 3
private String regnumber;   // 텍스트 4
private boolean isSelected; // 선택 부울
```

* 메소드

  [`setIcon(Drawable icon)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L13)
[`setText(String text)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L16)
[`setMassage(String massage)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L19)
[`setUninumber(String uninumber)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L22)
[`setRegnumber(String regnumber)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L23)
[`setSelected(boolean selected)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L24)
[`getIcon()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L26)
[`getText()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L29)
[`getMassage()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L32)
[`getUninumber()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L35)
[`getRegnumber()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L36)
[`getSelected()`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ListViewItem.java#L37)

### [RecyclerViewDecoration](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewDecoration.java)
* 정의

  `리사이클러뷰 간격에 관련된 클래스`

* 선언

  [`RecyclerViewDecoration(int divHeight)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewDecoration.java#L16)

* 변수
```java
private final int divHeight;        // 아이템 간의 간격
```

* 메소드
  [`getItemOffsets(@NonNull Rect outRect, @NonNull View view, @NonNull RecyclerView parent, @NonNull RecyclerView.State state)`](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/RecyclerViewDecoration.java#L21)








## Function

### [MainStartActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/MainStartActivity.java)
* 정의

  `앱 로고와 로그인과 회원가입 버튼이 있고, 이 버튼에 클릭 이벤트를 설정해서 각각의 페이지를 이동한다`

* 변수
```java
Button goLoginButton;    // 로그인화면 전환 버튼
Button goSignupButton;   // 회원가입 화면 전환 버튼
Intent intent;           // Intent로 엑티비티 간 데이터 전송
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... };
```

### [MainLoginActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/MainStartActivity.java)
* 정의

  `아이디와 비밀번호 입력 필드와 로그인 버튼이 있다. 이 입력필드와 로그인 버튼으로 로그인을 수행할 수 있다. 텍스트 뷰 형태로 만들어둔 문구에 터치 이벤트를 넣어 비밀번호를 찾거나 회원가입을 할 수 있는 엑티비티를 넘어갈 수 있다`

* 변수
```java
private EditText login_id, login_pw;    // 로그인을 위한 아이디와 비밀번호를 입력받는 필드
private GameAccountInfo account_data;   // 계정 정보를 갖고 있기 위한 객체
ImageButton back_button;                // 뒤로가기를 위한 이미지 버튼
Button button;                          // 로그인 버튼
Intent intent;                          // Intent로 엑티비티 간 데이터 전송
String purl;                            // 통신할 php 주소
PHPRequest validateRequest;             // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                     // 큐를 생성
TextView return_signup_textview;        // 회원가입 텍스트뷰
TextView return_find_password;          // 비밀번호 찾기 텍스트뷰
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [MainSignupActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/MainSignupActivity.java)
* 정의

  `이름, 전화번호, 이메일, 아이디, 비밀번호, 비밀번호 확인 입력필드와 아이디 중복검사, 회원가입 버튼을 가지고 있다. 이미 회원가입을 했다면 텍스트뷰 클릭 이벤트를 통해 바로 이동할 수 있다`

* 변수
```java
// 회원가입에 필요한 데이터를 입력받는 필드들
private EditText join_email, join_password, join_pwck, join_name, join_phone, join_id;
private boolean validate = false;  // 아이디 중복검사시 성공 여부를 받는 boolean 값
private AlertDialog dialog;        // 경고창을 띄우는 변수
ImageButton back_button;           // 이미지 버튼을 정의
Button checkIdButton;              // 아이디 중복검사를 수행하는 버튼
Intent intent;                     // Intent로 엑티비티 간 데이터 전송
String purl;                       // 통신할 php 주소
PHPRequest validateRequest;        // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                // 큐를 생성
Button SignUpButton;               // 회원가입 버튼
TextView goLoginButton;            // 로그인화면으로 바로 이동하는 텍스트뷰
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [MainPasswordActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/MainPasswordActivity.java)
* 정의

  `이메일 입력 필드와 비밀번호 찾기 버튼이 있다`

* 변수
```java
ImageButton back_button;     // 뒤로가기 버튼
Button send_email;           // 이메일 전송 버튼
Intent intent;               // Intent로 엑티비티 간 데이터 전송

```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

```

### [MainActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/MainActivity.java)
* 정의

  `리사이클러뷰, 계정 추가버튼, 경매장 이동버튼이 있다`

* 변수
```java
RecyclerView mRecyclerView;          // 리사이클러뷰 정의
RecyclerViewAdapter mAdapter;        // 리사이클러뷰 어뎁터 정의
ArrayList<ListViewItem> mList;       // 리사이클러뷰 안에 들어갈 객체 정의
// 엑티비티 콜백 변수, intent에 대한 응답을 받아줌
private ActivityResultLauncher<Intent> mStartForResult;
private int last_pos;                // 리사이클러뷰 안에 정의된 체크박스의 마지막 위치 변수
private GameAccountInfo accountInfo; // 계정 정보에 대한 객체
Intent account_info;                 // intent를 받아옴
Intent intent;                       // Intent로 엑티비티 간 데이터 전송
String purl;                         // 통신할 php 주소
PHPRequest validateRequest;          // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                  // 큐를 생성
ImageButton go_logout;               // 뒤로가기 버튼
ImageView add_account;               // 새로운 연동 계정 추가 버튼
RecyclerViewAdapter mAdapter;        // 리사이클러뷰에 어뎁터 객체 지정.
Button go_login;                     // 로그인 버튼
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// 액티비티 콜백 함수 재정의
@Override
public void onActivityResult(ActivityResult result) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

// 리사이클러뷰에 데이터 추가를 위한 함수
public void addItem(String title, String desc, Boolean checkbox) { // code... }

```

### [GameLoginActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameLoginActivity.java)
* 정의

  `아이디와 비밀번호 입력 필드와 로그인 버튼이 있다`

* 변수
```java
private EditText game_id, game_pw;      // 게임 로그인 아이디, 비밀번호 입력 필드
private GameAccountInfo accountInfo;    // 계정 정보를 받기 위한 GameAccountInfo 객체 생성
Intent account_info;                    // intent를 받아옴
Intent intent;                          // Intent로 엑티비티 간 데이터 전송
TextView gameName;                      // 게임 이름 텍스트뷰
Button publisher_login_btn;             // 로그인 버튼
String purl;                            // 통신할 php 주소
PHPRequest validateRequest;             // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                     // 큐를 생성
ImageButton back_add_publisher;         // 뒤로가기 버튼
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [GameListActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameListActivity.java)
* 정의

  `리스트뷰와 체크한 리스트의 정보를 받아 넘기는 버튼이 있다`

* 변수
```java
private ListViewAdapter adapter;        // 리스트뷰 어뎁터
private ListView listview;              // 리스트뷰
private GameAccountInfo accountInfo;    // 계정 정보를 받기 위한 GameAccountInfo 객체 생성
Intent account_info;                    // intent를 받아옴
Intent intent;                          // Intent로 엑티비티 간 데이터 전송
ImageButton go_main;                    // 뒤로가기 버튼
String purl;                            // 통신할 php 주소
PHPRequest validateRequest;             // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                     // 큐를 생성
Button publisher_login;                 // 로그인 버튼
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [GameChActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/GameChActivity.java)
* 정의

  `캐릭터 선택 리스트뷰와 계정연동버튼이 있다`

* 변수
```java
private GameAccountInfo accountInfo;    // 계정 정보를 받기 위한 GameAccountInfo 객체 생성
Intent account_info;                    // intent를 받아옴
Intent intent;                          // Intent로 엑티비티 간 데이터 전송
ImageButton CanalAdda;                  // 뒤로가기 버튼
ListView listview;                      // 리스트뷰 변수
ListViewAdapter adapter;                // 리스트뷰 어뎁터
String purl;                            // 통신할 php 주소
PHPRequest validateRequest;             // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                     // 큐를 생성
Button selectCharacter;                 // 캐릭터 선택 버튼
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [PopupActivity](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/PopupActivity.java)
* 정의

  `팝업창을 구성하는 엑티비티형 dialog`

* 변수
```java
TextView txtText;                   // 어떤 알림인지 알려주기 위한 텍스트 뷰
Button yes_btn, no_btn;             // 확인, 취소 버튼
int request_num_yes, request_num_no;// 보내줄 intent 값
Intent intent;                      // 데이터 가져오기
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

//확인 버튼 클릭
public void mOnClose(int i) { // code... }

// 바깥레이어 클릭시 안닫히게 하는 함수
@Override
public boolean onTouchEvent(MotionEvent event) { // code... }

// 안드로이드 백버튼 막기 함수
@Override
public void onBackPressed() { // code... }

```

### [AuctionScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/AuctionScreen.java)
* 정의

  `경매 아이템 목록, 구입, 판매, 필터링, 내 아이템 목록, 로그아웃 버튼이 있다`

* 변수
```java
// 판매중인 아이템 화면 버튼, 내 아이템 화면 버튼, 구매하기 버튼
private Button moveSellingButton, moveMyitemButton, buyingbutton;
private ImageButton backButton;         // 뒤로가기 버튼
private TextView UserCharName;          // 유저 게임 닉네임 텍스트뷰
private GameAccountInfo accountInfo;    // 계정 정보에 대한 객체
Intent account_info;                    // intent를 받아옴
Intent intent;                          // Intent로 엑티비티 간 데이터 전송
String purl;                            // 통신할 php 주소
PHPRequest validateRequest;             // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                     // 큐를 생성
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

// afterTextChanged 함수 재정의
@Override
public void afterTextChanged(Editable edit) { // code.. }

// beforeTextChanged 함수 재정의
@Override
public void beforeTextChanged(CharSequence s, int start, int count, int after) { // code.. }

// onTextChanged 함수 재정의
@Override
public void onTextChanged(CharSequence s, int start, int before, int count) { // code.. }
```

### [BuyingScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/BuyingScreen.java)
* 정의

  `원하는 수량을 입력하는 입력필드, 구입, 취소 버튼과 아이템에 대한 정보를 보여주는 텍스트 필드가 있다`

* 변수
```java
private EditText editTextquantity;              //수량을 입력할 수 있는 에티트 텍스트 뷰
private GameAccountInfo accountInfo;            // 계정 정보에 대한 객체
private TextView ItemName, ItemInfo, ItemPrice; // 아이템 이름, 정보, 가격이 들어갈 텍스트 뷰
Button yes_btn, no_btn;                         // 확인, 취소 버튼
Intent intent;                                  // 로그인 계정 정보 받기
String Uninum;                                  //구매하려는 아이템의 Uninum 받아옴
String Regnum;                                  //구매하려는 아이템의 Reginum 받아옴
Intent account_info;                            // 로그인 계정 정보 받기
String purl, purl2;                             // 통신할 php 주소
PHPRequest validateRequest, validateRequest2;   // 데이터 전송을 위한 데이터 세팅
RequestQueue queue, queue2;                     // 큐를 생성

```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [DeleteScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/DeleteScreen.java)
* 정의

  `삭제할 아이템 정보 텍스트, 버튼이 있다`

* 변수
```java
private GameAccountInfo accountInfo;                              // 계정 정보에 대한 객체
private TextView ItemName, ItemInfo, ItemPrice, ItemQuen;         // 아이템 이름, 정보, 가격, 수량이 들어갈 텍스트 뷰
Button yes_btn, no_btn;                                           // 확인, 취소 버튼
String myGameName;                                                // 게임 이름 정보 가져오기
String myCharName;                                                // 게임 캐릭터 닉네임 정보 가져오기
String purl, purl2, purl3;                                        // 통신할 php 주소
PHPRequest validateRequest, validateRequest2, validateRequest3;   // 데이터 전송을 위한 데이터 세팅
RequestQueue queue, queue2, queue3;                               // 큐를 생성
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [FixScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/FixScreen.java)
* 정의

  `판매중인 아이템 정보를 보여주는 텍스트와 수정 버튼, 수량 조정 입력필드가 있다`

* 변수
```java
private EditText editTextcost, editTextquantity;   // 가격, 수량을 입력할 수 있는 에티트 텍스트 뷰
private GameAccountInfo accountInfo;               // 계정 정보에 대한 객체
private TextView ItemName, ItemInfo;               // 아이템 이름, 정보가 들어갈 텍스트 뷰
Button yes_btn, no_btn;                            // 확인, 취소 버튼
String myGameName;                                 // 게임 이름 정보 가져오기
String myCharName;                                 // 게임 캐릭터 닉네임 정보 가져오기
String Uninum;                                     // 구매하려는 아이템의 Uninum 받아옴
String Regnum;                                     // 구매하려는 아이템의 Reginum 받아옴
Intent account_info;                               // intent를 받아옴
Intent intent;                                     // Intent로 엑티비티 간 데이터 전송
String purl, purl2, purl3;                         // 통신할 php 주소
PHPRequest validateRequest;                        // 데이터 전송을 위한 데이터 세팅
RequestQueue queue, queue2, queue3;                // 큐를 생성
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [SellingItemScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/SellingItemScreen.java)
* 정의

  `나의 경매 아이템 목록이 나오는 리스트뷰, 삭제버튼, 내 잔고 금액을 보여주는 텍스트가 있다`

* 변수
```java
private GameAccountInfo accountInfo;    // 계정 정보에 대한 객체
private TextView UserCharName;          // 유저 게임 닉네임 텍스트뷰
private ImageButton backButton;         // 뒤로가기 버튼
private TextView money;                 // 유저 게임 돈 텍스트뷰
ListViewAdapter adapter;                // 어뎁터 선언
Intent account_info;                    // 로그인 계정 정보 받기
Intent intent;                          // Intent로 엑티비티 간 데이터 전송
String purl;                            // 통신할 php 주소
PHPRequest validateRequest;             // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                     // 큐를 생성
Button fixingbutton, dropingbutton;     // 수정, 삭제 버튼
```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [SellingScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/SellingScreen.java)
* 정의

  `판매하려는 아이템 정보, 등록, 입력을 할 수 있다`

* 변수
```java
private EditText editTextcost, editTextquantity;  // 가격, 수량을 입력할 수 있는 에티트 텍스트 뷰
private GameAccountInfo accountInfo;              // 계정 정보에 대한 객체
private TextView ItemName, ItemInfo;              // 아이템 이름, 정보가 들어갈 텍스트 뷰
Button yes_btn, no_btn;                           // 확인, 취소 버튼
Intent account_info;                              // 로그인 계정 정보 받기
Intent intent;                                    // Intent로 엑티비티 간 데이터 전송
String purl;                                      // 통신할 php 주소
PHPRequest validateRequest;                       // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                               // 큐를 생성

```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

### [ItemCheckScreen](https://github.com/ponopono0322/TeamAuction/blob/master/app/src/main/java/com/example/teamauction/ItemCheckScreen.java)
* 정의

  `판매하려는 아이템 정보, 등록, 입력을 할 수 있다`

* 변수
```java
private GameAccountInfo accountInfo;              // 계정 정보에 대한 객체
private TextView UserCharName;                    // 유저 게임 닉네임 텍스트뷰
private ImageButton backButton;                   // 뒤로가기 버튼
private TextView money;                           // 유저 게임 돈 텍스트뷰
private Button sellingbutton;                     // 판매하기 버튼
ListView listview;                                // 리스트 뷰
Intent account_info;                              // 로그인 계정 정보 받기
Intent intent;                                    // Intent로 엑티비티 간 데이터 전송
String purl;                                      // 통신할 php 주소
PHPRequest validateRequest;                       // 데이터 전송을 위한 데이터 세팅
RequestQueue queue;                               // 큐를 생성

```

* 기능
```java
// 버튼 작동에 관한 함수 재정의
@Override
public void onClick(View view) { // code... }

// onResponse 함수 재정의
@Override
public void onResponse(String response) { // code... }

```

## Php
### [Buy](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/Buy.php)
### [BuyItemInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/BuyItemInfo.php)
### [CharacterList](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/CharacterList.php)
### [CostInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/CostInfo.php)
### [Del](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/Del.php)
### [DelCostInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/DelCostInfo.php)
### [Delete](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/Delete.php)
### [FixItemInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/FixItemInfo.php)
### [GameAuction](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/GameAuction.php)
### [GameList](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/GameList.php)
### [Login](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/Login.php)
### [Money](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/Money.php)
### [MyGameAndCharacter](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/MyGameAndCharacter.php)
### [MyGameList](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/MyGameList.php)
### [Register](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/Register.php)
### [SInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/SInfo.php)
### [SellInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/SellInfo.php)
### [SellItemInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/SellItemInfo.php)
### [Trade](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/Trade.php)
### [UserInfo](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/UserInfo.php)
### [UserValidate](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/UserValidate.php)
### [fix](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/fix.php)
### [gamelogin](https://github.com/ponopono0322/TeamAuction/blob/master/design/php/gamelogin.php)





## Static Variables
### lastChecked
* 정의

  `리사이클러뷰에서 사용되는 체크박스 집합`

* Object type

  `CheckBox`
### lastCheckedPos
* 정의

  `리사이클러뷰에서 사용되는 선택 위치. 사용자가 마지막으로 선택한 항목의 위치`
* Object type

  `int`