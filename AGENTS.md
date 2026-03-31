# Copilot / AI エージェント向け指示書

## このgemの概要

`carrierwave_backgrounder` は CarrierWave のファイルアップロード処理・保存をリクエストサイクルから切り離し、バックグラウンドジョブへ委譲するgemです。バックエンドとして **ActiveJob**（デフォルト）と **Sidekiq** をサポートします。

処理モードは2種類：
- **`process_in_background`** – オリジナルファイルを即時保存し、バージョン生成をバックグラウンドで実行。S3等のリモートストレージに適します。
- **`store_in_background`** – ファイルをキャッシュして後から保存。`[column]_tmp` DBカラムと、全サーバー間で共有された `/tmp` が必要。

## コマンド

```bash
# 全スペック実行（デフォルト rake タスク）
bundle exec rake

# 特定のスペックファイルのみ実行
bundle exec rspec spec/integrations/process_in_background_spec.rb

# 行番号指定で単一テストを実行
bundle exec rspec spec/integrations/process_in_background_spec.rb:11

# キューバックエンドを指定してテスト
QUEUE_ADAPTER=sidekiq bundle exec rake
QUEUE_ADAPTER=active_job bundle exec rake
```

画像バージョン生成テストには ImageMagick が必要です（`brew install imagemagick`）。

## アーキテクチャ

```
lib/backgrounder/
  orm/base.rb              # モデルDSL: process_in_background, store_in_background
  support/backends.rb      # バックエンド選択; Sidekiq または ActiveJob へのディスパッチ
  workers/base.rb          # 共通ワーカーロジック: レコード検索・RecordNotFound ハンドリング
  workers/*_mixin.rb       # 実行ロジック (ProcessAssetMixin, StoreAssetMixin)
  workers/process_asset.rb # Sidekiq ワーカー
  workers/store_asset.rb   # Sidekiq ワーカー
  workers/active_job/      # ActiveJob バリアント
  railtie.rb               # ActiveRecord / Mongoid / DataMapper コールバックの接続
spec/
  integrations/            # 全テストはインテグレーションレベル（ユニットテストなし）
  support/dummy_app/       # インテグレーションスペックが使用する Rails 8.x フルアプリ
  support/global_macros.rb # ヘルパー: load_file, process_latest_sidekiq_job, file_count
  rails_helper.rb          # ENV['QUEUE_ADAPTER'] による デュアルアダプター セットアップ
```

## 重要な規約

### 動的メソッド生成
`orm/base.rb` は `class_eval` を使い、`process_in_background` / `store_in_background` 呼び出し時にホストモデルへ `after_commit` コールバックと属性アクセサを注入します。生成されるメソッドは `[column]_processing`、`process_[column]_upload`、`enqueue_[column]_background_job?` のパターンに従います。

### ワーカー mixin パターン
Sidekiq と ActiveJob のワーカーはロジックを重複させません。実際のジョブ処理は `*_mixin.rb` に集約され、各ワーカーは対応する mixin を include します。ジョブロジックを変更する場合は mixin を編集してください。

### バックエンド抽象化
`Support::Backends#enqueue_for_backend` が唯一のディスパッチポイントです。Sidekiq は `client_push`、ActiveJob は `perform_later` を使用します。新しいバックエンドのサポートはここに追加します。

### インテグレーション専用テストスイート
全スペックは `spec/integrations/` に置かれ、Rails ダミーアプリを使って実行されます。Sidekiq は `sidekiq/testing` のインラインモードでテストされます。`QUEUE_ADAPTER` 環境変数でアダプターを切り替えられ、CI では両方を検証します。

### エラー抑制
`suppress_record_not_found_errors`（デフォルト: `true`）は、バックグラウンドジョブ実行前にレコードが削除された場合の `ActiveRecord::RecordNotFound` を抑制します。イニシャライザでアプリごとに設定可能です。
