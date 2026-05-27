# CarrierWave Backgrounder

---
⚠️ 2026/05/27 追記
## carrierwave_backgrounder（フォーク）の依存gemアップデート対応フロー
[carrierwave_backgrounder](https://github.com/lardawge/carrierwave_backgrounder/tree/main)が2026/03~でアーカイブされてしまったが、画像アップロード処理時のタイムアウトエラー解消のためフォークして使用し続けるので、メンテナンス方法を記載する
- フォーク先：https://github.com/litalico-engineering/carrierwave_backgrounder 
- 関連issue：https://github.com/litalico-engineering/snabi/issues/23145

### 対応が必要になるタイミング

carrierwave_backgrounderの[gemspec](https://github.com/litalico-engineering/carrierwave_backgrounder/blob/litalico-snabi/carrierwave_backgrounder.gemspec)に以下の依存関係が定義されている。

```ruby
s.add_dependency "carrierwave", ["> 2.0", "< 4.0"]
s.add_dependency "rails", ["> 6.0", "< 8.2"]
```

snabi側で`Rails`または`CarrierWave`をgemspecの上限以上にアップデートしようとしたときに対応が必要になる。
snabi側で`bundle install`または`bundle update`を実行した際に、Bundlerが依存関係を解決できずエラーになる。

例：Railsを8.2以上にした場合
```
Bundler could not find compatible versions for gem "rails":
  In Gemfile:
    rails (~> 8.2)
  In gemspec:
    carrierwave_backgrounder was resolved to 1.1.2, which depends on
      rails (> 6.0, < 8.2)
```

### 対応手順

#### 1. フォーク先リポジトリをclone（初回のみ）

```bash
cd ~
git clone https://github.com/litalico-engineering/carrierwave_backgrounder.git
cd carrierwave_backgrounder
git checkout litalico-snabi
```

2回目以降は`git pull origin litalico-snabi`で最新を取得。

#### 2. gemspecのバージョン上限を修正

例：Railsの場合
```ruby
# 変更前
s.add_dependency "rails", ["> 6.0", "< 8.2"]
# 変更後（上限を引き上げる）
s.add_dependency "rails", ["> 6.0", "< 9.0"]
```

#### 3. snabi側と同じバージョンでテストできるようにする

フォーク先のGemfileに一時的にsnabi側と同じバージョンを指定する。

```ruby
# carrierwave_backgrounder/Gemfile
source "http://rubygems.org"
gemspec
gem "rails", "8.1.2"  # snabi側で使いたいバージョンに指定
```

```bash
bundle install
```

`bundle exec rails -v`等で、snabi側と同じバージョンが入ったことを確認する。

※ この変更はテスト用なので、pushする前にGemfileから追加した行を削除すること。

#### 4. テスト実行

```bash
bundle exec rspec
```

#### 5. テスト結果に応じた対応

| 結果 | 対応 |
| --- | --- |
| 全テスト通過 | 手順6へ進む |
| テスト失敗 | 失敗内容を確認し、gemのコードを修正してテストが通るようにする |
| 修正が困難 | 使用していないコードでエラーが発生している場合は[こちら](https://github.com/litalico-engineering/snabi/pull/25230)などを参考に自前実装を検討 or Active Storageへの移行を検討する |

#### 6. フォーク先に変更内容があればPR作成・マージ・push
ブランチを切ってから変更をコミット・pushし、PR経由でマージする

```bash
git checkout -b update-rails-upper-bound
git add -A
git commit -m "gemspecのRails上限を引き上げ"
git push origin update-rails-upper-bound
# GitHub UI で base: litalico-snabi の PR を作成 → レビュー → マージ
```

#### 7. snabi側で反映

```bash
cd ~/snabi
bundle update carrierwave_backgrounder
# railsやcarrierwaveのアップデートもする場合はGemfileにバージョン指定した上で下記を実行
bundle update rails carrierwave_backgrounder
```

下記のGemfile.lockのリビジョン（コミットハッシュ）がフォーク先の最新のコミットに更新される。
```lock
GIT
  remote: https://github.com/litalico-engineering/carrierwave_backgrounder.git
  revision: f3952516800358e7b1395e279a4ae9471bbb9fd4
  branch: litalico-snabi
  specs:
    carrierwave_backgrounder (1.1.2)
      carrierwave (> 2.0, < 4.0)
      rails (> 6.0, < 8.2)
```

Railsやcarrierwaveも一緒にアップデートする場合は、Gemfileのバージョンを指定した上で、updateの対象に含める（新旧の依存関係でエラーが生じないように同時にupdateする）

#### 8. stagingで確認

PRをstagingにデプロイし、carrierwave_backgrounderを使用している箇所で画像アップロード処理を手動確認する。
- 画像アップロードが問題なくできているか
- sサイズmサイズlサイズの非同期処理が問題なくできているか
- 例）https://staging.snabi.jp/biz/facilities/1/picture_stocks や https://staging.snabi.jp/biz/facilities/34173/blog_articles/636452/edit の「画像をアップロードする」から確認

問題が起きた場合は、フォーク側またはsnabi側のコードを修正し、手順6-7を再度実行する。

### テスト実行環境の前提条件

- Ruby：`.ruby-version`参照（`rbenv local <version>`で切り替え。rails のアップデートの前提として必要になる場合あり）
- ImageMagick：`brew install imagemagick`

### その他
なるべく機を見て、railsと相性の良い`ActiveStorage`に寄せていくことを検討する

---
## Maintenance Notice

I am officially stopping active maintenance on this project after many years. Due to changes in the ecosystem and the availability of alternative solutions, this project is no longer something I plan to evolve further.

It has been a pleasure contributing to the open source community and solving a problem I encountered in my journey as an engineer. I hope this project has been helpful to others over the years.

Cheers!
---

[![Build Status](https://github.com/lardawge/carrierwave_backgrounder/actions/workflows/ruby-ci.yml/badge.svg)](https://github.com/lardawge/carrierwave_backgrounder/actions/workflows/ruby-ci.yml)
[![Maintainability](https://qlty.sh/gh/lardawge/projects/carrierwave_backgrounder/maintainability.svg)](https://qlty.sh/gh/lardawge/projects/carrierwave_backgrounder)

---
I am a fan of CarrierWave. That being said, I don't like tying up requests waiting for images to process.

This gem addresses that by offloading processing or storaging/processing to a background task.
We currently support ActiveJob and Sidekiq.

## Background options

There are currently two offerings for backgrounding upload tasks which are as follows;

```ruby
# This stores the original file with no processing/versioning.
# It will upload the original file to s3.
# This was developed to use in cases where you do not have access to the cached location such as Heroku.

Backgrounder::ORM::Base::process_in_background
```

```ruby
# This does nothing to the file after it is cached which makes it fast.
# It requires a column in the database which stores the cache location set by carrierwave so the background job can access it.
# The drawback to using this method is the need for a central location to store the cached files.
#
# IMPORTANT: Only use this method if you have full control over your tmp storage directory and can mount it on every deployed server.

Backgrounder::ORM::Base::store_in_background
```

## Installation and Usage

These instructions assume you have previously set up [CarrierWave](https://github.com/jnicklas/carrierwave) and your queuing lib of choice.

Take a look at the [Rails app](spec/support/dummy_app) to see examples of setup.

In Rails, add the following your Gemfile:

```ruby
gem 'carrierwave_backgrounder'
```

Run the generator which will create an initializer in config/initializers.
```bash
rails g carrierwave_backgrounder:install
```

You can pass additional configuration options to Sidekiq:

```ruby
CarrierWave::Backgrounder.configure do |c|
  c.backend :sidekiq, queue: :awesome_queue, size: 3
end
```

**IMPORTANT FOR SIDEKIQ BACKEND** - carrierwave (default queue name) should be added to your queue list or it will not run:

```yml
:queues:
  - [carrierwave, 1]
  - default
```

In your CarrierWave uploader file you will need to add a cache directory as well as change cache_storage to File:

```ruby
class AvatarUploader < CarrierWave::Uploader::Base
  include ::CarrierWave::Backgrounder::Delay

  # This is required if you are using S3 or any other remote storage.
  # CarrierWave's default is to store the cached file remotely which is slow and uses bandwidth.
  # By setting this to File, it will only store on saving of the record.
  cache_storage CarrierWave::Storage::File

  # It is recommended to set this to a persisted location if you are using `::store_in_background`.
  def cache_dir
    "path/that/persists"
  end

  #etc...
end
```

### To use process_in_background

In your model:

```ruby
mount_uploader :avatar, AvatarUploader
process_in_background :avatar
```

Optionally you can add a column to the database which will be set to `true` when
the background processing has started and to `false` when the background processing is complete.

This is set to true in the after_commit hook when the job is created. It is very useful if you are waiting to notify the user of completion.

```ruby
add_column :users, :avatar_processing, :boolean, null: false, default: false
```

### To use store_in_background

In your model:

```ruby
mount_uploader :avatar, AvatarUploader
store_in_background :avatar
```

Add a column to the model which will store the temp file location:

```ruby
add_column :users, :avatar_tmp, :string
```

## Usage Tips

### Bypass backgrounding
If you need to process/store the upload immediately:

```ruby
@user.process_<column>_upload = true
```

This must be set before you assign an upload:

```ruby
@user = User.new
@user.process_avatar_upload = true
@user.attributes = params[:user]
```

### Override worker
To override the worker in cases where additional methods need to be called or you have app specific requirements, pass the worker class as the second argument:

```ruby
process_in_background :avatar, MyParanoidWorker
```

Then create a worker that subclasses carrierwave_backgrounder's worker.
Each method, #store_in_background and #process_in_background has there own worker.

#### For Sidekiq
`process_in_background` subclass `::CarrierWave::Workers::ProcessAsset`
`store_in_background` subclass `::CarrierWave::Workers::StoreAsset`

#### For ActiveJob
`process_in_background` subclass `::CarrierWave::Workers::ActiveJob::ProcessAsset`
`store_in_background` subclass `::CarrierWave::Workers::ActiveJob::StoreAsset`

```ruby
# Sidekiq Example

class User < ActiveRecord::Base
  mount_uploader :avatar, AvatarUploader
  process_in_background :avatar, MyParanoidWorker
end

class MyParanoidWorker < ::CarrierWave::Workers::ProcessAsset
  # ...or subclass CarrierWave::Workers::StoreAsset if you're using store_in_background

  def error(job, exception)
    report_job_failure  # or whatever
  end

  # other hooks you might care about
end
```

```ruby
# ActiveJob Example

class User < ActiveRecord::Base
  mount_uploader :avatar, AvatarUploader
  process_in_background :avatar, MyActiveJobWorker
end

class MyActiveJobWorker < ::CarrierWave::Workers::ActiveJob::StoreAsset
  after_perform do
    # your code here
  end
end
```

## License

Copyright (c) 2011 Larry Sprock

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
