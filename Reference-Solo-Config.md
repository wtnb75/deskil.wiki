<!-- solo:managed -->
# 設定ファイル `.solo/config.toml`

`init` スキルが書きます。[solo](https://github.com/wtnb75/deskil/wiki/Usage-Solo) の設定はすべてここにあります。

## エディタの補完

`deskil solo schema` は設定の JSON Schema を出力します。Taplo（VS Code の Even Better TOML）がキーを補完し、未知のキー、型の誤り、範囲外の値を警告します。使っている `deskil` の版で設定の隣に書き出し、1 行目で指定します。

```
deskil solo schema > .solo/config.schema.json
```

```toml
#:schema config.schema.json
```

`deskil` を更新したら再実行してください。schema が確かめるのは構造だけで、残りは `deskil solo lint` が検査します。（このリポジトリは出力を `shared/flow/solo.schema.json` として commit し、`.taplo.toml` で割り当てています。）

## 基本の表

| 表 | キー |
|---|---|
| `[project]` | `backlog_dir`（既定 `docs/backlog`）、`id_prefix`（大文字、既定 `B`） |
| `[docs]` | `language`（文書と項目のひな形の言語、既定 `ja`） |
| `[env]` | `image`（コマンドを実行するコンテナ）か `prefix`（各コマンドの前に置く語）のどちらか |
| `[commands]` | `build`、`test`、`lint`。シェルコマンドの文字列か `{ run = "...", image = "..." }` |
| `[wiki]` | `remote`（wiki の git アドレス。origin の `.wiki.git` でない場合） |

## `[loop]`

[無人ループ](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Loop) と `merge` の制限と動作です。

| キー | 既定 | 内容 |
|---|---|---|
| `max_items` | 10 | 1 回の run で実装する項目の上限（1〜100） |
| `max_open_prs` | 3 | open な実装 PR がこの数で停止（1〜100） |
| `max_consecutive_failures` | 3 | 連続失敗で停止（1〜100） |
| `min_remaining_5h` | 20 | 5 時間枠の残り（%）がこれ未満で停止 |
| `min_remaining_weekly` | 20 | 週の枠の残り（%）がこれ未満で停止 |
| `max_cost_usd` | なし | run の推定費用（米ドル）の上限 |
| `merge` | `auto` | `auto` は条件を満たせば merge、`never` は確認だけで人に任せる |
| `merge_method` | `squash` | `squash`、`merge`、`rebase` |
| `require_ci` | `auto` | `auto`、`always`、`never` |
| `allow_workflow_changes` | `false` | `.github/workflows` を変える PR の merge を許す |
| `ci_appear_timeout` | 120 | 最初の CI チェックが現れるまでの秒数 |
| `ci_timeout` | 1800 | CI の完了を待つ秒数 |
| `local_check_timeout` | 1800 | merge 前の build / test / lint の各コマンドの秒数 |
| `git_timeout` | 120 | `git` / `gh` の秒数（ネットワークを使う git は 5 倍） |
| `review_min_lines` | 200 | 独立レビューを行う変更行数 |
| `update_wiki` | `false` | ループ終了時に wiki を更新する |
| `state_dir` | 空 | run の記録の置き場所 |

## `[security]`

### `sensitive_paths`

セキュリティレビューが必要な場所の glob（プロジェクトルートからの相対。末尾の `/` はディレクトリ）の一覧です。未設定は空です。

```toml
[security]
sensitive_paths = ["shared/flow/", "plugins/*/hooks/", "plugins/*/skills/", "plugins/*/agents/"]
```

スキルとエージェントは実行の入口です（flow の `run` は持ち主のマシンで動き、`SKILL.md`、プロンプト、エージェント定義は AI の指示と権限を決めます）。一覧に入れないと、それらの `.md` だけの変更は文書の変更とみなされ、セキュリティレビューがかかりません。追跡ファイル（`git ls-files`。未追跡は数えない）に一致しない glob は、`deskil solo lint` が警告し、`deskil solo security-signals` が最後の `run:` / `skip:` 行の前に `note:` で始まる行を出します。打ち間違いで黙って無効にならないためです。`note:` は警告だけで、判定は変えません。このリポジトリの攻撃面は `docs/attack-surface.md` にあります。

### `protected_paths`

`merge` が変更を拒否するパス前置（glob ではない）です。詳しくは [無人ループ](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Loop) を参照してください。

### 警告パターン

セキュリティの判定は、変更で追加された行を、拡張子ごとのパターンで調べます。組み込みの言語は次のとおりです。

- Python（`.py`、`.pyi`）
- TypeScript / JavaScript（`.ts`、`.tsx`、`.js`、`.jsx`、`.mjs`、`.cjs`、`.mts`、`.cts`）
- Go（`.go`）
- Rust（`.rs`）

どの言語でも危険な語（`chmod`、`symlink`、`credential`、URL など）は、未知の拡張子も含め全ファイルに適用します。プロジェクトはパターンを追加できます（組み込みの置き換えはできません）。

```toml
[security.patterns.go]          # 組み込みの言語: 拡張子は既知
strong = ['\bunsafe\.Pointer\b'] # 正規表現: 常に signal
weak = ['\bos\.Chdir\b']         # loop モードか、他と重なったときに signal

[security.patterns.java]        # 組み込みでない言語は拡張子が必要
extensions = [".java"]
strong = ['getRuntime\(\)\.exec']
```

`javascript` は `typescript` の別名です。不正な正規表現や形の誤りは `deskil solo lint` がエラーにします。

## モジュール

複数のディレクトリ（モジュール）があるリポジトリでは、項目がどのモジュールのものかを指定でき、モジュールごとに test / lint と sensitive paths を持てます。

```toml
[modules.api]
path = "services/api"                  # プロジェクトルートからの相対（`..` は不可）
test = "go test ./..."                 # 任意。文字列か { run = "...", image = "..." }
lint = "golangci-lint run"             # 任意
sensitive_paths = ["auth/"]            # 任意。`path` からの相対の glob

[modules.web]
path = "web"
test = "pnpm test"
```

項目の front matter では 1 行で指定します。

```toml
modules = ["api", "web"]
```

- `modules` は宣言した名前だけです。ほかの名前や、名前の配列でない値は `deskil solo lint` が報告します。項目は複数のモジュールに属せます。`modules` のない項目と `[modules]` のない設定は、トップレベルの `[commands]` と `[security]` で今までどおり動きます。`backlog_dir`、優先度と `depends` の順序は 1 つで、ループの上限はリポジトリ全体で数えます。
- `list`、`browse`、`board`、`stats`、`loop next` は `--module <name>` を受けます。複数モジュールの項目はそれぞれに表示されます。`board --module` も `depends` は全項目から読みます。
- `list --avoid-open-modules` は、open な実装 PR の項目のモジュールに属する項目を隠します（その項目の全モジュールが対象。モジュールのない項目は隠さず、PR の項目にモジュールがなければ何も隠しません）。`loop next` は常に同じ規則を使い、`impl` は `list --origin --status ready --unblocked --avoid-open-modules` で選びます。候補がなければ何も選びません（`loop next` は `no-ready` で停止、`impl` は項目を提示しない）。
- `list --origin` と `show --origin <ID>` は `git fetch origin` して origin のデフォルトブランチの項目を読むので、古い checkout が merge 済みの項目を提示しません。未 commit のバックログの変更（新規項目を含む）は重ねます（origin で `done` / `dropped` の項目には重ねません）。手元で commit しただけの変更は読みません。checkout は変えません。`list --origin` は open な実装 PR のある項目を隠し、`show --origin` はその PR の URL を表示します。`fetch` か `gh` が失敗すると、手元の項目を表示せずにエラーで止まります。
- `deskil solo run <test|lint> [--item ID]` は、項目の各モジュールについて、宣言されたコマンドをそのモジュールの `path` で実行します（image があればコンテナで `-w /work/<path>`）。宣言のないモジュールとモジュールのない項目は、トップレベルの `[commands]` をプロジェクトルートで 1 回使います。最初の失敗で止まります。`--item` がなければ、checkout 中の `solo/<ID>[-N]` ブランチの項目です。`build` は常にトップレベルです。
- `deskil solo security-signals [--item ID]` は、項目のモジュールの `sensitive_paths` を `[security] sensitive_paths` と合わせて数えます。

## カテゴリ

項目は、絞り込みと集計のためのカテゴリを 1 つ持てます。

```toml
[categories]
names = ["security", "performance", "feature", "bugfix", "refactor", "docs"]   # 既定の一覧
```

```toml
category = "security"                  # 項目の front matter
```

- `category` は `[categories] names`（表がなければ上の既定）の名前だけです。ほかの値は `deskil solo lint` が報告します。`category` のない項目は「未分類」で、エラーではありません。
- `list`、`browse`、`board`、`stats` は `--category <name>` を受けます。1 件でもカテゴリがあると、`stats` はカテゴリごと（と `uncategorized`）の表を足すので、行の合計は項目数になります。
- `deskil solo new --category <name>` と `deskil solo set <ID> category <name>` も名前を検査します。`set <ID> category ""` で外します。`idea`、`full-review`、`design-review`、`triage` は新しい項目にカテゴリを付けます。
- `deskil solo loop start --category <name>` は run に記録し、`loop next` はそのカテゴリの ready だけを選びます。未宣言の名前は拒否します。

## スキルの上書き

プラグインをコピーせずに、solo のスキルの 1 ステートを追加・変更できます。上書きしない部分は、プラグインの更新に追従します。これは [flow](https://github.com/wtnb75/deskil/wiki/Usage-Flow) の定義への上書きです。

```toml
[skills.impl.review]
prompt_append = "Also check the migration scripts."   # プラグインの文面の末尾に追加
max_visits = 3                                        # 上限の変更（1〜100）

[skills.impl.plan]
prompt = "..."                                        # 文面全体の置き換え
prompt_base_sha256 = "<置き換えた文面の SHA-256>"
```

- キーは `prompt_append`、`prompt`、`prompt_base_sha256`、`max_visits` だけです。`prompt` と `prompt_append` は併用できません。`prompt` には `prompt_base_sha256`（プラグインの文面の UTF-8、末尾の改行を除く SHA-256）が必要です。プラグインの文面が変わって一致しなくなると、`deskil solo lint` がエラー（新しい値付き）にし、flow の開始時に警告します。置き換えた文面は使われ続けます。
- 上書きできないもの: `run` か `delegate` のあるステートの `prompt` / `prompt_append`。`max_visits` は既にある上限の変更だけです（追加も削除もできず、`on_exceed` は変わりません）。`[security]` の検査はここから変えられません。`include` 由来のステートは上書きできません。
- `deskil solo lint` は未知のスキル、ステート、キーと範囲外の値を報告します。`deskil flow lint` と `dry-run` は上書き適用後の定義を検査します。未知のスキルやステート、古い `prompt_base_sha256` は、solo プラグインの定義（`$CLAUDE_PLUGIN_ROOT`、プロジェクトの `plugins/solo`、`deskil` の実行元の checkout、Claude のプラグインキャッシュ、どれもなければ `deskil` 同梱のコピー）と照合します。同梱版は、エージェントが動かすプラグインと版が違うことがあります（opencode など）。使えない上書きは flow をエラーで止めます。
- flow エンジン（`flow.py`）は solo を知りません。`deskil.py` が solo のスキルの定義を読むときに上書きを適用します。
