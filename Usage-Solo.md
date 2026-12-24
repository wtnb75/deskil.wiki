<!-- solo:managed -->
# solo の使い方

`solo` は [flow](https://github.com/wtnb75/deskil/wiki/Usage-Flow) の上に作った開発フレームワークです。バックログ運用のスキル群で、各スキルは flow 定義として実行されます。対象プロジェクトのツール、言語、ディレクトリ構成は仮定しません。

flow との分担は次のとおりです。

| 層 | 受け持つこと |
|---|---|
| flow | スキルの手順を 1 ステップずつ進める。ループの上限、人の承認（gate）、サブエージェントへの委譲、run の記録 |
| solo | バックログの形式、各スキルの flow 定義、git / GitHub の操作（`deskil solo`）、merge の条件 |

## 導入

プロジェクトで 1 回だけ `init` スキルを実行します。`.solo/config.toml`（ビルド・テスト・lint の方法、任意でコンテナ）を書き、既存のバックログを `docs/backlog/` の 1 項目 1 ファイル（`+++` の間の TOML front matter と Markdown。受け入れ条件は `## Acceptance`）に移します。

```
/plugin install solo@deskil
```

## バックログの流れ

項目は `docs/backlog/B-NNN.md` で、状態、優先度 `P1`〜`P3`、任意の依存を持ちます。

```
idea     アイデアを todo の項目にする
prio     優先度を提案し、承認後に反映する
refine   方式を比較して決定を記録する（todo -> ready または dropped）
impl     ready の項目をブランチで実装し、レビューして PR を開く（merge はしない）
triage   却下されたレビュー指摘を確認し、妥当なものを項目にする
loop     ready の項目を、質問せずに順に実装して merge する
```

## スキル

| スキル | 内容 |
|---|---|
| `init` | `.solo/config.toml` を書き、既存のバックログを移行する |
| `idea` | アイデアや実機で見つけた問題を `todo`（P2）の項目にする |
| `prio` | 優先度（と統合や取り下げ）を提案し、承認後に反映する |
| `refine` | 手元を fast-forward（`deskil solo sync`）した後、origin のデフォルトブランチの todo について方式を比較し、`## Acceptance` を付けて `ready` にする（取り下げや延期もある）。open な実装 PR がある項目は対象外で、名指しした場合は PR を閉じるか尋ねる |
| `impl` | ready の項目を `solo/<ID>` で実装し、条件を確かめて PR を開く。merge はしない |
| `triage` | `impl` で却下した指摘（`rejected/<ID>.md`）を新しい項目にする |
| `full-review` | リポジトリ全体（または指定パス）を領域ごと（コード、CI とビルド、スキルと flow、docs、設定）にレビューし、領域間で案内と実装の食い違いや重複した手順を突き合わせ、`docs/attack-surface.md` を更新し、読んだ範囲と読んでいない範囲を報告し、承認した問題を `todo` にする（1 回 15 件まで） |
| `design-review` | ソースから使い捨ての設計書（`.solo/cache/design-review.md`）を書き、その文書だけを読むレビュアーに矛盾、不自然な流れ、原則に反する複雑さを探させ、ソースと項目の決定で検証して、承認したものを `todo` にする（1 回 15 件まで） |
| `loop` | [無人ループ](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Loop) |
| `wiki` | [wiki スキル](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Wiki) |

### 単独の `impl` の独立レビュー

ループを使わずに `impl` を実行すると、変更を書いていないサブエージェントの独立レビューが必ず走ります。セキュリティレビューの後、受け入れ確認の前で、渡すのは diff と受け入れ条件だけ、run ごとに 1 回です。`loop` モードでは飛ばし、[ループ側の条件付きレビュー](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Loop) が代わりになります。

## 承認

主な承認は flow の gate です。`deskil flow next` は `--approval "<回答>"` がないと先へ進まず、回答は run の履歴に残ります。

- `prio`、`triage`、`full-review` の `confirm`
- `design-review` の `confirm`（と `confirm_principles`）
- `refine` の `options`
- `init` の設定、結果、後片付けの確認
- `wiki` の初回の提案と公開

`deskil:flow-convert` にも gate があります。ループの wiki 更新は、公開に同意した設定である固定の文面 `loop.update_wiki=true` を渡します。`impl` の対話モードの質問は、同じ手順が `loop` モードでは無人で動くため、gate ではありません。

## 反映する（publish）

`init`、`idea`、`prio`、`refine`、`triage`、`full-review`、`design-review` は、変更を作業ツリーに未 commit で残します。`deskil solo publish` でデフォルトブランチに反映します。

`publish` はブランチを切り替えず、ほかの未 commit の作業にも触れません。

1. `.solo/cache/` の下の `origin/<default branch>` の一時 worktree で変更を組み立てる。
2. `solo/backlog-<time>` を push して PR を開く。
3. `loop.merge_method`（既定 `squash`）で merge し、作業ブランチを消す。

成功すると `merged: <url>` を表示します。merge に失敗した場合は PR の URL 付きのエラーになり、`merged` は表示しません。

運ぶのはバックログのディレクトリ、`.solo/config.toml`（意図して常に運びます。ループの merge 確認がこれを持ち主に任せるのは、他人が作った PR だけです）、`docs/attack-surface.md`（`full-review` が書くメモ）だけです。ほかのファイルは `--include` で指定します。

`--include` は `.github/workflows/`、`.github/actions/`、`.claude/` と、それらを含むパス（`.` や `.github`）を拒否します。これらは手で作った PR で変えてください。保護パスは大文字小文字を区別せず（`.Claude/` は `.claude/` と同じ）、`--include`、`deskil solo merge` の拒否（`.solo/config.toml` も対象）、セキュリティ確認で同じ規則を使います（`.solo/config.toml` と `.claude/` の変更は常に sensitive path です）。

反映後は、手元の該当の変更を取り消して `origin/<default branch>` に fast-forward します。対象は、commit がすべて `origin/<default branch>` にあるブランチ（worktree 自身のブランチ、merge 後のブランチ、detached HEAD）です。そうでない commit があるブランチは差分を残し、理由を表示します。

終了コード: 0 は完了、1 は失敗（merge を拒否された場合は PR を残す）、3 は衝突（ほかのブランチが同じファイルや ID を先に変えた。何も残らないので、`next-id` で新しい ID を取ってやり直す）。

## 関連ページ

- [solo コマンドリファレンス](https://github.com/wtnb75/deskil/wiki/Reference-Solo)
- [設定ファイル](https://github.com/wtnb75/deskil/wiki/Reference-Solo-Config)
- [opencode で使う](https://github.com/wtnb75/deskil/wiki/Usage-OpenCode)
