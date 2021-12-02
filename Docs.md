## Class
### GameAccountInfo
* 정의

  `Intent에 객체를 넣어 전송하기 위한 클래스`

* 선언

  [`GameAccountInfo()`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L11)

* 변수
```java
private String gameName;       // 게임 이름
private String characterName;  // 게임 캐릭터 이름
private String gamePublisherID;// 게임 계정 아이디
private String gamePublisherPW;// 게임 계정 비밀번호
```
* 메소드

  [`setGameName(gameName)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L15)
[`setCharacterName(characterName)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L18)
[`setGamePublisherID(setGamePublisherID)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L21)
[`setGamePublisherPW(gamePublisherPW)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L24)
[`getGameName()`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L28)
[`getCharacterName()`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L31)
[`getGamePublisherID()`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L34)
[`getGamePublisherPW()`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/GameAccountInfo.java#L37)
### SimpleTextAdapter
* 정의

  `리사이클러 뷰 정의를 위한 클래스`
* 선언

  [`SimpleTextAdapter(ArrayList<RecyclerItem> list)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/SimpleTextAdapter.java#L100)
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

  [`setOnItemClickListener(OnItemClickListener listener)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/SimpleTextAdapter.java#L42)
[`onBindViewHolder(SimpleTextAdapter.ViewHolder holder, int position)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/SimpleTextAdapter.java#L118)
[`getItemCount()`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/SimpleTextAdapter.java#L130)
[`BoxChanger(SimpleTextAdapter.ViewHolder holder, int position)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/SimpleTextAdapter.java#L134)
[`removeAt(int position)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/SimpleTextAdapter.java#L168)

### ViewHolder
* 정의

  `SimpleTextAdapter 클래스 아래 정의된 리사이클러 뷰 홀더`

* 선언

  [`ViewHolder(View itemView)`](https://github.com/ponopono0322/TeamAuction/blob/105490799570bd3bc5e886079e1601920a797821/app/src/main/java/com/example/teamauction/SimpleTextAdapter.java#L53)

* 변수

```java
TextView title, desc;
CheckBox checkBox;
ImageButton deleteBox;
```
* 메소드

  [`None`]
## Function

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