# Cloudflare Workers へのデプロイ（Next.js + vinext）— 画面操作だけで公開する

> **出典:**
> - Cloudflare 公式ドキュメントの原稿（GitHub `cloudflare/cloudflare-docs` の `production` ブランチ、`src/content/docs/workers/` 以下）
>   - `ci-cd/builds/index.mdx`（Workers Builds の概要・既存 Worker へのリポジトリ接続）
>   - `ci-cd/builds/configuration.mdx`（ビルド設定・ビルド時変数と実行時変数の違い）
>   - `ci-cd/builds/build-branches.mdx`（本番ブランチと Preview ビルド）
>   - `ci-cd/builds/git-integration/github-integration.mdx`（GitHub アプリの認可とインストール）
>   - `ci-cd/builds/automatic-prs.mdx`（自動設定 PR が作られる条件）
>   - `ci-cd/builds/build-image.mdx`（ビルド環境の Node.js / pnpm バージョン）
>   - `previews/get-started.mdx`、`previews/configuration.mdx`（Worker Previews）
>   - `framework-guides/web-apps/nextjs.mdx`、`static-assets/migration-guides/vercel-to-workers/nextjs.mdx`
>   - 公開ページ: https://developers.cloudflare.com/workers/ci-cd/builds/ ほか
> - vinext 公式ドキュメント: https://github.com/cloudflare/vinext/blob/main/docs/deploying/cloudflare.mdx （vinext.dev/docs/deploying/cloudflare の原稿）
>
> **取得日:** 2026年12月24日
>
> **ステータス:** Cloudflare 公式の Next.js ガイドは、新規プロジェクトでは OpenNext ではなく vinext を推奨している。vinext 本体は 1.0 を公開済みだが、Cloudflare 公式ガイドには「vinext is in beta」と記載がある（取得日時点）。Cloudflare CLI `cf` は 1.0 で一般提供。いずれも変化が速い領域のため、実装前に出典を再確認すること。
>
> **実機確認:** 2026年12月26〜27日に、小さなアプリ（vinext 1.4.9 / cf 1.4.0）で「2. 画面操作手順」のとおりに公開し、Secret と Neon への接続まで動くことを確認した。Preview（3 章）は未確認。
>
> **この資料の前提:** 利用者は端末（ターミナル）でコマンドを打たない。コードや設定ファイルの準備は Claude Code が行い、利用者は Cloudflare と GitHub の画面操作だけで公開まで進める。

---

## 0. 全体像

```
GitHub リポジトリ（Claude Code が push）
    ↓ push を検知
Workers Builds（Cloudflare 側で自動ビルド & デプロイ）
    ↓
Cloudflare Worker（アプリ本体 + 静的ファイル）  ← 利用者は画面で Secret を登録
    ↓ HTTPS
Neon（Postgres / Neon Auth）
```

### Vercel との対応表（操作感はほぼ同じ）

| Vercel でやっていたこと | Cloudflare での相当操作 |
| ---- | ---- |
| New Project → Import Git Repository | Worker を作る → **Settings → Builds → Connect** でリポジトリを接続 |
| Environment Variables に秘密情報を入力 | **Settings → Runtime variables and secrets** に **Secret** として入力 |
| Framework Preset / Build Command | **Settings → Build** の Build command（空）・Deploy command・Preview command |
| `main` に push → 本番デプロイ | 同じ（Workers Builds が本番ブランチを監視） |
| 他ブランチに push → Preview URL | 同じ（Worker Previews。PR にコメントで URL が付く） |
| Deployments 画面でログ確認 | **Deployments → View build history** |
| `xxx.vercel.app` | `xxx.<アカウント名>.workers.dev` |

### 用語

| 用語 | 意味 |
| ---- | ---- |
| Worker | Cloudflare 上のアプリ 1 つ分の単位。Vercel の「プロジェクト」に相当。 |
| Workers Builds | GitHub と接続して push ごとにビルド・デプロイする機能。Vercel の Git 連携に相当。 |
| vinext | Next.js を Workers 上で動かす Cloudflare 公式の仕組み。Claude Code が設定する。 |
| `cf` | Cloudflare の新しい CLI。ビルド時に Cloudflare 側で自動で使われる。利用者が打つ必要はない。 |
| `cloudflare.config.ts` | Worker 名や環境変数の宣言を書く設定ファイル。Claude Code がリポジトリに入れる。 |
| Secret | 秘密情報用の環境変数。画面で登録し、値は後から見られない。 |
| Preview | 本番以外のブランチ用の確認 URL。Vercel の Preview Deployment に相当。 |

---

## 1. 事前準備（Claude Code がリポジトリ側で行うこと）

利用者が画面操作に入る前に、Claude Code は以下をコミット・push しておく。

1. **vinext の導入**: 新規なら `pnpm create vinext-app@latest`、既存 Next.js なら
   `npx vinext init --platform=cloudflare --name <Worker 名> --cdn-cache=none --data-cache=none --image-optimization=none --no-prerender`
   （AI や CI は対話できないため、キャッシュと画像最適化のフラグを必ず指定する。ISR や画像最適化が要件にある場合だけ `response-store` / `cloudflare-images` に変える）
2. **`cloudflare.config.ts`** を確認・修正する
   - `worker.name` を **利用者が画面で作る Worker 名と同じ** にする（既定はリポジトリ名）。違うとビルドが失敗する
   - 秘密情報は `bindings.secret()`、秘密でない設定値は `bindings.text("値")` で宣言する（`cloudflare_env_vars.md` 参照）
   - `accountId` は書かなくてよい（Workers Builds が自分のアカウントでビルドするため）。もし「アカウントを選べない」系のエラーが出たら、利用者にダッシュボードの **Workers & Pages → Account details** にある Account ID を教えてもらい、`defineConfig` 直下に追記する。Account ID は秘密情報ではない
   - **次の 2 行を必ず入れる。** 画面で作った Hello World の Worker は「ログ有効・Preview URL 無効」が初期値で、設定ファイルと食い違うと `Aborting the upload operation because of conflicts` で公開が止まる。画面で Secret を変えたあとの公開でも同じ確認が働くため、公開後も消さない
     ```ts
     previewUrls: false,
     observability: { enabled: true, logs: { enabled: true } },
     ```
   - `vinext init` が生成した `assets.runWorkerFirst` の除外パターン（`"!/_next/static/*"` 等）は消さない
3. **`package.json`** に `packageManager` を正確なバージョンで固定する（例: `"packageManager": "pnpm@9.10.0"`）。Workers Builds はこの値でパッケージマネージャーのバージョンを決める。`deploy:vinext`（`create-vinext-app` なら `deploy`）スクリプトがあることを確認する。pnpm で「build scripts」の承認待ちと出たら、`"pnpm": { "onlyBuiltDependencies": ["workerd"] }` を追記する
4. **`tsconfig.json`** の `include` に `.cloudflare/types` を追加する。ESLint を使う場合は `.cloudflare/**`、`.vinext/**`、`dist/**` を無視対象に入れる
5. **`.gitignore`** に `dist/`、`.cloudflare/`、`.vinext/`、`.dev.vars*` があることを確認する
6. `wrangler.toml` / `wrangler.jsonc` は **作らない**（`cf` と `cloudflare.config.ts` に統一。Wrangler が混ざるとビルドが止まる）
7. 利用者に渡す情報を日本語でまとめる: **Worker 名**、**登録してもらう Secret の名前と値の取り方**（Neon Console のどこで取れるか）、**Build variables に入れる `NEXT_PUBLIC_*` の名前と値**

---

## 2. 画面操作手順（利用者が行うこと）

> 画面の文言は英語表記のまま記載している。Cloudflare の画面は更新されることがあるため、ボタン名が多少違う場合は近いものを選ぶ。

### Step 1. Cloudflare アカウントを作る

https://dash.cloudflare.com/sign-up でアカウントを作成する（無料プランで可）。

### Step 2. 先に空の Worker を作る

Secret は Worker が存在しないと登録できず、Secret がないままだと初回デプロイが失敗する。そのため **先に Worker だけ作っておく**。

1. 「Accounts」という一覧が出たら、使うアカウントの名前を押す
2. 左メニューの **Compute** を押し、出てきた中から **Workers & Pages** を選ぶ。**Compute** は、灰色の小さな見出し「Build」のすぐ下にある。「Build」は見出しなので押せない（画面の幅が狭いときは左上の三本線を押すとメニューが出る）
3. **+ Create application** を押し、開いた一覧から **Start with Hello World!** を選ぶ
4. **Worker name** に最初から入っている自動の名前を消し、Claude Code から伝えられた **Worker 名**（通常はリポジトリ名）を入力する。後ろの `.<アカウント名>.workers.dev` はそのまま。この名前は後から変えない
5. **Protect with Cloudflare Access** はオフのまま、**Deploy** を押す。`https://<Worker 名>.<アカウント名>.workers.dev` という URL ができる（この時点では「Hello World」が表示される）
6. できた URL をコピーしてメモしておく（動画・画像を扱うアプリでは R2 の設定で使う）

> URL の `<アカウント名>` は、GitHub や Neon の名前ではなく、Cloudflare が自分のアカウントに付けた workers.dev 用の名前（サブドメイン）。自分で組み立てず、画面に出た URL をそのままコピーしてもらう。

### Step 3. Secret（秘密情報）を登録する

1. 作った Worker を開き **Settings** タブを押す（見えないときは、タブの右の **>** を押すか、画面の幅を広げる）
2. **Runtime variables and secrets** の **+ Add variable** を押す
3. **Key** に Claude Code から伝えられた名前（例: `DATABASE_URL`）を入力する
4. **Value の右にある「Secret」に必ずチェックを入れる**。最初はチェックが入っていない。忘れると、値が見えたまま登録される
5. **Value** に値を貼り付ける。複数ある場合は **+ Add** で続けて追加する
6. **Add variable and deploy** を押す
7. 一覧の Type が **Secret**、Value が **Value encrypted** になっていれば成功。Type が違う場合は、ゴミ箱のボタンで消して入れ直す

> **値を貼った画面は撮影しない・人に送らない。** オンライン会議で画面を共有している場合は、鍵や接続文字列が出る画面を開く前に共有を止める。接続文字列にはパスワードが含まれる。写ってしまったら、Neon でパスワードを作り直し、Cloudflare の値も新しいものに入れ直す。

> 秘密でない設定値（`bindings.text()` で宣言したもの）は `cloudflare.config.ts` に値が書かれているので、画面での登録は不要。
> 名前は `cloudflare.config.ts` の宣言と **1 文字も違わないように** する。

### Step 4. GitHub リポジトリを接続する

1. 同じ Worker の **Settings** を下へ進み、**Builds** の **Connect** を押す
2. **GitHub** を選ぶ。初回は GitHub の画面に移るので、**Cloudflare Workers & Pages** アプリを自分のアカウント（または組織）にインストールし、対象リポジトリへのアクセスを許可する（**Only select repositories** で対象だけ選ぶのが安全）
   - 以前に別のアプリでつないだことがある場合は、許可済みのリポジトリしか一覧に出ない。[GitHub のアプリ設定](https://github.com/settings/installations) で **Cloudflare Workers and Pages** の **Configure** → **Repository access** の **Select repositories** から追加して **Save** を押し、もう一度 **Connect** を開く。すでに選ばれているものは外さない
3. **Repository** で対象のリポジトリを選ぶ
4. **ビルド設定** を次のように入力する

| 項目 | 入力値 |
| ---- | ------ |
| Production branch | `main` |
| Build command | **空欄**（`npx cf build` などが入っているので消す） |
| Deploy command | `pnpm run deploy:vinext`（`create-vinext-app` で作った場合は `pnpm run deploy`） |
| Preview command | `pnpm exec vinext-cloudflare previews deploy` |
| Path（**Advanced settings** の中） | `/` のまま（アプリがリポジトリ直下にある場合） |
| API token（**Advanced settings** の中） | 自動で選ばれたもののまま |
| Build variables and secrets | `NEXT_PUBLIC_*` で始まる値をここに入れる（Claude Code から伝えられたもの）。ビルド時に埋め込まれる値で、Step 3 の Secret とは別物 |

npm を使うプロジェクトなら `npm run deploy:vinext` / `npx vinext-cloudflare previews deploy` に読み替える。

理由: 初期値はリポジトリの内容で変わり、`npx wrangler deploy` のことも `npx cf deploy --prebuilt` のこともある。前者は Wrangler の設定ファイルを探すため、`cloudflare.config.ts` のプロジェクトでは失敗する。後者のままで公開できるかは未確認なので、vinext 公式の案内どおりに書き換える。また Deploy / Preview command は内部でビルドも行うので、Build command は空にする。

5. 右下の **Connect** を押す。「You can now push a commit…」と出れば接続できている。接続後の画面では Preview command が **Version command** という名前で表示される

### Step 5. 最初のデプロイを起こす

接続しただけではビルドは始まらない。GitHub に何か変更が届くと、それを合図に公開が始まる。利用者には、**このアプリを作った Claude Code Web のチャット** に次のように送ってもらう：「Cloudflare を接続したので、何か 1 つコミットを `main` に直接 push して」（README の 1 行追記などで良い）。

push されると **Deployments** タブの一覧にビルドが表示される。1 分ほどで、一番上の新しい行が **Ready** になれば完了。Secret を登録したときの行（「Add secret」など）も Ready と表示されるが、これはアプリの公開ではない。失敗したときは、その行の **Build** を押すとログが読めるので、Claude Code に見せる。

### Step 6. 動作確認

1. 右上の **Visit** を押す（`https://<Worker 名>.<アカウント名>.workers.dev` が開く）
2. Hello World ではなくアプリが表示されることを確認する
3. ログイン等が動かない場合は、Neon Auth 側の許可ドメインに上記 URL を登録する（`neon_auth_email.md` 参照）

---

> アプリで動画や画像を扱う場合は、公開前に `cloudflare_r2_media.md` の画面操作（R2 の契約・バケット・CORS・キー・Secret）も行う。

## 3. 確認用 URL（Preview）を使う場合

既定では、`main` 以外のブランチに push すると **Worker Preview** が作られ、Pull Request に URL がコメントされる（Vercel の Preview Deployment と同じ使い方）。

ただし **Preview は本番の Secret を引き継がない**。Preview でもログインや DB 接続を動かすには、Secret を Preview 用にも登録する。

1. Worker の **Settings** → **Runtime variables and secrets** にある **Production / Previews Base** の切り替えで **Previews Base** を選ぶ
2. **Import from production** のような取り込み機能で名前を取り込み、Secret の値は手で再入力する
3. **Deploy**（または Save）

Preview を当面使わない場合は、**Settings → Build → Branch control** の **Enable Preview Builds** のチェックを外せば、`main` 以外の push ではビルドされない。

> Preview 用に別のデータベースを使いたい場合は、Neon のブランチ機能で本番と別のデータベースを用意し、`cloudflare.config.ts` の `isPreview` で接続先を分ける（Claude Code の作業）。

---

## 4. Vercel との違い（移行時の注意）

- Vercel 固有の機能（`@vercel/og`、Vercel Analytics、Vercel KV / Blob / Postgres）は動かない
- `vercel.json` は読まれない。リダイレクトやヘッダー設定は `next.config` に移す
- 環境変数は **Worker の設定として宣言する** 必要がある。画面で追加した **平文の** 変数は宣言がないとデプロイ時に消える（Secret は消えない）。詳細は `cloudflare_env_vars.md`
- ビルド時の変数（`NEXT_PUBLIC_*`）と実行時の変数（Secret 等）は **別の画面** に入れる
- `wrangler.toml` / `wrangler.jsonc` は作らない。`cf` と `cloudflare.config.ts` に統一する
- ネイティブ Node モジュール（`sharp` など）は Workers では読み込めない
- 空の Worker を作ってからリポジトリを接続する手順は、公式ドキュメントの「既存 Worker にリポジトリを接続する」手順と「Secret を画面で登録する」手順を組み合わせたもの。Hello World の Worker がアプリに置き換わることは、実機で確認した（`cloudflare.config.ts` の設定が食い違うと止まる。1 章の 2 を参照）
- Workers Builds のデプロイに使う認証情報（API トークン）は、Cloudflare が既定で自動作成する（公式）。追加の設定なしで `cf` が認証できることを実機で確認した（以前の別アプリで作られたトークンが自動で選ばれた場合）

---

## 5. よくあるつまずき

| 症状 | 原因と対処 |
| ---- | ---------- |
| ビルドが失敗し、ログに `wrangler` や「設定ファイルが見つからない」と出る | Deploy command が既定のまま。`pnpm run deploy:vinext` に変更し、Build command を空にする |
| ビルドが失敗し、Worker 名の不一致と出る | 画面の Worker 名と `cloudflare.config.ts` の `name` が違う。Claude Code に設定ファイル側を直してもらう（画面側の名前は変えない） |
| ビルドが失敗し、`Aborting the upload operation because of conflicts` と出る | 画面側の設定と `cloudflare.config.ts` が食い違っている。Claude Code にログの差分を見せ、設定ファイルを画面側に合わせてもらう（1 章の 2 を参照） |
| 接続画面にリポジトリが出てこない | GitHub 側の許可がない。Step 4 の 2 の手順で追加する |
| 初回デプロイで Secret 未設定エラー | Step 3 を先に行う。名前の綴りが宣言と一致しているか確認する |
| Workers Builds から「設定 PR」が自動で作られた | 既定の `npx wrangler deploy` のまま接続した場合に起きる。PR はマージせずに閉じ、Deploy command を直す |
| デプロイ後に平文の環境変数が消えた | 宣言のない平文変数は消える。Claude Code に `bindings.text()` で宣言してもらうか、Secret として登録し直す |
| Preview URL でログインできない | Preview は本番の Secret を引き継がない。「3. 確認用 URL」の手順で Previews Base に登録する |
| `/_next/static` の JS/CSS が 404 | `cloudflare.config.ts` の `assets.runWorkerFirst` の除外パターンが消えている。Claude Code に init 生成時の設定へ戻してもらう |
| ビルドで Node.js や pnpm のバージョン違いのエラー | `package.json` の `packageManager` を正確なバージョンで固定する。Node.js は **Settings → Build → Build variables and secrets** に `NODE_VERSION`（例: `22`）を追加して指定できる |
| Preview URL が PR にコメントされない | ビルドログで `cf` のバージョンを確認する（1.0.0-beta.18 以降が必要） |

---

## 6. 参考: 端末が使える人向け

端末が使える場合は、以下でも同じことができる。本テンプレートの利用者には不要。

```bash
npx cf auth login                     # ブラウザで Cloudflare にログイン
npx @vinext/cloudflare deploy         # ビルド + デプロイ
npx @vinext/cloudflare deploy --dry-run   # アップロードせずに検証だけ
```
