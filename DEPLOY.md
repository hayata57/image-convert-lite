# Cloudflare Workers Static Assets への公開

本番は https://image.sakutio.com/ です。公開対象とルーティングは `wrangler.toml` で確認します。

## 前提

- 画像変換は **すべてブラウザ内** で完結します（サーバーへ画像は送信されません）
- ビルド成果物は静的ファイルのみ（`dist/`）
- Web Worker は Vite ビルド時に別チャンクとして `dist/assets/` に出力されます

## ローカルでの本番確認

リポジトリ直下で Node.js 20.19 以上の LTS 版を使用します。

```bash
npm ci
npm run build
npm run preview
```

ブラウザで `http://localhost:4173/` を開き、以下を確認してください。

- 画面が表示される
- 画像の読み込み・変換（JPG / PNG / WebP）
- ZIP / 個別ダウンロード
- 変換時間診断で `process mode: worker`
- ブラウザコンソールにエラーがない

## SPA ルーティング（/guide の直接アクセス）

本アプリは React Router（`/` と `/guide`）を使用しています。  
Cloudflare Workers の静的アセット設定で、存在しないパスへのナビゲーションにも
`index.html` を返すようにしています（`wrangler.toml`）。

```toml
[assets]
directory = "./dist"
not_found_handling = "single-page-application"
```

`/* → /index.html` 形式の `public/_redirects` 包括ルールは、Workers 側の検証で
デプロイ失敗や意図しないリダイレクトの原因になることがあるため使用していません。

## ビルドの確認箇所

`package.json` の prebuild で共通ヘッダー・フッターを検証します。build では型チェック、Vite ビルド、静的ページへの共通部品の組み込みを順に実行します。
