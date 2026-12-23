# 環境変数とシークレットの管理（Cloudflare Workers + vinext）

> **出典:**
> - https://github.com/cloudflare/vinext/blob/main/docs/deploying/cloudflare.mdx の「Environment variables and secrets」節（vinext.dev/docs/deploying/cloudflare の原稿）
> - https://github.com/cloudflare/vinext/blob/main/README.md の「Environment variable loading」節
> - https://developers.cloudflare.com/workers/configuration/environment-variables/
> - https://developers.cloudflare.com/workers/configuration/secrets/
> - https://developers.cloudflare.com/cf/environment-variables/
>
> **取得日:** 2026年12月23日（GitHub 上の vinext ドキュメントを取得。developers.cloudflare.com は取得日時点でセッションから到達できなかったため、リンクのみ記載）
>
> **前提:** 本テンプレートでは `.env.local` や `.dev.vars` は使わず、値は Cloudflare 上でのみ管理する。

---

## 1. Vercel との考え方の違い（最重要）

Vercel ではダッシュボードに環境変数を入れれば次のデプロイから使えた。Cloudflare Workers では **「Worker の設定として宣言されているもの」だけがサーバー側コードから見える**。

- サーバーコードは Worker 内で動くため、ビルドを実行したマシンの環境変数や `.env` の値は **自動では Worker に渡らない**
- 各デプロイで、`cloudflare.config.ts` に宣言のない **平文の変数は削除される**（ダッシュボードだけで追加した平文変数は消える）
- **Secret はデプロイをまたいで保持される**

つまり、使う変数はすべて `cloudflare.config.ts` に宣言し、秘密情報は Secret として登録する。

---

## 2. 種類ごとの扱い

| 種類 | 例 | 宣言方法 | 値の置き場所 |
| ---- | -- | -------- | ------------ |
| ブラウザに渡してよい公開値 | `NEXT_PUBLIC_APP_NAME` | 宣言不要 | ビルド時に `NEXT_PUBLIC_*` としてバンドルに埋め込まれる（Next.js と同じ）。Workers Builds のビルド環境変数に設定する |
| サーバー専用の設定値（秘密ではない） | `APP_BASE_URL`、`NEON_AUTH_BASE_URL` | `bindings.text("値")` | `cloudflare.config.ts` に直接書く（公開してよい値のみ） |
| サーバー専用の秘密情報 | `DATABASE_URL`、`NEON_AUTH_COOKIE_SECRET`、各種 API キー | `bindings.secret()` | Cloudflare ダッシュボードまたは `cf` で Worker の Secret として登録。**コードや設定ファイルには書かない** |

### 迷ったときの判断

- 漏れたら困る値（接続文字列、Cookie 用シークレット、API キー、Neon Auth のキー）→ **Secret**
- URL や機能フラグなど、漏れても問題ない値 → `bindings.text()`
- ブラウザの JavaScript から参照したい値 → `NEXT_PUBLIC_*`（秘密情報を入れてはいけない）

---

## 3. `cloudflare.config.ts` での宣言

```ts
import { bindings, defineConfig, defineWorker } from "cf/config";

export default defineConfig({
  accountId: "<Cloudflare のアカウント ID>",
  worker: defineWorker({
    // ...name、entrypoint、compatibilityDate などは vinext init が生成したものを維持する
    env: {
      ASSETS: bindings.assets(),

      // 秘密ではない設定値（値は設定ファイルに書く）
      NEON_AUTH_BASE_URL: bindings.text("https://<project>.neonauth.<region>.aws.neon.tech/neondb/auth"),

      // 秘密情報（値はここに書かない。ダッシュボードか cf で登録する）
      DATABASE_URL: bindings.secret(),
      NEON_AUTH_COOKIE_SECRET: bindings.secret(),
    },
  }),
});
```

> Neon Auth の URL やキーの実際の名前・値は、Neon Console の **Auth → Configuration** で確認する。接続文字列は **Connect** から取得する。詳細は `neon_auth_email.md` を参照。

---

## 4. Secret の登録方法（本番）

### ダッシュボードから

1. Cloudflare ダッシュボード → **Workers & Pages** → 対象の Worker
2. **Settings** → **Variables and Secrets**
3. **Add** → Type を **Secret** にして、名前と値を入力 → **Deploy**（または Save）

### `cf` CLI から

```bash
npx cf workers secrets update DATABASE_URL --worker <Worker 名> --type secret_text
```

値の渡し方は `npx cf workers secrets update --help` で確認する。コマンド履歴に残るため、値を引数に直接書かないこと。

### 初回デプロイ時のまとめて登録

`bindings.secret()` に値がないとデプロイが失敗するが、Worker が存在しないと Secret は登録できない。初回だけは値ファイルを渡してデプロイする。

```bash
pnpm run build:vinext
npx cf deploy --prebuilt --mode production --secrets-file ./secrets.json
```

`secrets.json` の形式：

```json
{
  "DATABASE_URL": "postgresql://...",
  "NEON_AUTH_COOKIE_SECRET": "..."
}
```

**この値ファイルはデプロイ後すぐに削除し、絶対にコミットしないこと。**（`.gitignore` には入っていないので注意）

---

## 5. コードからの読み方

```ts
// Server Component / Route Handler / Server Action で使える
import { env } from "cloudflare:workers";

const databaseUrl = env.DATABASE_URL;
```

`vinext init` が生成する設定（Node.js 互換 + 互換日付 2025-04-01 以降）では、`process.env.DATABASE_URL` でも同じ値が読める。Neon の SDK など `process.env` 前提のコードを書き換える必要はない。

### 注意：ビルド時にレンダリングされるページ

ビルド時に静的生成されるページ（`prerender` オプション、Static Assets キャッシュ、`output: "export"`）はビルドマシン上で描画される。そこで `env` を読むとエラーになり、`process.env` はビルドマシンの値になる。ユーザーごとのデータや秘密情報を扱うページは静的生成しない。

---

## 6. 変更の反映タイミング

| 操作 | 反映 |
| ---- | ---- |
| Secret をダッシュボードで追加・変更 | 保存時に新しいバージョンが作られ、すぐに反映される（ダッシュボードの案内に従う） |
| `bindings.text()` の値を変更 | 次のデプロイ（`main` への push）で反映 |
| `NEXT_PUBLIC_*` を変更 | バンドルに埋め込まれるため、**再ビルド**（次のデプロイ）が必要 |
| Workers Builds のビルド環境変数を変更 | 次のビルドから反映 |

---

## 7. 本番と確認用（Preview）で値を分ける

- Worker Preview（`main` 以外のブランチ）は、`cloudflare.config.ts` の関数が受け取る `isPreview: true` で判別できる。Preview 用に別の Neon ブランチの接続先を使いたい場合は、ここで分岐させる
- Neon 側は **ブランチ機能** で本番とは別のデータベースを用意できる（スキーマ・ユーザー・認証設定ごと分かれる）。詳細は `neon_tables.md` を参照

---

## 8. やってはいけないこと

- 接続文字列や API キーを `cloudflare.config.ts`、ソースコード、`NEXT_PUBLIC_*` に書く
- `.env.local` や `.dev.vars` をリポジトリに追加する（本テンプレートではそもそも使わない）
- `--secrets-file` に渡した値ファイルをコミットする、または削除し忘れる
- ダッシュボードで平文変数を追加しただけで宣言を忘れる（次のデプロイで消える）
- `wrangler.toml` を作って Wrangler と `cf` を混在させる
