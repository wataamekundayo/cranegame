# クレーン＆プライズ帳（Androidアプリ版）

`クレーン収支帳.html` と `プライズ登場カレンダー.html` を1つのAndroidアプリ（Kotlin + WebView + BottomNavigationView）にまとめたプロジェクトです。

## 特徴
- 下部ナビゲーションで **「クレーン収支帳」** と **「登場カレンダー」** を切り替え可能
- `SharedPreferences` 連携の `localStorage` ブリッジにより、収支データや入荷メモを端末内に保存可能
- 外部リンク（プライズカレンダー / クレーン収支帳など）はAndroidのブラウザで開くよう制御

## ビルド方法（Android Studio）
1. Android Studio で本フォルダ（`CranePrizeApp`）を開きます。
2. Gradle 同期完了後、実機またはエミュレータを選択して **Run（▶）** を押すとインストール・起動できます。
3. APKを作りたい場合は、上部メニューの **Build > Build Bundle(s) / APK(s) > Build APK(s)** を実行してください。
