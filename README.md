# ホテル地下施設 予約管理ツール

ホテル地下施設(カラオケ・岩盤浴・PJ・ランドリー)の予約管理をGoogleスプレッドシートからWebアプリへ移行するプロジェクトです。スタッフが予約表を見ながら予約の登録・変更・キャンセルを行い、管理者が施設や部屋番号を管理します。仕様の詳細は [docs/](docs/) 配下を参照してください。

## 現在できること

- **一般スタッフ**(`/staff`): 共通アクセスコードでログインし、予約表の確認、予約の新規登録・変更・キャンセル・利用中への切り替えができる
- **管理者**(`/admin`): メールアドレスとパスワードでログインし、施設と部屋番号の追加・編集・有効/無効の切り替えができる
- 予約の重複は、PostgreSQLの部分EXCLUDE制約でDB側でも防止する
- 予約の変更履歴を監査ログに記録する

開発の進み具合は、下の「開発の進捗」を参照してください。

- [docs/01-requirements.md](docs/01-requirements.md) 要件定義書
- [docs/05-database-design.md](docs/05-database-design.md) データベース設計・ER図
- [docs/10-deployment-operation.md](docs/10-deployment-operation.md) デプロイ・運用・開発フェーズ計画

## 技術構成

- Next.js(App Router)/ React / TypeScript
- Tailwind CSS + shadcn/ui
- Prisma(スキーマ管理)+ Supabase(PostgreSQL)
- 入力検証:Zod + React Hook Form
- 認証:署名付きセッション(スタッフと管理者で別の鍵)、パスワードは bcrypt でハッシュ化
- 重複予約防止:PostgreSQLの部分EXCLUDE制約(`prisma/manual-migrations/`)

## セットアップ手順

### 1. 依存関係のインストール

```bash
npm install
```

### 2. Supabaseプロジェクトの準備

1. [Supabase](https://supabase.com/)で開発用プロジェクトを作成する(無料枠で開始可能)。
2. ダッシュボード右上の「Connect」→「ORMs」→「Prisma」から `DATABASE_URL`(トランザクションプーラー)と `DIRECT_URL`(セッションプーラー、マイグレーション用)をまとめて取得する。
3. Project Settings > API Keys から `Project URL` と `anon public` キーを取得する。

### 3. 環境変数の設定

```bash
cp .env.example .env
```

`.env` を開き、値を設定してください。`.env` はGit管理対象外です。

| 変数 | 内容 |
|---|---|
| `DATABASE_URL` | Supabaseのトランザクションプーラー(実行時に使用) |
| `DIRECT_URL` | Supabaseのセッションプーラー(マイグレーション時に使用) |
| `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabaseの接続情報(現時点ではコード内で未使用) |
| `SUPABASE_SERVICE_ROLE_KEY` | サーバー専用のキー。クライアントへ公開しない |
| `ADMIN_SESSION_SECRET` | 管理者セッションの署名鍵(ランダムな長い文字列) |
| `STAFF_SESSION_SECRET` | 一般スタッフセッションの署名鍵(管理者用とは別の値にする) |
| `CRON_SECRET` | Vercel Cronからのリクエスト検証用 |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` / `SEED_STAFF_ACCESS_CODE` | シード投入時だけ使う初期の管理者とアクセスコード |

### 4. データベースのマイグレーション

```bash
# 1. schema.prisma に基づく基本テーブルを作成
npx prisma migrate dev --name init

# 2. 重複予約防止のEXCLUDE制約など、Prismaで表現できない制約を追加
npx prisma migrate dev --create-only --name reservation_constraints
# 生成された prisma/migrations/<timestamp>_reservation_constraints/migration.sql の中身を
# prisma/manual-migrations/001_reservation_constraints.sql の内容で置き換えてから、以下を実行
npx prisma migrate dev
```

### 5. 初期データの投入

```bash
# 管理者アカウントのメール/パスワードを指定したい場合は環境変数で上書き可能
# SEED_ADMIN_EMAIL=admin@example.com SEED_ADMIN_PASSWORD=xxxxxxxx npx prisma db seed
npx prisma db seed
```

施設6件・部屋番号55件・システム設定(予約可能日数など)・管理者アカウント1件が投入されます。**シードで作成される管理者パスワードとスタッフ用アクセスコードは仮のものなので、本番投入前に必ず変更してください。**

### 6. 開発サーバーの起動

```bash
npm run dev
```

[http://localhost:3000](http://localhost:3000) で確認できます。

## よく使うコマンド

| コマンド               | 内容                                    |
| ---------------------- | --------------------------------------- |
| `npm run dev`          | 開発サーバー起動                        |
| `npm run build`        | 本番ビルド                              |
| `npm run lint`         | ESLintによる静的解析                    |
| `npm run format`       | Prettierによる自動整形                  |
| `npm run format:check` | Prettierのフォーマットチェックのみ      |
| `npx tsc --noEmit`     | 型チェック                              |
| `npx prisma studio`    | DBの中身をブラウザで確認                |
| `npx prisma generate`  | schema.prisma からPrisma Clientを再生成 |

## ディレクトリ構成

```
docs/                          仕様書一式(要件・業務ルール・画面・DB・API・認証・テスト計画など)
prisma/
  schema.prisma                DBスキーマ定義
  migrations/                  マイグレーション
  manual-migrations/           PrismaのDSLで表現できない制約(EXCLUDE制約等)のSQL
  seed.ts                      初期データ投入スクリプト
src/
  app/
    staff/                     一般スタッフ画面(ログイン・予約表)
    admin/                     管理者画面(ログイン・施設管理・部屋番号管理)
  actions/                     Server Actions(認証・施設・部屋・予約)
  components/
    staff/                     予約表・予約フォームなど
    admin/                     施設・部屋の編集フォームなど
    ui/                        shadcn/uiコンポーネント
  lib/
    auth/, session.ts          認証とセッション
    validation/                入力検証のスキーマ(Zod)
    reservation-grid.ts        予約表の座標計算
    audit.ts                   監査ログの記録
    prisma.ts                  Prisma Clientの共有インスタンス
  generated/prisma/            Prisma Clientの生成コード(Git管理対象外)
```

## 開発の進捗

開発は [docs/10-deployment-operation.md](docs/10-deployment-operation.md) の開発フェーズ計画(フェーズ1〜15)に沿って進めています。

| 状態 | 内容 |
|---|---|
| 実装済み | 管理者・スタッフの認証、施設・部屋番号の管理、予約の登録・変更・キャンセル・利用中への切り替え、予約表の画面 |
| 未実装 | ドラッグ&ドロップ、自動ステータス更新・清掃、通知([docs/03-notification-jobs.md](docs/03-notification-jobs.md))、施設の利用停止、アナリティクス、テスト一式、Vercelへの公開 |
