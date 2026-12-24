<!-- solo:managed -->
# flow の使い方

flow は deskil の基盤です。番号付きの長い手順書の代わりに、手順を `flow.toml` のステートマシンとして書きます。エンジンは、いまのステップ、その注意書き、LLM が報告できる結果だけを出力します。[solo](https://github.com/wtnb75/deskil/wiki/Usage-Solo) はこの上に作られています。

## `deskil` コマンド

flow 定義で動くスキルは `deskil` コマンドを呼びます。マシンごとに 1 回導入します（[uv](https://docs.astral.sh/uv/) が必要）。

```
uv tool install git+https://github.com/wtnb75/deskil   # 導入
uv tool upgrade deskil                                 # 更新
deskil --version
```

スキルは最初に `deskil --version` を確認し、ない場合は導入を案内します。

エンジンは `shared/flow/flow.py`（`deskil flow …`）で、Python 3.11 以上だけで動き、サードパーティのパッケージは要りません。

## スキル

`deskil` プラグインには、定義を扱うスキルがあります。

| スキル | 内容 |
|---|---|
| `flow-author` | 手順から flow 定義を作る・直す |
| `flow-review` | 定義のレビュー、脱線した run の調査 |
| `flow-optimize` | run のトークン使用量から改善案を出す |
| `flow-convert` | 既存のスキルを flow 定義のスキルに変える |
| `flow-export` | flow 定義のスキルを、エンジン不要の通常のスキルに戻す |

## 定義の書き方

`SKILL.md` には短い指示だけを書き、手順は `flow.toml` に書きます。

```toml
schema = 1
start = "run_tests"

[notes]
always = ["Do not modify files outside the project directory."]

[states.run_tests]
prompt = "Run the project's test suite and read the result."

[[states.run_tests.choices]]
label = "pass"
when = "All tests passed"
goto = "report"

[[states.run_tests.choices]]
label = "fail"
when = "One or more tests failed"
goto = "fix"

[states.fix]
prompt = { file = "prompts/fix.md" }
goto = "run_tests"
max_visits = 2
on_exceed = "report_fail"

[states.report]
prompt = "Report that all tests pass."
end = true

[states.report_fail]
prompt = "Report that the tests still fail after two fix attempts, and list the remaining failures."
end = true
```

完全な例は `plugins/feature-a/skills/review-loop/` にあります。

- 遷移は `goto`、`choices`（`label` / `when` / `goto`）、`end = true` のいずれか 1 つです。
- `max_visits` はステートに入れる回数の上限で、超えるときは `on_exceed` に移ります。
- `[args.<name>]` で `start --arg key=value` の引数を宣言し、文面の `{{arg.<name>}}` で参照します。
- `engine = ">=1.4"`（`>=` のみ、ルート定義のトップレベル）で必要なエンジンの版を指定できます。古い `deskil` は `uv tool upgrade deskil` を案内して止まります。指定がなければどの版でも動きます。

`SKILL.md` では `flow.toml` をスキル自身のディレクトリからの相対で指定します。

> Run `deskil flow start <base directory>/flow.toml`, where `<base directory>` is the path after `Base directory for this skill:`.

### gate（人の承認）

`gate = true` のステートは利用者の承認を求めます。先へ進むには `deskil flow next --approval "<回答>"` が必要で、回答と時刻が run の履歴に残ります。エンジンは回答の真偽を確かめられないので、強制ではなく記録です。回答で分岐する場合は `choices` を付けます。終了ステートには書けず、`delegate` と併用できません。

### delegate（サブエージェントへの委譲）

`delegate = "<agent name>"` のステートは、ステップ全文をサブエージェントに渡し、そのエージェントが `next` まで実行して出力を返します。モデルとツールはエージェント定義の側で決めます。終了ステートには書けません。

### run（コマンドの実行）

`run = ["cmd", "arg"]` のステートに入ると、flow がコマンドを実行して終了コードと出力を表示します。分岐を選ぶのは LLM です。

- 引数の配列で、シェルは通りません。パイプは `["sh", "-c", "..."]` と書きます。
- `run` と一緒に使うオプション: `timeout`（秒、既定 300）、`cwd`（定義からの相対、既定は `start` を実行した場所）、`output_lines`（stdout と stderr の末尾の行数、既定 100。全文は run のディレクトリに保存）。
- 引数中の `${DEF_DIR}` は定義ファイルのディレクトリになります。ほかの変数は展開しません。
- **定義（部品と `{ file }` を含む）が `--ref`（既定 `main`）の内容と同じときだけ実行します。** それ以外は表示だけです。marketplace から導入したプラグインのディレクトリは git リポジトリではないため、その flow のコマンドは表示だけになり、アシスタントが自分で実行するよう指示されます。

### include（部品化）

`include = "parts/x.toml"` と `exits = { <部品の終了ステート> = "<この定義のステート>" }` で、ステートを別の定義の内容に置き換えます。部品のステート名は `<include ステート>__<ステート>` になります。パスは定義のディレクトリの中に限り、`..` は使えません。

## 検査する

```
deskil flow new <flow.toml>                       # ひな形を作る（上書きしない）
deskil flow lint <flow.toml>                      # 孤児ステート、行き止まり、不正な参照
deskil flow dry-run <flow.toml> --results a,b,c   # 実行せずにステップを見る
deskil flow test <flow.toml> <scenarios.toml>     # [[scenario]] の期待どおりか
deskil flow graph <flow.toml>                     # 遷移を Mermaid で出力
```

## 実行する

```
deskil flow start <flow.toml>                # run を開始して最初のステップを表示
deskil flow next <run-id> --result <label>   # 結果を報告して次のステップへ
deskil flow status <run-id> --show           # いまのステップをもう一度表示
```

## run の状態の保存先

run の状態は git ルート（リポジトリ外では作業ディレクトリ）の `.flow/runs/` に保存します。`--state-dir` か `FLOW_STATE_DIR` で変えられます。`.solo/config.toml` があるリポジトリでは、solo の状態ディレクトリ（`$SOLO_STATE_DIR`、`[loop] state_dir`、または `<git common dir>/solo`）が既定です。

`next` は run をロックし（`<run id>.lock` の `flock`）、ほかのプロセスが持っていればすぐに失敗します。ロックは macOS と Linux だけで働きます（Windows はロックなし）。

## 以前の `flow.py` 同梱からの移行

以前の版では、各スキルに `flow.py` をコピー（または symlink）してパスで呼んでいました。今は不要です。そうしていた場合は、次の手順で移行します。

1. `deskil` を導入する。
2. コピーした `flow.py` と、同期用のタスクを消す。
3. `SKILL.md` の呼び出し（例 `uv run <path>/flow.py start flow.toml`）を `deskil flow start flow.toml` に置き換え、`allowed-tools: Bash(deskil --version), Bash(deskil flow:*)` を指定する。
4. 本文の最初に導入の確認を置く（`deskil` プラグインの各スキルを参照）。

コマンドの一覧は [flow リファレンス](https://github.com/wtnb75/deskil/wiki/Reference-Flow) にあります。
