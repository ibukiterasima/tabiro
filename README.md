# tabiro

みんなで旅の計画をつくる、アカウント不要の共有ボード。

## 公開

`main` ブランチへの push で GitHub Actions が GitHub Pages に静的サイトを公開します。リポジトリ設定で Pages の source を「GitHub Actions」にしてください。

## Supabase の準備

1. この会話内の SQL を Supabase SQL Editor に貼り付けて実行します（SQL ファイルはリポジトリに含めていません）。
2. `config.js` にブラウザー用の Supabase URL と publishable key を設定します。
3. GitHub Pages の公開完了後、共有リンクを開きます。

ボード URL は `/123456789012` 形式。URLを知っている人は閲覧・編集できます。機密情報を投稿せず、信頼できる人とだけ共有してください。Supabase の secret/service-role key はブラウザー設定や GitHub に入れないでください。
