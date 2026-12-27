# 動画・画像を扱うアプリの保存先（Cloudflare R2 + Neon）— 画面操作で完結させる

> **出典:**
> - Cloudflare 公式ドキュメントの原稿（GitHub `cloudflare/cloudflare-docs` の `production` ブランチ、`src/content/docs/` 以下）
>   - `r2/get-started/index.mdx`（R2 の契約手順）、`r2/pricing.mdx`（料金・無料枠）、`r2/platform/limits.mdx`（上限）
>   - `r2/buckets/create-buckets.mdx`（バケット名の規則、既定で非公開）、`r2/buckets/public-buckets.mdx`
>   - `r2/buckets/cors.mdx`（CORS を画面で設定、署名付き URL との併用、Origin のワイルドカード規則）
>   - `r2/api/tokens.mdx`（R2 用 API トークンの作成、Object Read & Write の範囲指定、エンドポイント）
>   - `r2/api/s3/presigned-urls.mdx`（署名付き URL: 期限 1 秒〜7 日、GET/HEAD/PUT/DELETE、POST 非対応、独自ドメイン不可）
>   - `r2/examples/aws/aws4fetch.mdx`（Workers 向けの軽量ライブラリでの署名付き URL 生成、Content-Type の固定）
>   - `workers/platform/limits.mdx`（Worker が受け取れるリクエスト本文の上限）
>   - `workers/previews/index.mdx`（Preview URL の形式）
>   - `stream/pricing.mdx`（Cloudflare Stream の料金）
>   - 公開ページ: https://developers.cloudflare.com/r2/ ほか
>
> - `r2/api/s3/api.mdx`（S3 互換 API の対応表。GetObject の Range 対応）
> - Neon 公式ドキュメント（保存先の比較用）: https://neon.com/docs/storage/overview 、 https://neon.com/docs/introduction/plans 、 https://neon.com/docs/storage/authentication
>
> **取得日:** 2026年12月24日（保存先の比較・料金・CORS・Range は 2026年12月26日に再確認）
>
> **位置づけ:** この資料は **要件定義書に「動画や画像を扱う」と書かれたアプリだけ** が使う。扱わないアプリでは R2 の契約も設定も不要。データベース（誰の・いつ・何のファイルか）は引き続き **Neon** に置く。
>
> **前提:** 利用者は端末コマンドを打たない。R2 の契約・バケット作成・CORS・キー発行・Secret 登録は Cloudflare の画面で行い、コードと設定ファイルは Claude Code が用意する。
>
> **注意:** 動画の形式やスマホ再生の注意（「6. 種類とサイズの制限」「7. スマホで撮った動画・写真の注意」）は Cloudflare の資料ではなく一般的なブラウザ仕様の知識に基づく。資料で確かめられなかった点は「未確認」と明記した。

---

## 0. 全体像と方針

```
ブラウザ ──(1) 「この種類・サイズのファイルを上げたい」──▶ Worker（Next.js の Route Handler）
   │                                                      │ ログイン確認 → 保存先キーを決め、
   │◀─(2) 期限付きのアップロード用 URL（署名付き URL）────┘ Neon に「アップロード予定」の行を作る
   │
   ├─(3) ファイル本体を R2 に直接送る（Worker を経由しない）
   │
   └─(4) 「送り終わった」と Worker に知らせる ──▶ Worker が R2 の実物を確認し、Neon の行を「完了」にする

見るとき: ブラウザ ─▶ Worker（ログインと権限を確認）─▶ 期限付きの閲覧用 URL を返す ─▶ ブラウザが R2 から直接取得
消すとき: ブラウザ ─▶ Worker（権限確認）─▶ R2 のファイルを削除 → Neon の行を削除
```

### 決めごと

| 項目 | 方針 | 理由 |
| ---- | ---- | ---- |
| ファイル本体 | **R2**（非公開バケット 1 つ） | 転送量（egress）が無料。公式の無料枠が月 10 GB。Workers から標準の S3 互換 API で扱える |
| ファイルの情報（誰の・いつ・種類・サイズ・保存先のキー） | **Neon** のテーブル（RLS 付き） | 既存テンプレートの役割（Neon が唯一のデータベース）を変えない |
| アップロード | ブラウザから **R2 へ直接**（署名付き PUT URL） | Worker を経由すると、無料プランでは 1 リクエスト 100 MB までしか受け取れない。動画はすぐ超える |
| 閲覧 | **署名付き GET URL**（短い期限） | バケットを公開しない。ログインと権限を確認してから URL を出す |
| 画像と動画 | **同じ方法** にそろえる | 仕組みを 1 つにして複雑にしない |
| R2 の接続 | S3 互換 API + R2 用 API トークン（Secret） | `cloudflare.config.ts` に R2 バインディングを書かずに済む。署名付き URL の発行にはこの方式が必要 |
| 変換（画像の縮小、動画の画質変換） | 標準では **しない** | 必要になったときだけ Cloudflare Images / Stream を検討（「9. 発展」） |

### なぜ Neon Object Storage ではなく R2 か（2026年12月26日時点の比較）

Neon にも「Neon Object Storage」というファイル置き場がある。設定は R2 より少ないが、動画を扱うと無料枠の転送量をすぐ使い切り、**アプリ全体が止まる** おそれがあるため、標準は R2 とする。

| | Cloudflare R2（標準） | Neon Object Storage |
| ---- | ---- | ---- |
| 無料の保存量 | 月 10 GB（アカウント全体） | 5 GB（1 プロジェクトごと） |
| 見る・ダウンロードするときの転送量 | **無料** | 無料プランは **月 5 GB まで**（データベースの通信と合算）。有料プランは月 500 GB まで込み、超過 $0.09 / GB |
| 転送量の無料枠を超えたとき | 起きない | データベースも含めて **そのプロジェクトが翌月まで止まる**（有料プランにすれば復帰） |
| 例: 50 MB の動画 | 何回再生しても転送料なし | 無料プランでは約 100 回の再生で上限 |
| 保存料金（無料枠の超過分） | $0.0185 / GB・月（「8. 料金の注意」参照） | $0.023 / GB・月（有料プラン） |
| アクセスキーの範囲 | バケット 1 つに絞れる | 絞れない（そのブランチの全ファイルを読み書きできる） |
| 置き場所 | Cloudflare | Neon プロジェクトと同じ地域のみ。東京はなく、日本から近いのはシンガポール |
| 利用者の画面操作 | 契約・バケット・CORS・キー発行が必要 | 少ない（別サービスの契約が不要） |

> 次のすべてに当てはまるアプリなら Neon Object Storage も候補になる: **画像だけ**・枚数と閲覧が少ない・R2 の契約（支払い方法の登録）を避けたい。使う場合は要件定義書に明記する。

> **公開バケットは使わない。** URL を知っている人なら誰でも見られる状態になるため、ユーザーの投稿物には向かない。

---

## 1. 利用者が画面で行うこと

> 画面の文言は英語表記のまま記載。ボタン名が多少違う場合は近いものを選ぶ。

### Step 1. R2 を契約する

1. ダッシュボード左メニュー **Storage & databases** → **R2** → **Overview**
2. 案内に従って **R2 の契約（checkout）を完了** する

- 無料枠（月あたり）: 保存 10 GB、書き込み系の操作 100 万回、読み取り系の操作 1,000 万回、転送量は無料
- 超過分（2027 年 1 月 1 日以降に新規契約した場合）: 保存 $0.0185 / GB・月、書き込み系 $4.50 / 100 万回、読み取り系 $0.36 / 100 万回
- **支払い方法（クレジットカード等）の登録を求められる前提で用意しておく。** 無料枠の範囲でも登録が必要だという利用者の声が Cloudflare の公式コミュニティに複数ある。公式ドキュメントには「契約手続き（checkout）を完了する」とだけあり、必須とは明記されていない

### Step 2. バケットを作る

1. **R2** → **Create bucket**
2. **Bucket name** に Claude Code から伝えられた名前を入力（例: `<アプリ名>-media`。使えるのは小文字・数字・ハイフン、3〜63 文字）
3. Location は既定のままで良い（Jurisdiction は **指定しない**。指定すると接続先 URL が変わる）
4. **Create bucket**

バケットは **既定で非公開**。**Public access は有効にしない**。

### Step 3. CORS（ブラウザから直接送るための許可）を設定する

1. 作ったバケットを開き **Settings** → **CORS Policy** → **Add CORS policy**
2. **JSON** タブに、Claude Code から渡された内容を貼り付けて **Save**

貼り付ける内容の例（`<Worker 名>` と `<アカウント名>` は Claude Code が実際の値に置き換えて渡す。`<アカウント名>` は Cloudflare の workers.dev 用の名前で、利用者に Worker の URL をそのまま教えてもらえば分かる）:

```json
[
  {
    "AllowedOrigins": [
      "https://<Worker 名>.<アカウント名>.workers.dev"
    ],
    "AllowedMethods": ["GET", "PUT", "HEAD"],
    "AllowedHeaders": ["Content-Type"],
    "ExposeHeaders": ["ETag", "Content-Length"],
    "MaxAgeSeconds": 3600
  }
]
```

- 独自ドメインを使う場合は `AllowedOrigins` にそのドメイン（`https://example.com` の形。末尾に `/` を付けない）を追加する
- Preview（本番以外のブランチの確認 URL）からも試したい場合は「5. Preview でも使う」を参照
- 反映にまれに 30 秒ほどかかる

### Step 4. R2 用の API トークン（アクセスキー）を作る

> 鍵が表示される画面を開くので、オンライン会議で画面を共有している場合は、先に共有を止める。

1. **R2** → **Overview** の **Account Details** にある **API Tokens** の **Manage**
2. **Create Account API token** を選ぶ（アカウントに紐づき、担当者が変わっても無効にならない）
3. **Permissions** は **Object Read & Write** を選び、**対象を Step 2 のバケットだけに絞る**。最初は **Apply to all buckets** が選ばれているので、**Specify bucket(s)** に変えてからバケットを選ぶ
4. 作成すると **Access Key ID** と **Secret Access Key** が表示される。**Secret Access Key はこの画面を閉じると二度と見られない** ので、すぐに Step 5 で登録する

### Step 5. Worker に Secret として登録する

Worker の **Settings** → **Runtime variables and secrets** → **+ Add variable** で、**Secret にチェックを入れて** 以下を登録し、**Add variable and deploy** を押す（手順の詳細は `cloudflare_env_vars.md`）。

| 名前（Claude Code が宣言した名前に合わせる） | 値 |
| ---- | ---- |
| `R2_ACCESS_KEY_ID` | Step 4 の Access Key ID |
| `R2_SECRET_ACCESS_KEY` | Step 4 の Secret Access Key |

> バケット名とアカウント ID は秘密情報ではないため、Claude Code が `cloudflare.config.ts` に `bindings.text()` で書く。アカウント ID は **R2 → Overview** の画面にある **Account Details** に表示される（Worker の画面ではない）ので、Claude Code に伝える。

### Step 6. Neon にテーブルを作る

Claude Code が用意する SQL を、Neon Console の **SQL Editor** に貼り付けて実行する（手順は `neon_tables.md`、RLS は `neon_rls.md`）。

---

## 2. Claude Code が行うこと

1. **`cloudflare.config.ts`** に宣言を追加する

```ts
env: {
  // ...既存
  R2_ACCOUNT_ID: bindings.text("<Cloudflare のアカウント ID>"),   // 秘密ではない
  R2_BUCKET_NAME: bindings.text("<バケット名>"),                   // 秘密ではない
  R2_ACCESS_KEY_ID: bindings.secret(),                              // 利用者が画面で登録
  R2_SECRET_ACCESS_KEY: bindings.secret(),                          // 利用者が画面で登録
},
```

2. **署名付き URL の発行** には `aws4fetch` を使う（Node.js 依存がなく Workers で動く。Cloudflare 公式の例あり）。接続先は `https://<アカウント ID>.r2.cloudflarestorage.com`、`service: "s3"`、`region: "auto"`

```ts
import { AwsClient } from "aws4fetch";
import { env } from "cloudflare:workers";

const r2 = new AwsClient({
  service: "s3",
  region: "auto",
  accessKeyId: env.R2_ACCESS_KEY_ID,
  secretAccessKey: env.R2_SECRET_ACCESS_KEY,
});
const R2_URL = `https://${env.R2_ACCOUNT_ID}.r2.cloudflarestorage.com`;
const encodeKey = (key: string) => key.split("/").map(encodeURIComponent).join("/");

// アップロード用（PUT）。Content-Type を署名に含めて、別の種類のファイルを送れないようにする
export async function createUploadUrl(key: string, contentType: string, expiresSec = 600) {
  const req = new Request(`${R2_URL}/${env.R2_BUCKET_NAME}/${encodeKey(key)}?X-Amz-Expires=${expiresSec}`, {
    method: "PUT",
    headers: { "Content-Type": contentType },
  });
  return (await r2.sign(req, { aws: { signQuery: true, allHeaders: true } })).url.toString();
}

// 閲覧用（GET）
export async function createViewUrl(key: string, expiresSec = 900) {
  const req = new Request(`${R2_URL}/${env.R2_BUCKET_NAME}/${encodeKey(key)}?X-Amz-Expires=${expiresSec}`);
  return (await r2.sign(req, { aws: { signQuery: true } })).url.toString();
}

// サーバー側から実物を確認（HEAD）・削除（DELETE）するときは、署名付きの fetch をそのまま使う
export const headObject = (key: string) =>
  r2.fetch(`${R2_URL}/${env.R2_BUCKET_NAME}/${encodeKey(key)}`, { method: "HEAD" });
export const deleteObject = (key: string) =>
  r2.fetch(`${R2_URL}/${env.R2_BUCKET_NAME}/${encodeKey(key)}`, { method: "DELETE" });
```

3. **Neon のテーブル**（例）。既存テンプレートどおり `user_id` を持たせ、RLS で「自分の行だけ」にする

```sql
CREATE TABLE media (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       text NOT NULL,                 -- Neon Auth のユーザー ID
  kind          text NOT NULL CHECK (kind IN ('image', 'video')),
  r2_key        text NOT NULL UNIQUE,          -- 例: users/<user_id>/<uuid>.mp4
  content_type  text NOT NULL,
  size_bytes    bigint,                        -- 完了時に実測値で更新
  status        text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'ready')),
  created_at    timestamptz NOT NULL DEFAULT now()
);
ALTER TABLE media ENABLE ROW LEVEL SECURITY;
-- 「自分の行だけ読み書きできる」ポリシーは neon_rls.md の書き方に合わせて作る
```

4. **API（Route Handler）** を 3 つ用意する。いずれも **最初に Neon Auth でログインを確認** し、行の `user_id` が本人かを確かめる

| API | 処理 |
| ---- | ---- |
| アップロード開始 | 種類（`content_type`）と申告サイズを検査 → 保存先キー `users/<user_id>/<uuid>.<拡張子>` を決める → Neon に `status = 'pending'` の行を作る → 署名付き PUT URL（期限 10 分程度）を返す |
| アップロード完了 | R2 に HEAD して実際の `Content-Length` と `Content-Type` を確認 → 上限超過や種類違いなら R2 から削除して行も消す → 問題なければ `size_bytes` を記録し `status = 'ready'` に更新 |
| 閲覧 URL 取得 | 行の持ち主（または閲覧権限のある人）か確認 → 署名付き GET URL（期限 15 分程度）を返す。`<img src>` / `<video src>` にそのまま入れる |
| 削除 | 行の持ち主か確認 → R2 を DELETE → 成功したら Neon の行を削除（R2 側が失敗したら行は残し、エラーを表示） |

5. **ブラウザ側**: `<input type="file" accept="image/*,video/*">` で選び、PUT で署名付き URL に送る。送るときの `Content-Type` は **URL を発行したときと同じ値** にする（違うと 403）。送信後に「完了」API を呼ぶ。進捗表示が必要なら `XMLHttpRequest` の `upload.onprogress` を使う
6. **期限切れへの備え**: 署名付き URL の期限が切れると 403 になり、ブラウザからはエラー内容が読めない（R2 は期限切れ応答に CORS ヘッダーを付けない）。長い一覧画面では、表示直前に URL を取り直す
7. **`pending` のまま放置された行**（アップロード中に閉じた等）は、作成から一定時間後に R2 を確認して片付ける処理を用意する（毎回の一覧表示時に古い `pending` を掃除する程度で十分）
8. 利用者に渡すもの: バケット名、CORS の JSON（Worker の URL を埋めたもの）、登録してもらう Secret 名、Neon に流す SQL

---

## 3. 権限の考え方

- 署名付き URL は **URL を知っている人なら期限内は誰でも使える**（公式がベアラートークン相当と明記）。短い期限にし、発行前に必ずログインと権限を確認する
- R2 の API トークンは **Object Read & Write をバケット 1 つに絞る**。Admin 権限のトークンは使わない
- 保存先キーに `user_id` を含め、他人のキーを推測しても **Worker 側の権限確認で弾く**（キーの秘匿に頼らない）
- RLS により Neon 側でも他人の行は見えない。二重に守る

---

## 4. 削除の手順（ファイルと情報の両方を消す）

1. Worker が行の持ち主を確認する
2. R2 のファイルを削除する（S3 API の DELETE。削除操作は **無料**）
3. 成功したら Neon の行を削除する
4. R2 側の削除が失敗した場合は行を残し、利用者にエラーを表示して再試行できるようにする

退会（アカウント削除）時は、その `user_id` の行を一覧し、上記を 1 件ずつ行う。

> 利用者が画面から直接消したい場合は、**R2 → バケット → Objects** でファイルを選んで削除できる。ただし Neon の行は残るため、原則はアプリの削除機能を使う。

---

## 5. Preview でも使う

- Preview（`main` 以外のブランチ）は本番の Secret を引き継がない。`R2_ACCESS_KEY_ID` と `R2_SECRET_ACCESS_KEY` を **Settings → Runtime variables and secrets → Previews Base** にも登録する（`cloudflare_env_vars.md` 7 章）
- Preview の URL は `https://<Preview 名>-<Worker 名>.<アカウント名>.workers.dev` の形。CORS の `AllowedOrigins` に追加する必要がある
  - Origin のパターンには `*` を 1 つだけ使え、`*` は `.` をまたげる（公式）。`https://*-<Worker 名>.<アカウント名>.workers.dev` のようにラベルの途中に `*` を置く書き方が通るかは **未確認**。通らない場合は、確認したいブランチの Preview URL をそのまま 1 行追加する
- Preview と本番で **同じバケット** を使うと、確認用の投稿が本番のバケットに混ざる。分けたい場合は Preview 用バケットをもう 1 つ作り、`cloudflare.config.ts` の `isPreview` で `R2_BUCKET_NAME` を切り替え、Preview 用トークンのバケット範囲にも加える（Claude Code の作業）

---

## 6. 種類とサイズの制限（アプリ側で決めて検査する）

署名付き PUT URL は **Content-Type を固定できる** が、**サイズの上限は URL だけでは制限できない**（HTML フォームの POST ポリシーは R2 では非対応。`Content-Length` を署名に含めて強制できるかは未確認）。そのため「開始時に申告サイズを検査」「完了時に HEAD で実測値を検査し、超過なら削除」の二段構えにする。

| 項目 | 推奨の初期値 | 根拠・備考 |
| ---- | ---- | ---- |
| 画像の種類 | `image/jpeg`, `image/png`, `image/webp` | 主要ブラウザで表示できる。HEIC は多くのブラウザで表示できない（一般知識） |
| 動画の種類 | `video/mp4` と `video/quicktime`（どちらも中身は H.264 + AAC を推奨） | H.264 + AAC は主要ブラウザで再生できる組み合わせ（一般知識）。iPhone の動画は `.mov`（`video/quicktime`）で届くことがあり、`video/mp4` だけにすると保存できない場合がある。「7.」参照 |
| 画像の上限 | 10〜20 MB | アプリの用途で決める |
| 動画の上限 | 200〜500 MB 程度から | 1 回の送信の上限は **5 GiB**（公式）。それ以上はマルチパートが必要になり、仕組みが複雑になる |
| 署名付き URL の期限 | アップロード 10 分、閲覧 15 分 | 上限は 7 日（公式）。長すぎる期限は避ける |
| 1 ユーザーあたりの合計容量 | 用途に応じて設定 | 無料枠 10 GB・月を超えると課金される。Neon の `size_bytes` を合計して上限を設ける |

---

## 7. スマホで撮った動画・写真の注意（一般知識。Cloudflare の資料外）

- **iPhone の動画（MOV / HEVC）** は、iPhone や Mac の Safari では再生できるが、Android や Windows のブラウザでは再生できないことが多い。**画像（HEIC）** も同様
- 対処の選択肢
  1. **撮影側の設定で回避**: iPhone の **設定 → カメラ → フォーマット → 互換性優先** にすると、動画は H.264、写真は JPEG で保存される。ただし動画のファイル形式は `.mov` のままのことがある。利用者向けの案内文に入れる
  2. **アプリ側で受け付ける種類を絞る**: MP4 / MOV / JPEG / PNG / WebP 以外は「この形式は対応していません」と表示する
  3. **サーバー側で変換する**: Cloudflare Stream（動画）や Cloudflare Images（画像）を使う。費用と仕組みが増えるため、要件で求められた場合のみ（「9.」）
- ブラウザの `accept="video/mp4"` は目安に過ぎず、実際の種類はサーバー側でも検査する
- 動画の縦横（スマホで縦に撮ったもの）は、多くのブラウザが回転情報を解釈して正しく表示するが、古い環境では横倒しになることがある
- `<video>` でシーク（途中から再生）するには Range リクエストが使われる。R2 の S3 互換 API は GetObject の Range に対応している（公式の対応表）ため、署名付き GET URL でも途中再生できる見込み。ただし **実機では未確認** なので、公開後にスマホで途中再生を試す

---

## 8. 料金の注意

- 無料枠は **保存 10 GB・月、書き込み系（PutObject 等）100 万回、読み取り系（GetObject 等）1,000 万回**。転送量は無料。削除は無料
- 超過分は切り上げ課金（1.1 GB・月 → 2 GB・月として計算）
- 保存料金は 2027 年 1 月 1 日以降の新規契約で $0.0185 / GB・月（それ以前の契約は 2027 年 3 月 15 日まで $0.015）
- 動画はサイズが大きいため、**1 ユーザーあたりの合計容量の上限** をアプリ側で設け、Cloudflare の **Billing** で利用量を確認できることを利用者に伝える
- Infrequent Access（低頻度アクセス）ストレージは無料枠の対象外で、最低 30 日分課金される。本テンプレートでは使わない

---

## 9. 発展（要件で求められた場合のみ）

| やりたいこと | 選択肢 | 目安 |
| ---- | ---- | ---- |
| 長い動画を誰のスマホでも滑らかに再生したい（画質の自動切替、形式変換） | **Cloudflare Stream** | 保存 1,000 分ごとに月 $5 の前払い、配信 1,000 分ごとに $1。変換（エンコード）と送信は無料（公式）。R2 とは別の仕組みで、アップロード方法も変わる |
| 画像をサムネイルに縮小したい | **Cloudflare Images**（vinext の `next/image` 連携 `--image-optimization=cloudflare-images`） | 別途料金。R2 の署名付き URL とは組み合わせられない（独自ドメイン / 公開配信が前提）ため、設計の見直しが必要 |
| 5 GiB を超えるファイル | S3 API のマルチパートアップロード | 仕組みが複雑になるため、本テンプレートの標準には含めない |

---

## 10. 確かめられなかったこと（まとめ）

- R2 契約時に支払い方法の登録が必須かどうか（公式に明記なし。必要という利用者の報告は複数あり）
- CORS の `AllowedOrigins` で `https://*-<Worker 名>.<アカウント名>.workers.dev` のようなラベル途中のワイルドカードが使えるか（公式の規則は「`*` は 1 つまで」「`.` をまたげる」「ポートには使えない」のみで、位置の制限は書かれていない）
- 署名付き PUT URL で `Content-Length` を署名に含めてサイズを強制できるか
- 署名付き GET URL での動画の途中再生の実機動作（API としての Range 対応は公式で確認済み）
- 「7.」のスマホ動画・写真の再生可否は一般的なブラウザ仕様の知識であり、Cloudflare の資料で裏付けたものではない

---

## 11. 参考: 端末が使える人向け

本テンプレートの利用者には不要。バケット作成や CORS 設定は `cf r2 buckets create --name <バケット名>`、`cf r2 buckets cors replace <バケット名> --body "$(cat cors.json)"` でも行える。
