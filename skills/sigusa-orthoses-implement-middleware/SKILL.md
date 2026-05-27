---
name: sigusa-orthoses-implement-middleware
description: >
  任意の gem に対して orthoses ミドルウェアを実装するためのスキル。
  「orthoses のミドルウェアを実装したい」「{gem名} の型を自動生成したい」
  「orthoses-{gem名} を作りたい」といった要求が来たら必ずこのスキルを使う。
  orthoses の CallTracer パターン、gem_rbs_collection の型定義調査、
  テスト設計まで含めた実装全体をガイドする。
---

# orthoses ミドルウェア実装スキル

orthoses は Ruby の RBS 型定義を自動生成するフレームワーク。
このスキルは「対象 gem の DSL 呼び出しをトレースして型シグネチャを store に追記する」
というパターンを、調査→計画→実装の順にガイドする。

---

## 引数

スキル呼び出し時に対象 gem 名を引数として受け取る。

```
/implement-orthoses-middleware ancestry
/implement-orthoses-middleware acts_as_taggable_on
```

引数が渡された場合は、それを対象 gem 名として以降の全ステップで使用する。
引数が省略された場合は、作業を始める前にユーザーに対象 gem 名を確認する。

対象 gem 名が決まったら、以下の変数として扱う：

- `{gem_name}` — gem の名前（例: `ancestry`）
- `{GemName}` — Ruby のクラス名形式（例: `Ancestry`）
- `{gem_module}` — gem が提供する主要モジュール名（調査で確定させる）

---

## ワークフロー概要

```
Step 1: 調査  → tmp/{branch}_{timestamp}/research.md
Step 2: 計画  → tmp/{branch}_{timestamp}/plan.md
Step 3: 実装  → lib/ + spec/ + sig/ を変更
```

タイムスタンプは `YYYYmmddHHMMSS` 形式、ブランチ名は `git branch --show-current` で取得する。

---

## Step 1: 調査

以下の 3 点を調査して `research.md` に保存する。

### 1-1. 対象 gem の DSL

- クラスマクロの名前とシグネチャ（例: `has_ancestry(options = {})`）
- マクロを呼び出すと include/extend されるモジュール一覧
- マクロのオプション一覧（キー・型・デフォルト値・意味）

### 1-2. 型定義の確認

まず gem 自体に `sig/` や `.rbs` ファイルが含まれているか確認する。

```bash
gh api "repos/{owner}/{repo}/contents/sig" \
  | python3 -c "import sys,json; [print(f['path']) for f in json.load(sys.stdin)]"
```

**gem 自体に型定義がある場合はここで終了。** gem_rbs_collection は調べない。

gem 自体に型定義がない場合のみ、gem_rbs_collection を `gh` で確認する。

```bash
# 収録バージョン一覧
gh api "repos/ruby/gem_rbs_collection/contents/gems/{gem_name}" \
  | python3 -c "import sys,json; [print(f['name']) for f in json.load(sys.stdin)]"

# バージョン内のファイル一覧
gh api "repos/ruby/gem_rbs_collection/contents/gems/{gem_name}/{version}" \
  | python3 -c "import sys,json; [print(f['path']) for f in json.load(sys.stdin)]"

# _test/test.rbs（正規パターンの確認に必須）
gh api "repos/ruby/gem_rbs_collection/contents/gems/{gem_name}/{version}/_test/test.rbs" \
  | python3 -c "import sys,json,base64; print(base64.b64decode(json.load(sys.stdin)['content']).decode())"
```

**ジェネリクスの有無が実装に大きく影響する。** 型パラメータを持つモジュールを
`include`/`extend` する RBS を生成する際は、具体的な型引数を渡す必要がある。

```rbs
# 型引数なしの場合（シンプル）
extend SomeGem::ClassMethods

# 型引数ありの場合（Generic 定義がある場合）
extend SomeGem::ClassMethods[ModelName, ModelName::ActiveRecord_Relation, Integer]
```

`_test/test.rbs` がある場合は必ず確認する。**これが生成すべき RBS の正解パターン**。

### 1-3. 既存の orthoses 実装を参照

類似の実装を参考にする際は以下を確認する。

**コード取得は `gh` CLI を優先する。`WebFetch` は `gh` で取得できない場合のみ使う。**

```bash
# リポジトリのファイル一覧
gh api "repos/{owner}/{repo}/contents/{path}" \
  | python3 -c "import sys,json; [print(f['path'], f['type']) for f in json.load(sys.stdin)]"

# ファイル内容の取得
gh api "repos/{owner}/{repo}/contents/{path}" \
  | python3 -c "import sys,json,base64; print(base64.b64decode(json.load(sys.stdin)['content']).decode())"

# バージョン一覧（最新バージョンの固定に使う）
gh api "repos/{owner}/{repo}/releases" \
  | python3 -c "import sys,json; [print(r['tag_name']) for r in json.load(sys.stdin)[:5]]"
```

参照実装の取得例:

```bash
# orthoses-audited のミドルウェア本体
gh api "repos/sanfrecce-osaka/orthoses-audited/contents/lib/orthoses/audited.rb" \
  | python3 -c "import sys,json,base64; print(base64.b64decode(json.load(sys.stdin)['content']).decode())"

# spec
gh api "repos/sanfrecce-osaka/orthoses-audited/contents/spec/orthoses/audited_spec.rb" \
  | python3 -c "import sys,json,base64; print(base64.b64decode(json.load(sys.stdin)['content']).decode())"
```

- `https://github.com/sanfrecce-osaka/orthoses-audited`（ActiveRecord 拡張の典型例）
- 同リポジトリ内の既存実装（あれば）

---

## Step 2: 計画

調査結果をもとに `plan.md` を作成する。以下を含める。

### 2-1. 変更ファイル一覧

| ファイル | 変更種別 | 概要 |
|---|---|---|
| `lib/orthoses/{gem_name}.rb` | 変更 | `module` → `class` に変更し、ミドルウェア実装 |
| `spec/orthoses/{gem_name}_spec.rb` | 変更 | テスト実装 |
| `spec/spec_helper.rb` | 変更 | require の追加 |
| `sig/orthoses/{gem_name}.rbs` | 変更 | ミドルウェアクラスの型定義 |
| `Gemfile` | 変更（必要なら） | テスト用依存の追加 |

### 2-2. store への追記内容

各 `capture` ごとに何を `store` に追記するかを具体的に書く。
型引数の組み立て方（型パラメータの変数名と実際の値）も明記する。

### 2-3. テスト設計

`describe/context/it` のアウトラインをここに書く。
→ 詳細は「テスト実装パターン」セクションを参照。

---

## Step 3: 実装

### 3-1. ミドルウェアの骨格

```ruby
# frozen_string_literal: true

module Orthoses
  class GemName  # gem に合わせてクラス名を変更
    def initialize(loader)
      @loader = loader
    end

    def call
      tracer = CallTracer::Lazy.new
      store = tracer.trace('SomeGem::Module#macro_method') do
        @loader.call
      end

      tracer.captures.each do |capture|
        base_name = Utils.module_name(capture.method.receiver) or next

        # store への追記（調査・計画に基づいて実装）
      end

      store
    end
  end
end
```

### 3-2. CallTracer パターンの要点

```ruby
tracer = CallTracer::Lazy.new

# トレース対象は "ClassName#method_name" 形式
store = tracer.trace('Ancestry::HasAncestry#has_ancestry') do
  @loader.call
end

tracer.captures.each do |capture|
  # capture.method.receiver  → マクロを呼んだオブジェクト（モデルクラス）
  # capture.argument         → パラメータ名 → 値 の Hash
  #   例: has_ancestry(options = {}) の場合は capture.argument[:options]
  #   パラメータ名はメソッドシグネチャの変数名に依存するため、対象 gem のソースで確認する
  base_name = Utils.module_name(capture.method.receiver) or next
  options   = capture.argument[:options] || {}
end
```

### 3-3. store API

```ruby
# シグネチャを 1 行追記
store['ModelName'] << 'extend SomeGem::ClassMethods'

# 型引数ありの場合
rel = "#{base_name}::ActiveRecord_Relation"
store[base_name] << "include SomeGem::InstanceMethods[#{base_name}, #{rel}, Integer]"

# ネストクラスへの追記
store["#{base_name}::ActiveRecord_Relation"] << "include SomeGem::ClassMethods[#{base_name}, #{rel}, Integer]"

# 重複防止（複数モデルが同じマクロを使う場合）
sig = 'extend SomeGem::HasMacro'
store['ActiveRecord::Base'] << sig unless store['ActiveRecord::Base'].body.include?(sig)

# attr_accessor
store[base_name] << 'attr_accessor my_column: String?'
```

### 3-4. よくあるオプション対応パターン

```ruby
# オプションを取得してデフォルト値を適用
format        = options[:ancestry_format] || ::TargetGem.default_format
column_name   = (options[:column_name] || :default_column).to_s
cache_enabled = options[:cache] || false

# Boolean または文字列オプションのカラム名解決
if cache_enabled && cache_enabled != :virtual
  col = cache_enabled == true ? 'default_cache_column' : cache_enabled.to_s
  store[base_name] << "attr_accessor #{col}: Integer"
end
```

---

## テスト実装パターン

### 原則

- **DB 接続不要**：テストは `Orthoses::Store` + `CallTracer` の型生成レベルで動作する。SQL は発生しない。
- **`rails/railtie` は不要**：`activerecord` gem は `require 'active_record'` 時に `ActiveSupport.run_load_hooks(:active_record, Base)` を自動実行するため、`on_load(:active_record)` フックは発火される。`require 'rails/railtie'` を書くと Gemfile に `railties` がない場合に `LoadError` になる。
- **テストごとに別クラス名を使う**：同じクラスを再 open すると capture が重複する可能性がある。
- **アサーションは `to_rbs` の文字列比較**：`store['ClassName'].to_rbs` を `include` または `eq` で検証する。

### spec_helper.rb のテンプレート

```ruby
# frozen_string_literal: true

require 'active_record'
require 'target_gem'
require 'orthoses'
require 'orthoses/gem_name'

RSpec.configure do |config|
  config.example_status_persistence_file_path = '.rspec_status'
  config.disable_monkey_patching!
  config.expect_with :rspec do |c|
    c.syntax = :expect
  end
end
```

### テストの構造テンプレート

```ruby
RSpec.describe Orthoses::GemName do
  def build_store(&block)
    Orthoses::Builder.new do
      use Orthoses::GemName
      run block
    end.call
  end

  context 'デフォルトオプション' do
    let(:store) do
      build_store do
        class DefaultModel < ActiveRecord::Base
          has_macro  # 対象 gem のマクロ
        end
      end
    end

    it 'ActiveRecord::Base に HasMacro が extend される' do
      expect(store['ActiveRecord::Base'].to_rbs).to include('extend SomeGem::HasMacro')
    end

    it 'モデルに InstanceMethods が型引数付きで include される' do
      rbs = store['DefaultModel'].to_rbs
      expect(rbs).to include('include SomeGem::InstanceMethods[DefaultModel, DefaultModel::ActiveRecord_Relation, Integer]')
    end
  end
end
```

### アサーションの書き方

```ruby
# include で部分一致（推奨：行の順序に依存しない）
expect(store['Model'].to_rbs).to include('extend SomeGem::ClassMethods[Model, Model::ActiveRecord_Relation, Integer]')

# not_to include で「含まれないこと」を検証
expect(store['Model'].to_rbs).not_to include('SomeGem::MaterializedPathPg')

# 複数モデルで重複しないことを検証
expect(store['ActiveRecord::Base'].to_rbs.scan('extend SomeGem::HasMacro').length).to eq(1)
```

---

## sig/ の更新

ミドルウェアクラス自体の RBS を更新する。
`_Loader` インターフェース、インスタンス変数のアノテーション、`Store` 戻り値型を含めた形が正しいパターン。

```rbs
module Orthoses
  class GemName
    interface _Loader
      def call: () -> Store
    end

    VERSION: String

    @loader: _Loader

    def initialize: (_Loader loader) -> void
    def call: () -> Store
  end
end
```

ミドルウェアがキーワード引数（`audit_class:` のような設定値）を受け取る場合は `initialize` に追加する：

```rbs
@some_option: String

def initialize: (_Loader loader, ?some_option: String) -> void
```

`VERSION` は `lib/orthoses/{gem_name}/version.rb` に定義されている場合、
`sig/orthoses/{gem_name}/version.rbs` に分けることが多い。その場合は `VERSION: String` を除く。

---

## トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| `captures` が空 | トレース対象のメソッド名が間違っている | `capture.method.receiver` をデバッグ出力で確認 |
| RBS 検証エラー（型引数） | gem_rbs_collection の定義がジェネリクス | `_test/test.rbs` を確認し型引数を追加 |
| `capture.method.arguments` が undefined | `Method` オブジェクトに `arguments` メソッドは存在しない | `capture.argument[:パラメータ名]` を使う（パラメータ名は gem のソースで確認） |
| `LoadError: cannot load such file -- rails/railtie` | Gemfile に `railties` がない | `require 'rails/railtie'` を削除する（`activerecord` が自動的に load hooks を発火する） |
| `NoMethodError: undefined method 'application_name='` | orthoses 1.x に `Orthoses::Utils.application_name=` は存在しない | `Orthoses::Builder.new { use ...; run block }.call` を使う |
| `NoMethodError: undefined method 'build' for Orthoses` | orthoses 1.x に `Orthoses.build` は存在しない | `Orthoses::Builder.new { use ...; run block }.call` を使う |
| テストで `has_macro` が未定義 | 対象 gem の require 漏れ | spec_helper.rb に `require 'target_gem'` と `require 'orthoses'` を追加 |
| 複数テストで capture が混入 | 同じクラス名を再 open している | テストごとに別クラス名を使う |
