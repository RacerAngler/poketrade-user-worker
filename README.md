# PokéTrade User Worker

PokéTrade Board の一般ユーザー向け軽量Workerです。あなた自身のCloudflareアカウントにデプロイし、あなた自身のKVにデータを保存します。

- Cloud Board Share（81体以上のクラウドQR・リンクQR）
- オリジナル画像（衣装・背景）の共有
- 片道QR Host Inbox

ROカタログと管理APIは含みません。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Racerangler/poketrade-user-worker)

## セットアップ

1. PokéTrade Board のセットアップ画面（STEP 1）で書き込み用合言葉（`UPLOAD_KEY`）を生成し、コピーしてください。
2. 上の **Deploy to Cloudflare** ボタンを押し、画面の指示に従ってください。WorkerとKV名前空間（バインディング名 `MEDIA_KV`）が、あなたのアカウントに自動で作成・紐付けされます。セットアップ画面に表示される `UPLOAD_KEY` 欄に、STEP 1でコピーした合言葉を貼り付けてデプロイしてください（Secret型で自動登録されます）。CloudflareとGitHubの無料アカウントが必要です。
3. デプロイ完了後に表示されるWorker URL（`https://〇〇.workers.dev`）を控えてください。
4. セットアップ画面（STEP 3）でWorker URLと合言葉を入力し、接続テストを実行してください。

手動でWorkerを作成する場合は、作成したWorkerの **Settings → Variables and Secrets** で、Typeを **Secret**、Variable nameを `UPLOAD_KEY` としてSTEP 1の合言葉を登録してください。通常変数（Text）で登録すると、再デプロイ時に消えてしまいます。

合言葉（`UPLOAD_KEY`）は、あなただけが知る値にしてください。第三者に渡したり、公開リポジトリに書いたりしないでください。

## 構成

- `src/index.js` — Worker本体（単一ファイル、依存なし）
- `wrangler.jsonc` — Worker名、互換日付、KVバインディング宣言。KVの `id` はプレースホルダで、Deploy時にあなたのアカウントで作成された名前空間のIDに置き換わります
- `package.json` — デプロイ用スクリプトとバインディング説明
- `.dev.vars.example` — Deployセットアップ画面に `UPLOAD_KEY` 入力欄を表示するための定義（値は空）
