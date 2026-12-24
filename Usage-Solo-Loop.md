<!-- solo:managed -->
# 無人ループ

`/solo:loop` は、ready の項目を優先度順に 1 つずつ処理します。項目ごとに `impl` の flow を `loop` モードでサブエージェントに実行させ（項目ごとに別の run なので会話が膨らみません）、その後 `deskil solo merge` を実行します。誰にも質問しません。

## 停止条件

次のときに停止し、merge した項目と失敗した項目を報告します。

- 実装できる ready の項目がない（open な `solo/<ID>` PR がある項目と、この run で試した項目は飛ばす）
- `loop.max_items` 件を処理した（最大 100）
- `loop start` に指定した期限（`max_minutes=N` または `until=HH:MM`）を過ぎた
- 実装 PR が `loop.max_open_prs` 件 open（以前の残りも数える）
- `loop.max_consecutive_failures` 件続けて失敗した
- 利用枠が少ない（残りが `loop.min_remaining_5h` または `loop.min_remaining_weekly` パーセント未満）、または `gh` か `git` が失敗した
- `loop.max_cost_usd`（米ドル。既定は未設定で無制限）に達した。`loop start` 以降のセッションの推定費用の増加分で判定する

## 上書きと期限

```
loop start max_items=3 min_remaining_5h=10
loop start max_minutes=60
loop start until=17:00
```

- 数値の `[loop]` の値（`max_items`、`max_open_prs`、`max_consecutive_failures`、`min_remaining_5h`、`min_remaining_weekly`、`ci_appear_timeout`、`ci_timeout`、`local_check_timeout`、`git_timeout`、`review_min_lines`）は、その run だけ上書きできます。run の記録に残り、`loop next` と `merge` が使い、`loop report` が表示します。ほかのキーは拒否します。
- `max_minutes`（開始から 1〜10080 分）と `until`（ローカル時刻 `HH:MM`。過ぎた時刻や現在時刻は翌日）は引数だけで、`[loop]` のキーではありません。両方あれば早いほうです。`loop start` は期限を日付付きで表示します。期限以降の `loop next` は `stop deadline: ...` を返しますが、実行中の項目は最後まで（CI、merge、wiki 更新）終えるので、終了は後になることがあります。`/solo:loop` では言葉で指定してもかまいません（「1 時間で止めて」「17:00 で止めて」）。
- 作業ツリーに未 commit の変更があると `loop start` は始まりません。

## 費用の上限

`loop.max_cost_usd` は、項目を始める前に `loop next` だけが確認します（実装の途中では止めないので、PR が中途半端に残りません）。

- 費用は Claude Code がセッションに持つ推定値（`session.measure` の `cost.usd`、定価）で、`solo` の mod が利用枠と一緒に保存します。推定であって請求額ではありません。サブスクリプションの枠内では課金されませんが、推定値は増えます。
- `loop start` がその時点の合計を記録し、差分を上限と比べます。
- Claude Code では、保存した費用の `session_id` がループのセッションの `CLAUDE_CODE_SESSION_ID` と一致するときだけ使います。
- 保存がない（mod がない、費用の台帳がない）、30 分より古い、別のセッションのもの、`CLAUDE_CODE_SESSION_ID` か保存した `session_id` がない（mod の更新前のファイル）場合は、警告して他の条件で動きます。
- ファイルは共有なので、2 つのセッションが mod を同時に動かすと最後に書いたほうのものになり、上限が効いたり効かなかったりします（他のセッションの費用を読むことはありません）。
- opencode では `opencode.db` から費用を、API から利用枠を読みます（[opencode で使う](https://github.com/wtnb75/deskil/wiki/Usage-OpenCode)）。

## 独立レビュー

実装と merge の間で、変更を書いていないサブエージェントの独立レビューを行うことがあります（`impl` の中の自己レビューは別に残ります）。`deskil solo security-signals` が `run` のとき、または変更行が `loop.review_min_lines`（既定 200、バックログのファイルは数えない。`loop start` でも指定可）以上のときに走り、それ以外はそのまま merge に進みます。

レビュアーに渡すのは diff と受け入れ条件だけで、正しさ、安全性、テスト不足、互換性、影響範囲、各受け入れ条件を満たすかを見ます。実装側は指摘ごとに採否を決め、採用分は PR ブランチに新しい commit で直し、却下分は `rejected/<ID>.md` に書きます。

## merge の条件

`deskil solo merge` はすべての条件を自分で確認し、全部満たすときだけ merge します。

- `(manual)` 以外の受け入れ条件がすべて印付き
- PR のブランチで build、test、lint が通る（コマンドはブランチではなく手元の設定のもの。test と lint は `deskil solo run` と同じく項目のモジュールのものを使い、モジュールはデフォルトブランチの項目から読むので PR では変えられない。そこにない項目はモジュールなしとして扱う）
- 衝突がない
- CI が通る

### CI

`loop.require_ci` は `auto`（既定）、`always`、`never` です。

- 必須チェック（branch protection）がある PR は、それだけを待ちます（`gh pr checks --required`）。任意のチェックの失敗では拒否しません。
- 必須チェックがない場合、`auto` はデフォルトブランチの workflow が `pull_request` で動くときに全チェックを待ち、`always` は常に全チェックを待ちます。`never` は必須チェックも含め待ちません。
- 最初のチェックが現れるまで `loop.ci_appear_timeout` 秒（既定 120）、完了まで `loop.ci_timeout` 秒（既定 1800）待ちます。
- status API だけで報告する CI は読みません。

### 時間制限

- merge の build / test / lint の各コマンドは `loop.local_check_timeout` 秒（既定 1800）まで。超えると子プロセスごと終了し、merge を拒否します。モジュールが複数あると test と lint はモジュールごとなので、合計はこの数倍になることがあります。出力は末尾だけ残します。
- loop と merge の `git` / `gh` は端末入力なしで、`loop.git_timeout` 秒（既定 120。`push`、`fetch`、`clone`、`pull`、`ls-remote` は 5 倍）まで。

### 拒否される変更

- `.github/workflows/` か `.github/actions/` を変える PR は、`loop.allow_workflow_changes = true` でないと拒否します。
- 設定のコマンドは入口（`task test`、`make lint`、`npm test`）にすぎず、中身はリポジトリのファイルなので、PR がそのファイルを編集して確認を弱められます。そうしたファイルは `[security] protected_paths` に書いてください（例 `["Taskfile.yml", "pyproject.toml"]`）。一覧のパスを変える PR は `merge` が拒否し、人がレビューして merge します（`loop` はその理由で失敗と記録）。
- `protected_paths` はリポジトリルートからのパス前置で（`./` なし、大文字小文字を区別しない）、`sensitive_paths` と違って glob ではありません（`*` を含むと設定エラー）。既定は空で、デフォルトブランチの設定から読みます。

### 保証しないこと

- これは改ざん防止ではありません。PR は自分のテストコード（`tests/`、`conftest.py`）、pytest の設定、一覧にないファイル（一覧のファイルが呼ぶスクリプトなど）を通して確認を弱められます。
- merge は確認した commit に固定します。
- 人やレビューボットは待ちません。
- 受け入れ条件の印は AI の自己申告（self-reported）です。機械的に確認するのは build、test、lint、CI だけです。
- レビュー必須の branch protection があると merge は失敗し、項目は失敗と記録します。

## merge せずに人に渡す

```
deskil solo merge <ID> --check-only [--run ID]
```

CI の待ちを含めて同じ確認をしますが、merge はしません。成功は `checked: <url>` で、拒否は通常と同じように表示・記録します（`--run` の run、なければ最新）。`--run` を付けると成功も記録し、ID と URL を `merged` ではなく `handed_over` に加え、項目は処理済み（何度確認しても 1 回）になり、連続失敗数は 0 に戻ります。`--run` なしの成功は記録を変えないので、手で PR を確かめるのに使えます。確認中にブランチが変わると拒否します。確認後の push は検出しないので、merge の前に PR をもう一度見てください。

`[loop] merge = "auto"`（既定）は上記のとおり merge します。`merge = "never"` では独立レビューまで同じで、merge の代わりに `deskil solo merge <ID> --check-only --run <ID>` を実行し、PR を open のまま次の項目へ進みます。

- モードは `loop start` で固定します（`deskil solo loop mode` は `merge` か `handoff` を表示）。実行中のループは設定変更の影響を受けません。
- `loop report` は渡した PR を URL 付きで一覧にし、`max_items` もそれを数えます。
- ループは merge しないので、branch protection でレビューを必須にできます。
- 渡した項目に依存する項目は merge されるまでブロックされ、`max_open_prs` が人を待つ PR の数を制限します。

## 失敗した項目

失敗した項目は（変更があれば）draft PR にして理由をコメントし、そのまま残します。項目は `ready` のままなので、止まった PR はデフォルトブランチと衝突しません（open な PR があるので `loop` は再び選びません）。人が PR を merge するか、閉じて項目を `todo` か `dropped` にします。

## 終了時

run の記録は worktree の外（`$SOLO_STATE_DIR`、`[loop] state_dir`、または `<git common dir>/solo/`）に置きます。最後に `deskil solo loop finish` を実行します。項目ブランチ（`solo/<ID>`）にいて作業ツリーがきれいなら `origin/<default branch>` に detach するので（別の checkout がデフォルトブランチを持つ worktree でも動く）、次の `publish` は現在の状態から始まります。merge 済みの項目ブランチは残します。

## 利用枠の取得

利用枠は `solo` プラグインの mod が `session.measure` のたびに保存します（設定不要。mod を持つ Claude Code が必要）。mod が読み込まれない場合は、ステータスラインの入力から取ります。ステータスラインのコマンドを `deskil solo statusline -- <現在のコマンド>` にしてください（`rate_limits` を保存し、入力と出力はそのまま通します）。どちらもないと、ループは警告して上限を無視します。

## 権限と branch protection

flow は git と gh の操作を `deskil solo` 経由で行います（引数は `deskil solo` が検査します）。そのため `init` が案内する権限は `deskil solo:*`、`deskil flow:*`、build / test / lint のコマンド、`Agent` だけで、`git` や `gh` の規則はなく、`gh pr merge` の規則もありません。allow 規則はセキュリティ境界ではないので、デフォルトブランチに branch protection を設定してください（直接 push と force push を禁止。レビュー必須にはしない）。ループはあなたのリポジトリで PR を merge します。
