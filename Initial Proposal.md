---
project: Ackunity
created: 2025-12-17
tags:
  - definition
  - requirements
  - rust
  - nextjs
status: planning
---

# Project Ackunity 企画書

## 1. プロジェクト概要
**プロジェクト名:** Ackunity (Acknowledge + Unity)

**目的:**
複数団体の通知を統合管理し、ユーザーによる「認知 (Acknowledge)」を確実化するためのプラットフォーム。

**コアバリュー:**
* **確実な伝達:** 情報の見逃しを防ぐ（重要連絡のしつこい通知）。
* **管理の透明化:** 管理者が「誰が見ていないか」を即座に把握できる。
* **マルチチャネル:** Web、Discord、Slack、LINEなど、ユーザーの好む媒体へ通知を届ける。

## 2. システムアーキテクチャ (Proxmox LXC構成)
セキュリティとスケーラビリティのため、**Webフロントエンド**と**バックエンドAPI/DB**を完全に分離したコンテナで運用する。

### Container A: Backend (API & Bot & DB)
* **Role:** データ永続化、ビジネスロジック、外部プラットフォーム連携。
* **Tech Stack:**
    * Language: Rust
    * Web Framework: Axum (REST API)
    * Discord Bot: Serenity or Poise
    * Database: PostgreSQL (via `sqlx`)
    * Runtime: Tokio (WebサーバーとBotを同一プロセス内で非同期実行)
* **Network:** Container A からのAPIリクエストのみ許可（Firewallで制限）。外部直接アクセス遮断。
### Container B: Frontend (Web Server)
* **Role:** ユーザーインターフェースの提供、SSR/BFF。
* **Tech Stack:**
    * Next.js 14+ (App Router)
    * Language: TypeScript
    * Styling: SCSS (Module)
    * Linting: Biome
* **Network:** 公開インターネットからのHTTPSリクエストを受け付ける。



## 3. 機能要件詳細

### 3.1 ユーザー管理
* **認証:**
    * メールアドレス登録必須。
    * **二段階認証 (2FA) 必須:** TOTP (Google Authenticator等)。未完了アカウントは機能利用不可。
* **連携:** Discordアカウント、LINEアカウントとの紐付け。

### 3.2 団体 (Organization) 管理
* **作成:** 誰でも作成可能（作成者は自動的に管理者）。
* **参加:**
    * 招待コード、または検索経由。
    * **パスワード保護:**
        * *保護なし:* 非メンバーでも通知閲覧可（公開掲示板運用）。
        * *保護あり:* メンバーのみ閲覧可。パスワード必須。
* **管理機能:**
    * 団体名・アイコン変更。
    * 連携設定（Discord Server / LINE Group）。
    * 団体削除、メンバーKick/Ban。
    * 参加コード再生成、パスワード変更。

### 3.3 権限ロール (RBAC)

| 権限 | 管理者 (Admin) | 運営 (Moderator) | メンバー (Member) |
| :--- | :---: | :---: | :---: |
| 団体設定変更 | ✅ | ❌ | ❌ |
| メンバー管理(昇格/降格) | ✅ | ❌ | ❌ |
| キック/BAN | ✅ | ✅ | ❌ |
| 通知の配信 | ✅ | ✅ | ❌ |
| 通知閲覧 | ✅ | ✅ | ✅ |
| Acknowledge/Reaction | ✅ | ✅ | ✅ |

### 3.4 通知システム (Core Feature)
通知は以下のプロパティを持つ。

* **基本情報:**
    * タイトル
    * 内容（Markdown / Hyperlink対応）
    * 開始時刻 (Optional)
    * 終了時刻 (Optional)
* **重要度レベル:**
    1.  **お知らせ (Info):** 単なる共有。Ack不要。
    2.  **要確認 (Action Required):** Ackボタン表示。リストに残り続ける。
    3.  **重要連絡 (Urgent):** Ack必須。Ackするまでメール/Discord/LINE等で**定期的にリマインド（督促）**を行う。
* **リアクション:**
    * デフォルト: `Acknowledge` (既読) ボタン。
    * カスタム: 賛成/反対、日程調整などの選択肢を設定可能。
    * 管理者ビュー: 誰がいつAckしたか、誰が未読かを一覧表示。

### 3.5 連携機能
* **Discord:**
    * Bot導入済みサーバーに対し、Ackunity通知をチャンネル転送。
    * スラッシュコマンド経由での通知配信。
* **LINE:**
    * LINE公式アカウント（Bot）と友だち連携。
    * 重要通知のプッシュ通知。

## 4. UI/UX デザインコンセプト
* **基本レイアウト:** Discordオマージュ。
    * **右カラム:** 所属団体アイコン一覧（Discord風ナビゲーション）。
    * **メインエリア:** 通知フィード。
* **ホーム画面 (Aggregated Feed):**
    * 全所属団体の通知を統合表示。
    * **ソートロジック:** `重要度 DESC` > `期限(終了/開始) ASC`。
    * 未Ackの重要通知を最上部固定。
* **詳細表示:** 通知クリックでモーダルまたは詳細ページ展開。

## 5. データベース設計案 (主要エンティティ)
※ Rust `sqlx` 使用前提

* **users**
    * `id`, `email`, `password_hash`, `2fa_secret`, `discord_id`, `line_id`
* **organizations**
    * `id`, `name`, `icon_url`, `password_hash`, `owner_id`
* **members**
    * `user_id`, `org_id`, `role` (enum: Admin, Mod, Member), `joined_at`
* **notifications**
    * `id`, `org_id`, `author_id`, `title`, `body`, `severity`, `start_at`, `end_at`
* **acknowledgments**
    * `notification_id`, `user_id`, `acked_at`, `reaction_choice`

## 6. 技術スタック・構成
* **Frontend:** Next.js, TypeScript, SCSS, Biome
* **Backend:** Rust, Axum, Serenity/Poise, SQLx
* **DB:** PostgreSQL
* **Infra:** Proxmox LXC (Frontend / Backend 分離)