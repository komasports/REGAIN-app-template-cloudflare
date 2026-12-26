# 環境変数とシークレットの管理（Cloudflare Workers + vinext）— 画面操作で完結させる

> **出典:**
> - Cloudflare 公式ドキュメントの原稿（GitHub `cloudflare/cloudflare-docs` の `production` ブランチ、`src/content/docs/workers/` 以下）
>   - `configuration/secrets.mdx`（Secret の画面登録・削除、変数と Secret の名前の衝突）
>   - `configuration/environment-variables.mdx`（平文変数、`process.env` での参照）
>   - `ci-cd/builds/configuration.mdx`（ビルド時変数と実行時変数の違い）
>   - `previews/configuration.mdx`（Preview は本番設定を引き継がない、Previews Base）
>   - 公開ページ: https://developers.cloudflare.com/workers/configuration/secrets/ 、 https://developers.cloudflare.com/workers/configuration/environment-variables/
> - vinext 公式ドキュメント: https://github.com/cloudflare/vinext/blob/main/docs/deploying/cloudflare.mdx の「Environment variables and secrets」節
>
> **取得日:** 2026年12月24日
>
> **前提:** 本テンプレートでは `.env.local` や `.dev.vars` は使わず、値は Cloudflare の画面でのみ管理する。利用者は端末コマンドを打たない。宣言ファイル（`cloudflare.config.ts`）の編集は Claude Code が行う。

---

## 1. Vercel との考え方の違い（最重要）

Vercel ではダッシュボードに環境変数を入れれば、次のデプロイから全部使えた。Cloudflare Workers では **2 つの場所に分かれる** うえ、**宣言していない平文の変数はデプロイで消える**。

| | Vercel | Cloudflare Workers |
| -- | -- | -- |
| 秘密情報（接続文字列・キー） | Environment Variables | **Settings → Runtime variables and secrets** に **Secret** として登録。デプロイをまたいで残る |
| 秘密でないサーバー用の設定値 | Environment Variables | `cloudflare.config.ts` に `bindings.text("値")` で書く（Claude Code）。画面だけで追加した平文変数は次のデプロイで消える |
| ブラウザに埋め込む値（`NEXT_PUBLIC_*`） | Environment Variables | **Settings → Build → Build variables and secrets**（ビルド時にだけ使われる） |
| 変更の反映 | 再デプロイで反映 | Secret は保存時に新バージョンが作られる。`NEXT_PUBLIC_*` と `bindings.text()` は次のデプロイ（`main` への push）で反映 |

サーバー側のコードは Worker の中で動くため、ビルドしたマシンの環境変数や `.env` の値は **自動では Worker に渡らない**。使う値はすべて `cloudflare.config.ts` に宣言し、秘密情報は Secret として画面で登録する。

---

## 2. どれをどこに入れるか（判断表）

| 値の種類 | 例 | 宣言（Claude Code） | 値の置き場所（利用者） |
| ---- | -- | -------- | ------------ |
| 秘密情報 | `DATABASE_URL`、`NEON_AUTH_COOKIE_SECRET`、API キー | `bindings.secret()` | **Settings → Runtime variables and secrets**（**Secret** にチェック） |
| 秘密でないサーバー用設定値 | `NEON_AUTH_BASE_URL`、`APP_BASE_URL` | `bindings.text("値")` | 設定ファイルに値ごと書くので画面登録は不要 |
| ブラウザに渡してよい値 | `NEXT_PUBLIC_APP_NAME` | 宣言不要 | **Settings → Build → Build variables and secrets** |

### 迷ったときの判断

- 漏れたら困る値（接続文字列、Cookie 用シークレット、API キー、Neon Auth のキー）→ **Secret**
- URL や機能フラグなど、公開されても問題ない値 → `bindings.text()`
- ブラウザの JavaScript から参照したい値 → `NEXT_PUBLIC_*`（秘密情報を入れてはいけない）
- 同じ値をビルド時にも実行時にも使う場合は、両方の場所に入れる（片方に入れても、もう片方には自動では入らない）

---

## 3. `cloudflare.config.ts` での宣言（Claude Code の作業）

```ts
import { bindings, defineConfig, defineWorker } from "cf/config";

export default defineConfig({
  worker: defineWorker({
    // ...name、entrypoint、compatibilityDate などは vinext init が生成したものを維持する
    // name は利用者が画面で作った Worker 名と同じにする
    env: {
      ASSETS: bindings.assets(),

      // 秘密ではない設定値（値はここに書く。公開されてよい値のみ）
      NEON_AUTH_BASE_URL: bindings.text("https://<project>.neonauth.<region>.aws.neon.tech/neondb/auth"),

      // 秘密情報（値はここに書かない。利用者が画面で Secret として登録する）
      DATABASE_URL: bindings.secret(),
      NEON_AUTH_COOKIE_SECRET: bindings.secret(),
    },
  }),
});
```

- `bindings.secret()` で宣言した名前に値が登録されていないと、デプロイは失敗する。**利用者に登録してもらう Secret の名前一覧を、日本語で必ず伝える**（値の取り方も添える。例: 「Neon Console の Connect で表示される接続文字列」）
- 同じ名前を「平文変数」と「Secret」の両方で持つことはできない。平文変数を Secret に変えるときは、**別の名前** で Secret を作ってコードを直し、動作確認後に古い方を消す（同名で平文をデプロイすると Secret が消える）
- Neon Auth の URL やキーの実際の名前・値は、Neon Console の **Auth → Configuration** で確認する。接続文字列は **Connect** から取得する。詳細は `neon_auth_email.md`

---

## 4. Secret の登録・変更・削除（利用者の画面操作）

### 登録する

1. Cloudflare ダッシュボード → **Workers & Pages** → 対象の Worker
2. **Settings** → **Runtime variables and secrets** → **+ Add variable**
3. **Key** に Claude Code から伝えられた名前を入力し、**Value の右の「Secret」に必ずチェックを入れて** から、**Value** に値を貼り付ける
4. 複数ある場合は **+ Add** で続けて追加する
5. **Add variable and deploy** を押す。値は以後、画面でも見られなくなり「Value encrypted」と出る（それが正常）

### 値を変える

同じ画面で対象の Secret の **Edit** から新しい値を入力し、**Deploy** を押す。

### 削除する

同じ画面で **Edit** → 対象の横の **X**（またはゴミ箱アイコン）→ **Deploy**。
削除する前に、`cloudflare.config.ts` の `bindings.secret()` からも外してもらう（宣言だけ残っていると次のデプロイが失敗する）。

### 初回デプロイとの順番

**Secret は Worker が存在しないと登録できず、Secret が無いとデプロイが失敗する。** そのため、先に空の Worker を作り → Secret を登録し → その後に GitHub を接続する順で進める。手順は `cloudflare_deploy.md` の「2. 画面操作手順」を参照。

---

> 動画や画像を扱うアプリでは、R2 用の `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` も同じ画面で Secret として登録する（`cloudflare_r2_media.md`）。

## 5. `NEXT_PUBLIC_*` の登録（利用者の画面操作）

1. 対象の Worker → **Settings** → **Build** → **Build variables and secrets**
2. 名前（例: `NEXT_PUBLIC_APP_NAME`）と値を入力して **Save**
3. 次のビルドから反映される。すぐ反映したい場合は Claude Code に `main` へ push してもらう

`NEXT_PUBLIC_*` はビルド時にブラウザ向けの JavaScript に埋め込まれる。**秘密情報は絶対に入れない。**

---

## 6. コードからの読み方（Claude Code の作業）

```ts
// Server Component / Route Handler / Server Action で使える
import { env } from "cloudflare:workers";

const databaseUrl = env.DATABASE_URL;
```

`vinext init` が生成する設定（Node.js 互換 + 互換日付 2025-04-01 以降）では `process.env.DATABASE_URL` でも同じ値が読める。Neon の SDK など `process.env` 前提のコードを書き換える必要はない。

### 注意：ビルド時にレンダリングされるページ

ビルド時に静的生成されるページ（`prerender` オプション、Static Assets キャッシュ、`output: "export"`）はビルドマシン上で描画される。そこで `env` を読むとエラーになり、`process.env` はビルドマシンの値になる。ユーザーごとのデータや秘密情報を扱うページは静的生成しない。

---

## 7. 本番と確認用（Preview）で値を分ける

- **Preview は本番の Secret や変数を引き継がない。** Preview でも DB 接続やログインを動かすには、**Settings → Runtime variables and secrets** の **Previews Base** 側にも Secret を登録する（本番から名前を取り込み、値は再入力）。登録後に作られる Preview から反映される
- Preview を使わないなら、**Settings → Build → Branch control** の **Enable Preview Builds** を外す
- Preview 用に別のデータベースを使いたい場合は、Neon のブランチ機能で本番と別のデータベースを用意し、`cloudflare.config.ts` の関数が受け取る `isPreview` で接続先を分ける（Claude Code の作業）。Neon のブランチについては `neon_tables.md` を参照

---

## 8. やってはいけないこと

- 接続文字列や API キーを `cloudflare.config.ts`、ソースコード、`NEXT_PUBLIC_*`、Build variables に書く
- `.env.local` や `.dev.vars` をリポジトリに追加する（本テンプレートではそもそも使わない）
- 画面で平文変数を追加しただけで `cloudflare.config.ts` に宣言しない（次のデプロイで消える）
- Secret と同じ名前の平文変数をデプロイする（Secret が消える）
- `wrangler.toml` を作って Wrangler と `cf` を混在させる

---

## 9. 参考: 端末が使える人向け

本テンプレートの利用者には不要。端末がある場合は以下でも登録できる。値をコマンド引数に直接書くと履歴に残るので、渡し方は `--help` で確認する。

```bash
npx cf workers secrets update DATABASE_URL --worker <Worker 名> --type secret_text
# Worker がまだ無い状態で、ビルド済み成果物と Secret をまとめて初回デプロイする場合
npx cf deploy --prebuilt --mode production --secrets-file <JSON または .env 形式のファイル>
```
