# PokéTrade User Worker

PokéTrade Board の一般ユーザー向け軽量Workerです。あなた自身のCloudflareアカウントにデプロイし、あなた自身のKVにデータを保存します。

- Cloud Board Share（81体以上のクラウドQR・リンクQR）
- オリジナル画像（衣装・背景）の共有
- 片道QR Host Inbox

ROカタログと管理APIは含みません。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Racerangler/poketrade-user-worker)

## セットアップ

1. 上の **Deploy to Cloudflare** ボタンを押し、画面の指示に従ってください。WorkerとKV名前空間（バインディング名 `MEDIA_KV`）が、あなたのアカウントに自動で作成・紐付けされます。CloudflareとGitHubの無料アカウントが必要です。
2. デプロイ完了後に表示されるWorker URL（`https://〇〇.workers.dev`）を控えてください。
3. PokéTrade Board のセットアップ画面（STEP 2）で書き込み用合言葉を生成し、作成したWorkerの **Settings → Variables and Secrets** で、Typeを **Secret**、Variable nameを `UPLOAD_KEY` として登録してください。通常変数（Text）で登録すると、再デプロイ時に消えてしまいます。
4. セットアップ画面（STEP 3）でWorker URLと合言葉を入力し、接続テストを実行してください。

合言葉（`UPLOAD_KEY`）は、あなただけが知る値にしてください。第三者に渡したり、公開リポジトリに書いたりしないでください。

## 構成

- `src/index.js` — Worker本体（単一ファイル、依存なし）
- `wrangler.jsonc` — Worker名、互換日付、KVバインディング宣言。KVの `id` はプレースホルダで、Deploy時にあなたのアカウントで作成された名前空間のIDに置き換わります
- `package.json` — デプロイ用スクリプトとバインディング説明
