---
name: sigusa-gem-rbs-collection-gem-version-update
description: >
  gem_rbs_collection において gem の新しいメジャー・マイナーバージョンに対応する RBS 型定義を追加・更新するためのスキル。
  引数に `gem名/バージョン` を受け取り (例: ancestry/5.1, sidekiq/7.0)、ソースコードの差分を調査して型定義を更新する。
  ユーザーが「RBS を更新して」「新バージョンの型を追加して」「gem の型定義を更新したい」と言った場合に使用すること。
  gem_rbs_collection リポジトリ内での作業を想定している。
---

# RBS バージョンアップデートスキル

## 概要

gem の新しいメジャー・マイナーバージョンがリリースされた際に、`gem_rbs_collection` の型定義を更新する。

コマンドの引数: `gem名/バージョン` (例: `ancestry/5.1`)

---

## Step 1 — 新バージョンのディレクトリ作成

1. `gems/{gem名}/` 配下を確認し、現在 git で管理されている最新バージョンのディレクトリを特定する。
   ```bash
   ls gems/{gem名}/
   ```

2. 最新バージョンのディレクトリ内の **git 管理下にあるファイル** を新バージョンのディレクトリへコピーする。
   ```bash
   git ls-files gems/{gem名}/{最新バージョン}/ | while read f; do
     dest="gems/{gem名}/{新バージョン}/${f#gems/{gem名}/{最新バージョン}/}"
     mkdir -p "$(dirname "$dest")"
     cp "$f" "$dest"
   done
   ```

3. `gems/{gem名}/{新バージョン}/_test/metadata.yaml` を確認し、gem バージョンの記載がある場合のみ新バージョンに合わせて更新する。
   (記載がない場合はスキップする)

---

## ⚠️ チェックポイント: Step 1 完了 — コミット確認 (必須)

**Step 2 に進む前に、必ずユーザーへ以下の質問を表示すること。**
この確認を省略・スキップしてはならない。

> Step 1 が完了しました。コミットしますか？
> （コミットする場合はメッセージ案を作成します。手動でコミットする場合はそのままお知らせください）

コミットする場合のメッセージ形式:
```
feat({gem名}): Add types for v{新バージョン}
Copied from {旧バージョン}
```
例: `feat(ancestry): Add types for v5.1` / `Copied from 5.0`

ユーザーの返答を受け取ってから Step 2 へ進む。

---

## Step 2 — gem のソースファイル一覧を作成

ブランチ名とタイムスタンプを取得し、調査ファイルの保存先を決定する。
```bash
BRANCH=$(git branch --show-current)
TIMESTAMP=$(date +%Y%m%d%H%M%S)
WORK_DIR="tmp/${BRANCH}_${TIMESTAMP}"
echo $WORK_DIR
# => tmp/add-{gem}-{version}_20240430120000 など
```

保存先: `tmp/{ブランチ名}_{タイムスタンプ}/`（例: `tmp/add-ancestry-5-1_20240430120000/`）

### gem ソースの入手方法

**A. `_src` サブモジュールが存在する場合**
```bash
ls gems/{gem名}/{バージョン}/_src/lib/
```
`_src/lib/` 配下の `.rb` ファイルを使用する。

**B. サブモジュールがない場合**

まず rubygems.org API でリポジトリの `{owner}/{repo}` を特定する:
```bash
curl -s https://rubygems.org/api/v1/gems/{gem名}.json \
  | ruby -rjson -e "puts JSON.parse(STDIN.read)['source_code_uri']"
# => https://github.com/{owner}/{repo}
```

次に **旧・新それぞれの最新パッチバージョンのタグを確定する**。
これ以降のステップで使うタグはすべてここで確定した値を使うこと:
```bash
# 旧バージョンの最新パッチタグ
gh release list --repo {owner}/{repo} --limit 100 --json tagName \
  --jq '[.[].tagName | select(startswith("v{旧メジャー.マイナー}."))] | sort | last'
# => v{旧ver}.X

# 新バージョンの最新パッチタグ
gh release list --repo {owner}/{repo} --limit 100 --json tagName \
  --jq '[.[].tagName | select(startswith("v{新メジャー.マイナー}."))] | sort | last'
# => v{新ver}.X
```
パッチバージョンが存在しない場合は `v{メジャー.マイナー}` のまま使用する。

次に `gh api` で `lib/` 配下のファイル一覧を取得する (上で確定した新バージョンのタグを使用):
```bash
gh api "repos/{owner}/{repo}/git/trees/{新バージョンのタグ}?recursive=1" \
  --jq '[.tree[] | select(.path | startswith("lib/")) | .path]'
```

`gh api` が失敗する場合のみ `WebFetch` にフォールバックする。
URL パターン例: `https://github.com/{owner}/{repo}/tree/{新バージョンのタグ}/lib`

### files.md の作成

`tmp/{ブランチ名}_{タイムスタンプ}/files.md` を作成し、`lib/` 配下の全 `.rb` ファイルパス (lib 配下の相対パス) を列挙する。

```markdown
# {gem名} {旧バージョン} → {新バージョン} 調査対象ファイル

- lib/foo.rb
- lib/foo/bar.rb
- lib/foo/baz.rb
```

---

## Step 3 — ファイルごとの差分調査・実装

> **⚠️ 重要: 必ず1ファイルずつ直列に処理すること。**
> `files.md` の先頭のファイルから順に 3-1 → 3-2 → 3-3 → 3-4 を完結させ、
> コミット確認が完了してから次のファイルの 3-1 に進む。
> 複数ファイルを同時並行で処理してはならない。
> 1ファイルへの深い集中が型の精度を高める。

### 3-1. 差分調査 (diff.md の作成)

ファイルパス `lib/foo/bar.rb` の場合、`tmp/{ブランチ名}_{タイムスタンプ}/{gem名}/foo/bar/diff.md` を作成する。
(lib プレフィックスと拡張子を除いたディレクトリ構造を維持する)

**ソースコードの取得:**
- `_src` サブモジュールがある場合: `git diff` や直接ファイルを比較する
- サブモジュールがない場合: `gh api` でファイル内容を取得して比較する (タグは Step 2 で確定済み)
  ```bash
  # 旧バージョン (Step 2 で確定した最新パッチのタグを使用)
  gh api "repos/{owner}/{repo}/contents/{path}?ref={旧バージョンのタグ}" \
    -H "Accept: application/vnd.github.raw"
  # 新バージョン (Step 2 で確定した最新パッチのタグを使用)
  gh api "repos/{owner}/{repo}/contents/{path}?ref={新バージョンのタグ}" \
    -H "Accept: application/vnd.github.raw"
  ```
  - `gh api` が失敗する場合のみ `WebFetch` にフォールバックする:
    - 例: `https://raw.githubusercontent.com/{owner}/{repo}/{旧バージョンのタグ}/lib/foo.rb`
    - WebFetch のプロンプトは必ず「Show me every line verbatim. Do not summarize.」と指定する

**調査時に確認すべき観点:**

1. **public / private の境界** — ソースの `private` キーワードより前か後かを確認する。
   RBS の `private` セクションに配置するメソッドを正確に判断すること。

2. **引数に許容される値の精査** — 引数として受け取れる値をすべて列挙した後、
   - その値を渡したとき例外を raise する実装になっていないか確認する
   - 例外が raise される値は型に含めない (ユーザーが実際に使える値のみ型にする)
   - **注意**: `case` 文の各ブランチを必ず確認すること。先に確認したブランチが valid でも、
     後のブランチが例外 raise の場合がある（例: `:rootify` は OK でも `:restrict` は raise）

3. **リテラル型の検討** — メソッドが特定の文字列・シンボルのみ受け付ける場合、
   `String` や `Symbol` ではなくリテラル型 (例: `'[0-9]+'`, `:rootify`) を使う。
   これは `gems/{gem名}/CLAUDE.md` の規約でも求められている。

4. **リテラルと包含型の併記** — リテラルに加えて任意の値も受け付ける場合（例: 既知の値と
   ユーザー定義の値の両方を受け入れる引数）は、ドキュメンテーションの観点からリテラルと
   包含する型を併記する。包含する型のみを書くと、どんな値が典型的かが伝わらない。
   - bad: `Symbol`
   - good: `:virtual | Symbol`

**diff.md の記載内容:**
- 調査対象ファイルの概要
- 変更箇所 (追加・削除・変更されたメソッド、クラス、モジュール)
- 各メソッドの public / private 区分
- RBS への影響の有無と理由

### 3-2. テストケース調査 (test_case.md の作成)

差分調査の結果、**ユーザーにとっての public API に変更があった場合のみ** `test_case.md` を作成する。
保存先: diff.md と同じディレクトリ (`tmp/{ブランチ名}_{タイムスタンプ}/{gem名}/foo/bar/test_case.md`)

**確認観点:**
- 新しいメソッドの追加
- メソッドシグネチャの変更 (引数・戻り値)
- メソッドの削除
- 定数や型の変更

**注意:** `_` が prefix のメソッドは private API のためテスト対象外。

**test_case.md の記載内容:**
- 追加・変更すべき `_test/test.rb` のテストコード案
- 追加・変更すべき `_test/test.rbs` の型宣言案

### 3-3. 実装

> **重要**: diff.md と test_case.md の作成は省略しないこと。
> 調査結果をファイルに残すことで、レビュアーが変更の根拠を確認できる。
> 何らかの理由でサブエージェントが途中から引き継ぐ場合も、必ずこのステップから再開すること。

`diff.md` と `test_case.md` の内容を元に、以下を更新する:

1. **RBS ファイルの更新** (`gems/{gem名}/{新バージョン}/*.rbs` および `gems/{gem名}/{新バージョン}/**/*.rbs`)
   - 追加・変更・削除された public API を反映する
   - `gems/{gem名}/CLAUDE.md` があれば必ずその規約に従う

2. **テストファイルの更新** (`gems/{gem名}/{新バージョン}/_test/test.rb`, `_test/test.rbs`)
   - public API の変更があった場合のみ更新する

### 3-4. テスト実行とコミット確認

**Step 3-3 で RBS ファイルもテストファイルも変更しなかった場合、テスト実行はスキップしてコミット確認へ進む。**

変更があった場合のみ以下を実行する:

```bash
bin/test gems/{gem名}/{新バージョン}
```

エラーが出た場合は RBS ファイルを修正して再度テストする。
修正を行った場合は、その内容を diff.md と同じディレクトリ (`tmp/{ブランチ名}_{タイムスタンプ}/{gem名}/foo/bar/fixes.md`) に保存する。

**fixes.md の記載形式:**
```markdown
### エラー内容
（テスト出力のエラーメッセージ）

### 原因
（なぜエラーが起きたか）

### 修正内容
（RBS/テストファイルに何をどう変更したか）
```

テスト実行の有無にかかわらず、**このファイルの作業についてコミットするか確認する**。
ユーザーの返答を受け取ってから次のファイルの 3-1 へ進む。

コミットする場合のメッセージ形式:
```
feat({gem名}): Update types for v{新バージョン} ({ファイルパス})
```
例: `feat(ancestry): Update types for v5.1 (lib/ancestry/base.rb)`

全ファイルの実装が完了したら最後にもう一度テストを実行して全体が通ることを確認する。

---

## スタイル規約

gem ディレクトリの `CLAUDE.md` に規約が記載されている場合は必ずそれに従うこと。
`gems/{gem名}/CLAUDE.md` が存在するか確認し、存在すれば読み込む。

一般的な規約 (CLAUDE.md がない場合のデフォルト):
- 詳細な型を書く
- Hash は Record type をなるべく使う
- 例外を raise している分岐は nil を返さない
- リテラル型を活用する (`'foo'`, `:bar`)
- `_` prefix のメソッドは private API のためテスト対象外

### 戻り値の型選択

**`void` を選ぶ基準**: メソッドの主目的が副作用（DB 更新、ファイル書き込み等）である場合は、
実装が `update_all` など Integer を返す式で終わっていても `void` を選ぶ。
メソッド名に `!` がついている、同目的の既存メソッドが `void` である、
戻り値を実際のユースケースで使わない — こうした要素が複数重なれば `void` が適切。

**nullable (`T?`) を選ぶ基準**: `nil` が返る可能性がある場合のみ `T?` にする。
実装を見て「`nil` が返るパス」を必ず確認すること。
呼び出し元でその戻り値が特定の文脈でしか使われず、その文脈では `nil` にならないことが
明らかな場合は `T`（non-nullable）を選ぶ。
例: `generate_ancestry(path_ids)` は技術的に `String?` を返せるが、
`path_ids` は常に self の id を含むため `nil` にならない → 引数として `String` で受ける。

### テストコードの型検証

`_test/test.rb` では **`#: Type` のインライン型アノテーションを使わない**。
型チェッカーに「信じて」と指示するだけで、実際の型を検証していないため信頼性を損なう。
戻り値を実際に使うコードを書くことで型を証明する:

| 期待する型 | パターン |
|---|---|
| `String` | `method_call.upcase` |
| `String?` | `method_call&.upcase` |
| `Integer` | `method_call.digits` |
| `Array[Integer]` | `method_call.map { \|i\| i + 1 }` |
| `bool` | `method_call`（そのまま呼び出すだけ。`!` は nil にも使えるため不可）|
| `void` | `method_call`（戻り値を使わない）|

例外: 空のコレクションリテラル `{} #: Hash[K, V]` は型推論のために必要なため許容。

---

## 調査ファイルの保存構造 (参考)

```
tmp/{ブランチ名}_{タイムスタンプ}/          # 例: tmp/add-ancestry-5-1_20240430120000/
├── files.md                          # 調査対象ファイル一覧
└── {gem名}/
    ├── diff.md                       # lib/{gem名}.rb の差分 (存在する場合)
    ├── test_case.md                  # テストケース (public API 変更時のみ)
    ├── fixes.md                      # テスト失敗時の修正記録 (失敗した場合のみ)
    ├── foo/
    │   ├── diff.md                   # lib/{gem名}/foo.rb の差分
    │   ├── test_case.md              # テストケース (public API 変更時のみ)
    │   └── fixes.md                  # テスト失敗時の修正記録 (失敗した場合のみ)
    └── bar/
        └── diff.md
```
