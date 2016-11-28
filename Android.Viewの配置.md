## レイアウト構成
下記の、1,2,3の順に重なる

## 1. activity_main.xml (R.layout.activity_main) メインアクティビティのレイアウト
* RelativeLayout (R.id.activity_main) コンテンツView
  * linearLayout (R.id.scheduleLabel)
    * TextView (R.id.scheduleTitle) スケジュール名を表示
  * LinearLayout (R.id.buttonArea) ボタンを置くViewGroup
    * ImageButton (R.id.imageButton) ダミーボタン
    * TextView (R.id.textView) ダミーテキスト
  * ScrollView (R.id.scheduleLabel) スクロールView。Cardレイアウトを並べる。
![メインアクティヴィティのレイアウト](https://github.com/horikawa-bemax/tobishien2/wiki/activity_main.jpg)

## 2. LinearLayout プログラムで動的に作成されるLinearLayout。1.のscrollViewの上に乗る。
* LinearLayout() 


以下の2つは、Cardのレイアウト。2.の上に乗る。
## 3-1. rectanglecardlayout.xml (R.layout.rectanglecardlayout) 長方形のCardレイアウト
* LinerLayout (R.id.CardBase)
  * ImageView (R.id.cardImage)
  * TextView (R.id.cardText)

## 3-2. squarecardlayout.xml (R.layout.aquarecaardlayout) 正方形のCardレイアウト
* LinerLayout (R.id.CardBase)
  * ImageView (R.id.cardImage)
  * TextView (R.id.cardText)