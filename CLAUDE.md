# プロジェクト設定

## 基本設定
```yaml
プロジェクト名: ピザ予約アプリ（キッチンカー用）
開始日: 2025-12-10
技術スタック:
  frontend: React 18 + TypeScript 5 + MUI v6 + Vite 5
  backend: Python 3.11+ + FastAPI + SQLAlchemy 2.0
  database: PostgreSQL (Neon)
  infrastructure: Vercel (frontend), Google Cloud Run (backend)
```

## 開発環境
```yaml
ポート設定:
  # 複数プロジェクト並行開発のため、一般的でないポートを使用
  frontend: 3247
  backend: 8432
  database: 5433

環境変数:
  設定ファイル: .env.local（ルートディレクトリ）
  必須項目:
    - DATABASE_URL
    - SQUARE_API_KEY
    - SQUARE_ACCESS_TOKEN
    - FIREBASE_API_KEY
    - FIREBASE_PROJECT_ID
    - FIREBASE_MESSAGING_SENDER_ID
    - FIREBASE_APP_ID
    - CLOUDINARY_CLOUD_NAME
    - CLOUDINARY_API_KEY
    - ADMIN_PASSWORD_HASH
```

## テスト認証情報
```yaml
開発用アカウント:
  管理者:
    password: pizza_dev_2025（開発環境のみ）

外部サービス:
  Square: テストモード使用（本番キーは環境変数で管理）
  Firebase: 開発プロジェクト使用
```

## コーディング規約

### 命名規則
```yaml
ファイル名:
  - コンポーネント: PascalCase.tsx (例: ReservationPage.tsx)
  - ユーティリティ: camelCase.ts (例: formatTime.ts)
  - 定数: UPPER_SNAKE_CASE.ts (例: API_ENDPOINTS.ts)

変数・関数:
  - 変数: camelCase
  - 関数: camelCase
  - 定数: UPPER_SNAKE_CASE
  - 型/インターフェース: PascalCase
```

### コード品質
```yaml
必須ルール:
  - TypeScript: strictモード有効
  - 未使用の変数/import禁止
  - console.log本番環境禁止
  - エラーハンドリング必須
  - 関数行数: 100行以下（96.7%カバー）
  - ファイル行数: 700行以下（96.9%カバー）
  - 複雑度: 10以下
  - 行長: 120文字

フォーマット:
  - インデント: スペース2つ
  - セミコロン: あり
  - クォート: シングル
```

## プロジェクト固有ルール

### APIエンドポイント
```yaml
命名規則:
  - RESTful形式を厳守
  - 複数形を使用 (/reservations, /schedules)
  - ケバブケース使用 (/business-schedules)

例:
  - GET /api/business-schedules - 営業日一覧取得
  - GET /api/business-schedules/{id}/available-slots - 空き枠取得
  - POST /api/reservations - 予約作成
  - POST /api/refunds - 返金処理
  - POST /api/admin/login - 管理者ログイン
```

### 型定義
```yaml
配置:
  frontend: src/types/index.ts
  backend: src/types/index.ts

同期ルール:
  - 両ファイルは常に同一内容を保つ
  - 片方を更新したら即座にもう片方も更新
  - API通信で使用するデータ型は必ず定義
```

### 4分刻みの予約枠管理
```yaml
重要な実装ルール:
  - 予約時刻は必ず4分単位に正規化（00, 04, 08, 12...）
  - 1枚=1コマ=4分
  - 複数枚予約は複数コマを取得
  - 予約枠の開始時刻はTIMESTAMP型で管理
  - 営業時間の範囲チェックを必ず実施
```

### 決済処理
```yaml
Square統合:
  - テスト環境と本番環境でAPIキーを切り替え
  - デポジット金額は1000円固定
  - 決済手数料（2.5-3.25%）は事業者負担
  - 返金時の決済手数料も事業者負担
  - Square決済IDは必ず保存

セキュリティ:
  - APIキーは環境変数で管理
  - 決済情報はSquare側で管理（自社DBには保存しない）
```

### プッシュ通知
```yaml
Firebase Cloud Messaging:
  - FCMトークンは予約時に保存
  - 15分前通知はAPScheduler（Cronジョブ）で管理
  - 当日予約は即座に管理者に通知
  - PWA対応（manifest.json必須）
```

### 店主音声機能
```yaml
音声ファイル管理:
  - Cloudinaryで音声ファイルをホスティング
  - ファイル形式: MP3（64kbps推奨）
  - 音声ON/OFFトグルボタンは常に表示
  - デフォルトはOFF（ユーザーが選択してON）
  - 音声再生時は視覚的フィードバック

実装:
  - HTML5 Audio API使用
  - 初回ユーザーインタラクションでAudioContext初期化
  - 音声設定はLocalStorageで永続化
```

## 🆕 最新技術情報（知識カットオフ対応）
```yaml
# Web検索で解決した破壊的変更を記録

React 18:
  - StrictModeでのuseEffect二重実行に注意
  - 自動バッチング有効

Firebase SDK v9+:
  - モジュラー形式に移行
  - 旧形式（v8）のインポートは非推奨

Square API:
  - 2025年版APIエンドポイント確認済み
  - 手数料率: 2.5-3.25%（2025年12月時点）

Neon PostgreSQL:
  - サーバーレスで接続プーリング不要
  - 接続文字列に?sslmode=require必須
```

## プロジェクト管理

### MVP（2ページ）の優先順位
```yaml
最優先:
  - P-001: 予約ページ（お客様向け）
  - P-002: 管理ダッシュボード（店主向け）

Phase 11で追加予定（今は作らない）:
  - 会員登録・ログイン機能
  - 予約履歴ページ
  - マイページ
  - 詳細な統計・分析機能
```

### 開発フロー
```
Phase 1: 要件定義 ✅
↓
Phase 2: Git/GitHub管理（任意）
↓
Phase 3: フロントエンド基盤
↓
Phase 4: ページ実装（P-001, P-002）
↓
Phase 5: バックエンド基盤
↓
Phase 6: API実装
↓
Phase 7: E2Eテスト
↓
Phase 8: デプロイ準備
↓
Phase 9: 本番デプロイ
↓
Phase 10: 本番運用診断
↓
Phase 11: 機能拡張（必要に応じて）
```

## 重要な設計決定事項

### 返金ポリシー
```yaml
方針: 自動返金なし、チャットボット経由の連絡時のみ対応

条件:
  - 予約時間に来店できなかった場合
  - 予約日から3日以内に連絡
  - 理由を簡潔に記入（任意）

処理フロー:
  1. お客様がチャットボット経由で返金希望と連絡
  2. 店主の管理画面に通知
  3. 店主が状況確認後、返金ボタンをクリック
  4. Square API経由で返金実行
  5. お客様に1000円全額返金（決済手数料36円は店主負担）
```

### 認証設計（MVP版）
```yaml
お客様: 認証不要（ゲストとして予約可能）
管理者: シンプルなパスワード認証（1つの固定パスワード）

将来の拡張（Phase 11）:
  - お客様の会員登録・ログイン機能
  - 複数管理者アカウント
  - 権限管理
```

### キッチンカーの特殊要件
```yaml
不定期営業:
  - 月6-8回の営業
  - 営業日・場所は都度設定
  - 営業カレンダーを動的に管理

2部制:
  - 昼の部: 11:00-14:00
  - 夜の部: 17:00-20:00

予約締切:
  - 基本: 15分前まで
  - 特例: 営業時間中でも空きがあれば予約可能
```

## トラブルシューティング

### よくある問題

**問題1: プッシュ通知が届かない（iOS Safari）**
```
原因: PWAとしてホーム画面に追加していない
解決: ユーザーにホーム画面追加を案内
```

**問題2: 音声が再生されない（モバイル）**
```
原因: 初回ユーザーインタラクションなしでAudioContext初期化
解決: 初回クリック時にAudioContext.resume()を実行
```

**問題3: Square決済エラー**
```
原因: テスト環境と本番環境のAPIキー混在
解決: 環境変数を確認、.env.localと.env.productionを分離
```

**問題4: 4分刻みがずれる**
```
原因: タイムゾーン処理の不備
解決: サーバー側でUTC保存、表示時にJSTに変換
```

---

**作成日**: 2025-12-10
**最終更新日**: 2025-12-10
