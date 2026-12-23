# Cloudflare Workers へのデプロイ（Next.js + vinext）

> **出典:**
> - https://github.com/cloudflare/vinext/blob/main/README.md
> - https://github.com/cloudflare/vinext/blob/main/docs/deploying/cloudflare.mdx （vinext.dev/docs/deploying/cloudflare の原稿）
> - https://github.com/cloudflare/vinext/blob/main/.agents/skills/migrate-to-vinext/SKILL.md
> - https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/
> - https://developers.cloudflare.com/workers/ci-cd/builds/
> - https://developers.cloudflare.com/cf/get-started/
>
> **取得日:** 2026年12月23日（GitHub 上の vinext ドキュメントを取得。developers.cloudflare.com は取得日時点でセッションから到達できなかったため、リンクのみ記載）
>
> **ステータス:** vinext は 1.0 で安定版。Cloudflare 公式の Next.js ガイドは、新規プロジェクトでは OpenNext ではなく vinext を推奨している。Cloudflare CLI `cf` は 1.0 で一般提供（GA）。いずれも変化が速い領域のため、実装前に上記出典を再確認すること。

Next.js アプリを Cloudflare Workers 上で動かし、GitHub への push で自動デプロイされるようにする。

---

## 0. 全体像

```
GitHub リポジトリ
    ↓ push
Workers Builds（Cloudflare 側のビルド & デプロイ）
    ↓ pnpm run deploy:vinext（ビルド → Build Output を cf でアップロード）
Cloudflare Worker（アプリ本体 + 静的ファイル）
    ↓ HTTPS
Neon（Postgres / Neon Auth）
```

| 用語 | 意味 |
| ---- | ---- |
| Workers | Cloudflare のサーバーレス実行環境。Next.js のサーバー側コードはここで動く。 |
| vinext | Next.js の API を Vite 上で再実装した Cloudflare 公式の実行基盤。App Router / Pages Router / Server Components / Server Actions / middleware / ISR に対応。 |
| `cf` | Cloudflare CLI。Wrangler の後継にあたる推奨 CLI。`cloudflare.config.ts` を読む。 |
| `cloudflare.config.ts` | Worker 名・互換日付・バインディング（環境変数・シークレット・ストレージ等）を TypeScript で書く設定ファイル。`wrangler.toml` の代わり。 |
| Workers Builds | GitHub リポジトリと接続し、push ごとにビルドとデプロイを行う Cloudflare の機能。Vercel の Git 連携に相当。 |
| Worker Preview | 本番以外のブランチ向けの確認用 URL。Vercel の Preview Deployment に相当。 |

### Vercel との違い（移行時の注意）

- Vercel 固有の機能（`@vercel/og`、Vercel Analytics、Vercel KV / Blob / Postgres）は動かない。
- 環境変数は **Worker の設定として宣言する** 必要がある。ダッシュボードに入れるだけでは、デプロイ時に平文変数が消える（詳細は `cloudflare_env_vars.md`）。
- `wrangler.toml` / `wrangler.jsonc` は作らない。`cf` と `cloudflare.config.ts` に統一する。1 プロジェクトに CLI は 1 つ。
- ネイティブ Node モジュール（`sharp` など）は Workers では読み込めない。

---

## 1. プロジェクトのセットアップ

### 新規プロジェクトの場合

```bash
pnpm create vinext-app@latest my-app
```

TypeScript + App Router + Tailwind CSS の構成で生成され、既定で Cloudflare Workers 向けに設定済みになる（`vite.config.ts` と `cloudflare.config.ts` が作られる）。

### 既存の Next.js プロジェクトを移行する場合

```bash
npx vinext init --platform=cloudflare \
  --cdn-cache=none --data-cache=none --image-optimization=none --no-prerender
```

`vinext init` が行うこと：

1. `vinext check` で互換性の問題を確認する
2. vinext と Vite、`@cloudflare/vite-plugin`、`cf` をインストールする
3. CommonJS の設定ファイル（`postcss.config.js` 等）を `.cjs` に改名する
4. `package.json` に `"type": "module"` を追加する
5. `dev:vinext` / `build:vinext` / `deploy:vinext` 等のスクリプトを追加する
6. `vite.config.ts` と `cloudflare.config.ts` を生成する

移行は非破壊的で、`next.config` や `tsconfig.json`、ソースコードは変更しない。既存の `next dev` もそのまま動く。

> **AI エージェントや CI から実行する場合の注意:** 対話プロンプトが出せないため、`--cdn-cache` / `--data-cache` / `--image-optimization` の 3 つを必ず指定する。指定がないとエラーで止まる。キャッシュや画像最適化をどうするかは、勝手に決めず利用者に確認すること。シンプルな業務アプリであれば上記のように `none` から始めるのが無難。

### 生成後に確認すること

- `tsconfig.json` の `include` に `.cloudflare/types` を追加する（バインディングの型が自動生成される場所）
- `cloudflare.config.ts` の `defineConfig` 直下（`worker` の外）に `accountId` を設定する。アカウント ID はダッシュボードの URL `dash.cloudflare.com/<account-id>` で確認できる。CI では環境変数 `CLOUDFLARE_ACCOUNT_ID` でも可
- `.gitignore` に `dist/`、`.cloudflare/`、`.vinext/`、`.dev.vars*` が入っていることを確認する（ビルド成果物と生成された型はコミットしない）

---

## 2. 認証（手元の PC からデプロイする場合）

```bash
npx cf auth login
```

ブラウザが開き、Cloudflare アカウントで承認する。`cf` は Wrangler のログイン情報を引き継がないので、別途ログインが必要。

CI や自動実行ではブラウザが使えないため、環境変数 `CLOUDFLARE_API_TOKEN` を使う。トークンは https://dash.cloudflare.com/profile/api-tokens で **「Edit Cloudflare Workers」テンプレート** から作ると、デプロイに必要な権限が揃う。

---

## 3. デプロイ

### 手元の PC から

```bash
npx @vinext/cloudflare deploy
```

セットアップの検証 → ビルド → Build Output を `cf` でアップロード、までを 1 コマンドで行う。Worker 名などは `cloudflare.config.ts` から読まれる。

### GitHub と連携して自動デプロイする（Workers Builds）

本テンプレートで想定する運用。Vercel の「Import Git Repository」に相当する。

1. Cloudflare ダッシュボード → **Workers & Pages** → **Create** → **Import a repository** で GitHub を接続し、リポジトリを選ぶ
2. **ビルド設定** を次のように変更する（Worker 作成後は **Settings → Build** から変更できる）

| 項目 | 設定値 |
| ---- | ------ |
| Build command | **空欄**（既定値が入っていたら消す） |
| Deploy command | `pnpm run deploy:vinext`（`create-vinext-app` で作った場合は `pnpm run deploy`） |
| Preview command（本番以外のブランチ） | `pnpm exec vinext-cloudflare previews deploy` |

npm / yarn を使う場合は同等のコマンドに読み替える。

理由：Workers Builds の既定のコマンド（`npx wrangler deploy` / `npx wrangler preview`）は Wrangler の設定ファイルを読むため、`cloudflare.config.ts` のプロジェクトはデプロイできない。また、Deploy command も Preview command も内部でビルドを行うため、Build command は空にしておく。

3. **Worker 名を揃える**：ダッシュボードで接続した Worker の名前と、`cloudflare.config.ts` の `name` を同じにする。Deploy command は設定ファイルに書かれた名前の Worker にデプロイするため、違っていると別の Worker に出てしまう。
4. **本番ブランチ**（通常 `main`）への push で本番デプロイ、それ以外のブランチへの push で Worker Preview が作られ、Pull Request に Preview URL がコメントされる。

> **初回デプロイの注意:** `bindings.secret()` で宣言したシークレットに値が入っていないとデプロイは失敗する。一方で Worker が存在しないとシークレットは登録できない。初回だけは手元で次のように値ファイルを渡してデプロイする（`cloudflare_env_vars.md` 参照）。
>
> ```bash
> pnpm run build:vinext
> npx cf deploy --prebuilt --mode production --secrets-file <JSON または .env 形式のファイル>
> ```
>
> 値ファイルは作業後に必ず削除し、コミットしないこと。

---

## 4. Worker 上での環境変数・バインディングの読み方

サーバー側コード（Server Component / Route Handler / Server Action）では `cloudflare:workers` の `env` から読む。

```ts
import { env } from "cloudflare:workers";

export async function GET() {
  // cloudflare.config.ts で宣言した値だけが見える
  const url = env.NEON_AUTH_BASE_URL;
  // ...
}
```

`vinext init` が生成する設定（Node.js 互換 + 互換日付 2025-04-01 以降）では、文字列の環境変数は `process.env.NEON_AUTH_BASE_URL` でも読める。Neon の SDK など `process.env` を前提にしたコードはそのまま動く。

> 本テンプレートではデータベースと認証は Neon を使うため、D1 / KV / R2 などの Cloudflare ストレージのバインディングは要件で求められない限り追加しない。

---

## 5. ローカル開発（参考）

本テンプレートではローカルでの動作確認は行わない方針だが、スクリプトの意味は把握しておく。

```bash
pnpm run dev:vinext     # vinext の開発サーバー（Workers 実行環境 workerd 上で動く）
pnpm run build:vinext   # 本番ビルド（dist/ に出力）
pnpm run deploy:vinext  # ビルド + デプロイ
```

---

## 6. よくあるつまずき

| 症状 | 原因と対処 |
| ---- | ---------- |
| Workers Builds でデプロイが失敗する（wrangler の設定が見つからない） | 既定の Deploy command のまま。`pnpm run deploy:vinext` に変更し、Build command を空にする |
| デプロイ後に環境変数が消えた | ダッシュボードで追加した平文変数は宣言がないと消える。`cloudflare.config.ts` で `bindings.text()` として宣言するか、Secret として登録する |
| 初回デプロイでシークレット未設定エラー | 上記「初回デプロイの注意」の手順で `--secrets-file` を使う |
| `sharp` 等のビルドエラー | Workers ではネイティブモジュールが使えない。Workers で実行されないコードパスなら `vite.config.ts` の `resolve.alias` で差し替える |
| `/_next/static` の JS/CSS が 404 | `cloudflare.config.ts` の `assets.runWorkerFirst` から `"!/_next/static/*"` の除外を消してしまった。init が生成した設定に戻す |
| Preview URL が PR にコメントされない | `cf` が 1.0.0-beta.18 以降か確認する |
