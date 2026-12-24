<!-- solo:managed -->
# flow リファレンス

定義の書き方は [flow の使い方](https://github.com/wtnb75/deskil/wiki/Usage-Flow) を参照してください。

## コマンド

```
deskil flow lint <flow.toml> [--format text|json|github]  # 孤児ステート、行き止まり、不正な参照
deskil flow dry-run <flow.toml> [--results a,b,c] [--brief]  # 実行せずにステップを見る
deskil flow test <flow.toml> <scenarios.toml>      # [[scenario]] の name/choices/expect を検査
deskil flow graph <flow.toml>                      # 遷移を Mermaid flowchart で出力
deskil flow rename <flow.toml> <old> <new> [--allow-end]  # ステート名の変更
deskil flow new <flow.toml>                        # ひな形を作る（上書きしない）
deskil flow fmt <flow.toml> [--check]              # キーの整列と体裁の統一（コメントは残る）
deskil flow runs                                   # run の一覧（id、状態、更新時刻、定義）
deskil flow gc --older-than DAYS --done            # 古い、または終了した run を削除（条件は AND）
deskil flow gc --corrupt                           # 読めない run ファイルを削除
deskil flow stats RUN_ID --json                    # ステートごとの訪問回数と on_exceed
deskil flow usage RUN_ID... [--save] [--json]      # ステートごとのトークン使用量
deskil flow graph <flow.toml> --usage RUN_ID...    # 平均トークン数と訪問回数付きの図
deskil flow graph <flow.toml> --run RUN_ID         # 現在と訪問済みのステートに色を付けた図
deskil flow timeline RUN_ID... [-o FILE] [--open] [--json]  # 単独で開ける HTML のタイムライン
deskil flow export <flow.toml> [--lang en|ja]      # 通常のスキルの文面を出力（落ちる項目は stderr）
deskil flow start <flow.toml> [--ref main]         # run を開始
deskil flow next <run-id> [--result <label>]       # 結果を報告して次へ
deskil flow status <run-id> [--show]               # run の現在位置（注記も表示）
deskil flow note <run-id> "<text>"                 # 実行中の run に時刻付きの印を追加
deskil flow stalls [RUN_ID...] [--json]            # 最後の注記の後に next がない run を集計
deskil flow progress --session ID --json           # セッションの run のステートと位置（読み取り専用）
```

- `rename` はそのファイル内の参照をすべて直し、定義が壊れる変更は拒否します。`end = true` のステートには `--allow-end` が必要です（部品かルートかをツールは判別できず、include する側の `exits` のキーは更新しません）。
- `status --show` は、`next` が表示したのと同じ内容（文面、注記、選択肢、次のコマンド。終了した run は `Flow complete.`）を表示します。run が進んだ後に定義が変わっていないことが条件です。
- `timeline` の既定の出力は `flow-timeline.html` で、`-o -` は HTML を標準出力に出し、`--json` は表示データを出力します。

## トークン使用量

ステートごとの使用量は Claude Code のセッションログから取ります。ログは `CLAUDE_CODE_SESSION_ID`（`start` で run に記録）で探すので、Claude Code の外で実行した run には使用量がありません。run が終わると、結果を `<state-dir>/<run_id>/usage.json` に保存します。実行中の run や、この機能より前に終わった run は `usage --save` で保存します。Claude Code は古いセッションログを消すことがあるので、残るのは保存したファイルです。ログがないときは `usage` と `graph --usage` はこのファイルを使います。`gc` は run と一緒に `usage.json` も消します。

run を進めたログ（セッションかそのサブエージェント）は、ツール呼び出しと結果に run id を含むものです。そのターンを本体の使用量とし、そこから起動したサブエージェントだけを `sub_total` に数えます。

## タイムライン

ステートの訪問ごとに、時間軸上の 1 本の柱を描きます。

- 柱の幅は所要時間、高さは 1 分あたりのトークン数で、面積がトークン数です。
- 斜線の柱は人の回答待ち（gate）です。
- 点線の枠はサブエージェントを使ったステップで、下がステップ自身のセッション、上に各サブエージェントが実行した間だけ積まれます。
- 分からないトークン数は不明と表示します。
- ページは 1 つのファイルで、ネットワークなしで開けます。

`usage.json` には `timeline`（訪問ごと、サブエージェント別の使用量）も入るので、セッションログが消えた後もページを作れます。`usage --json` の run ごとのデータにも `timeline` が含まれます。

ステップ内の人の回答待ち（gate 以外）は、作業時間と分けて表示します。質問（`AskUserQuestion`）とプラン承認（`ExitPlanMode`）は、セッションログの結果と対にして、その間の時間をステップの柱の直後に斜線の柱で描きます。柱の高さは作業時間だけで計算し、run の「待ち」の割合にはこの柱が含まれます。柱は実際に待った位置ではなく作業の後に置き、サブエージェントを使ったステップは分割しません（ツールチップで待ち時間を示すだけです）。実行中の run の未回答の質問は現在時刻まで数えます。対象は run 自身のセッションの質問だけで、サブエージェント内の質問は含みません。通常のツールの権限確認はログに残らないので、遅いコマンドと区別できず、柱に含まれます。`usage.json` は訪問ごとの `wait_sec` として保持し、この機能より前に保存したものは待ちを表示しません。

訪問と各サブエージェントのツールチップには、呼んだツール名と回数を多い順に表示します（例 `Bash 3 · Read 1`）。記録するのは名前だけで、コマンドやファイル名は記録しないので、プロンプトやファイルの内容はページに出ません。この機能より前の `usage.json` にはツール名がありません。

## 制限事項

次の制限はタイムラインにも当てはまります。

- 使用量は、run を開始したセッション（とそのサブエージェント）から読みます。
- 1 つのセッションで 2 つの run を同時に動かすと、互いのサブエージェントのトークンを数えます。
- ログにサブエージェント名がない場合は、run を進めている間に起動したサブエージェントを数えます。
- 別のセッションから続けた run は、切り替え以降を数えません。`next` は警告を出します。
