# クレーン＆プライズ（GitHub Pages / PWA版）

このフォルダーをGitHubリポジトリのルートにアップロードし、GitHub Pagesで公開してからPWABuilderにURLを入力する構成です。

## 含まれる機能
- `収支帳`: クレーンゲームの記録をブラウザ内の localStorage に保存します。
- `登場カレンダー`: `calendar-data.json` のプライズ予定を表示します。入荷メモも端末・ブラウザごとに保存します。
- PWAマニフェスト、Service Worker、192/512pxアイコンを設定済み。
- 2つの画面を1つのホーム画面アプリ内で切り替えられます。

## GitHub Pagesへの公開
1. GitHubで新しい公開リポジトリを作成します。
2. このフォルダー内のファイル・フォルダーをすべてリポジトリ直下へアップロードします（ZIPファイルそのものではありません）。
3. リポジトリの Settings → Pages → Build and deployment で `Deploy from a branch` を選び、`main` / `/(root)` を指定して保存します。
4. 公開された `https://ユーザー名.github.io/リポジトリ名/` をChromeで開き、収支帳・カレンダー・オフライン表示を確認します。
5. PWABuilder（https://www.pwabuilder.com/）に公開URLを入力し、Manifest / Service Worker の検査後、Android package を選んでAPK/AABを生成します。

## カレンダーデータの形式
元のカレンダーはClaude内データベースから予定を読み込む設計でした。GitHub Pagesではそのデータベースに接続できないため、PWA版は `calendar-data.json` を読み込む方式に変更しています。

`months` のキーは `YYYY-MM`、各月の `items` は配列です。各項目は元画面が使用するキーを保持してください。

```json
{
  "meta": {
    "checkedAt": "2026-12-20",
    "note": "掲載情報はメーカー発表を確認してください。",
    "sources": [{ "label": "公式サイト", "url": "https://example.com/" }]
  },
  "months": {
    "2026-12": {
      "items": [
        {
          "id": "sample-001",
          "t": "プライズ名",
          "d": "2026-12-25",
          "m": "バンダイスピリッツ",
          "l": "シリーズ名",
          "x": "取扱区分",
          "w": "",
          "ch": "取扱先情報"
        }
      ]
    }
  }
}
```

※上記は入力形式のサンプルで、実在する登場予定ではありません。実データは確認済みの情報に置き換えてください。

## 保存・同期について
- 収支帳と入荷メモは localStorage 保存です。同じブラウザ内では保持されますが、端末間・ブラウザ間で自動同期されません。
- カレンダーの予定データは公開JSONです。GitHub Pages上のJSONを更新すると利用者全員に同じ予定が表示されます。
- JSONに個人情報や非公開情報を入れないでください。
- 公開サイトのため、誰でも収支帳ページ自体を利用できますが、入力した記録は入力した端末のブラウザに保存されます。

## 更新後のキャッシュ
`calendar-data.json` はネット接続時に最新データを優先し、失敗時はキャッシュを利用します。HTML/JSを大きく更新した場合は `sw.js` の `CACHE_NAME` を `v2` などに変更してください。
