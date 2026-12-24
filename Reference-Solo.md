<!-- solo:managed -->
# solo コマンドリファレンス

スキルは、ID、形式、移動を正確にするために `deskil solo` コマンドを呼びます。`deskil solo --version` が通れば十分な版です。通らない場合は `deskil` を更新してください。流れは [solo の使い方](https://github.com/wtnb75/deskil/wiki/Usage-Solo) を参照してください。

## 項目を見る

```
deskil solo list [--status S] [--priority P] [--module M] [--category C] [--unblocked] [--avoid-open-modules] [--depends-on ID] [--all] [--archived] [--quiet] [--origin]
deskil solo show <ID> [--origin]
deskil solo browse [--status S] [--module M] [--category C]
deskil solo board [--out PATH] [--archived] [--module M] [--category C]
deskil solo stats [--archived] [--quiet] [--module M] [--category C]
deskil solo pending
```

- `list` は状態、優先度、ID の順で、ブロックされた項目に印を付けます。
- `--avoid-open-modules` は、open な実装 PR の項目が属するモジュールの項目を隠します（モジュールのない項目は残す）。
- `browse` は fzf でタイトルを選び、treemd（なければ less、なければそのまま）で読み、閉じると選択に戻ります。既定は todo / ready です。fzf がなければ `list` を表示して非 0 で終わります。
- `board` は静的な HTML を 1 ページ（既定 `.solo/cache/board.html`）書きます。状態ごとのレーンに項目のカードを並べ、クリックで読めます。ブロックされた項目はブロックしている ID を表示し、done / dropped は折りたたみます。`archive/` の項目は `--archived` がないと含みません。
- `stats` は状態と優先度ごとの件数です。`archive/` は `--archived` がないと数えません。
- `pending` は、done の項目の未チェックの (manual) 条件を表示します。あれば `list` と `stats` は末尾に件数を出します（`--quiet` で非表示）。実機で試したら `check <ID> <n>` で印を付けます。

## 項目を変える

```
deskil solo next-id                  # 次の空き ID（origin のブランチも見る）
deskil solo new --title T [--priority P2] [--depends B-1,B-2] [--category C]  # 次の ID で <ID>.md（todo）を作り、ID を表示
deskil solo set <ID> <key> <value>   # front matter のキーを 1 つ設定（done / dropped は closed も書く）
deskil solo depend <ID> add|remove <DEP>   # 依存を 1 つ追加・削除（lint と同じ検査）
deskil solo check <ID> <number>      # 受け入れ条件に印を付ける
deskil solo archive [--older-than DAYS]   # done / dropped を <backlog_dir>/archive/ へ
deskil solo lint                     # 項目と設定の検査（問題があれば exit 1）
```

- `new` はファイルを上書きしません。本文は `docs.language` のひな形で、後から編集します。
- `set <ID> depends B-100,B-101` は依存をすべて置き換えます（配列ではなくカンマ区切り）。
- archive した項目は `show`、`next-id`、`depends`、`lint` は読みますが、`list` と `board` は `--archived` がないと読みません（互換性のない変更: `list --all` は archive を表示しなくなりました。`list --all --archived` を使います）。`set <ID> status todo` で戻せます。

## 設定と実行

```
deskil solo schema                   # .solo/config.toml の JSON Schema（draft-07）
deskil solo doctor                   # gh（2.50 以上）、git（2.23 以上）、OS の確認
deskil solo run <build|test|lint> [--item ID]   # 設定のコマンドを実行
```

- `doctor` は、足りないか古いツールがあれば exit 1、成功時は何も出しません。`init` が最初に実行します。
- `run` の `test` / `lint` は項目のモジュールのものを使います（[設定ファイル](https://github.com/wtnb75/deskil/wiki/Reference-Solo-Config)）。

## git と GitHub

```
deskil solo publish [--include PATH]... [--title TEXT]   # バックログの変更 -> PR -> merge
deskil solo status                   # 変更ファイル（`backlog ...` と `other ...`、または `clean`）
deskil solo sync                     # origin のデフォルトブランチへ fast-forward（できなければ何もせず exit 1）
deskil solo branch <ID>              # origin のデフォルトブランチから solo/<ID>（または solo/<ID>-N）を作る
deskil solo commit --message-file F [--follow-up]  # 項目ブランチの全変更を 1 commit に（--follow-up は上に 1 commit 追加）
deskil solo pr <ID> --title-file F --body-file F   # 項目ブランチを push して PR を開く（merge しない）
deskil solo push                     # 現在の solo/<ID> を push（名前を確認し、force しない）
deskil solo diff                     # origin のデフォルトブランチとの全差分（未追跡も。無視ファイルとバックログは除く）
deskil solo prs <ID> [--close N]     # 項目の open な実装 PR を表示、または 1 つ閉じる
deskil solo merge <ID> [--run ID] [--check-only]   # 条件を満たせば実装 PR を merge
```

`merge` の条件は [無人ループ](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Loop) にあります。

## レビューの判定

```
deskil solo security-signals [--mode loop]   # impl のセキュリティレビューの判定（最終行が run か skip）
deskil solo review-signals [--run ID]        # ループの独立レビューの判定（最終行が run か skip）
```

## ループ、full-review、その他

```
deskil solo loop start [--category C] [key=value ...] | next | fail <ID> --reason T | report
deskil solo loop mode [--run ID]     # `merge` か `handoff`（loop start で固定）
deskil solo loop finish              # 項目ブランチを離れ、origin のデフォルトブランチに detach（きれいな場合のみ）
deskil solo statusline [-- <cmd>]    # ステータスラインの入力から利用枠を保存
deskil solo areas build [PATH...] | next | done | skip --reason R | check | report   # full-review のレビュー領域
deskil solo wiki sync | changed | pages | adopt <Page> | commit --message-file F | diff | push | enabled
deskil solo adopt-run <RUN_ID>       # .solo/config.toml の前に開始した run を solo の状態ディレクトリへ移す
deskil solo rejected remove <ID>...  # 処理した rejected/<ID>.md を削除
```

`areas` のファイルは `.solo/cache/full-review-areas.toml` で、`build` は `full-review-notes.md` も空にします。
