<!-- solo:managed -->
# wiki スキル

[solo](https://github.com/wtnb75/deskil/wiki/Usage-Solo) の `wiki` スキルは、README を入口（コンセプト、導入、短い使い方）にとどめ、詳しい文書をプロジェクトの GitHub wiki（`Home`、`Usage-*`、`Reference-*`、`Internals-*`、`_Sidebar`）に書きます。wiki は別の git リポジトリ（`<origin>.wiki.git`、または `[wiki] remote = "..."`）で、`deskil solo wiki sync` が `.solo/cache/wiki/` に clone します。

## 前提

- wiki は、Web UI で最初のページを作るまで存在しません（リポジトリの Wiki タブの "Create the first page"）。ない場合、スキルはこの案内を出して止まります。
- private リポジトリの wiki には GitHub Pro、Team、Enterprise のいずれかのプランが必要です。

## 管理するページ

- solo が管理するページは `<!-- solo:managed -->` で始まります。この行がないページは人が書いたものとして、変更も削除もしません。Web UI が最初に作る `Home` もその 1 つで、引き取る前に確認します（`deskil solo wiki adopt`）。
- ページ間のリンクは、リンク先を `wiki:` とページ名の組にして書きます。`deskil solo wiki commit` が実際のアドレスに変えます。存在しないページへのリンク、上の一覧にないページ名、symlink、トークンや秘密鍵らしい文字列は拒否します。
- commit は、ページが対象にしたソースの commit（wiki の `.solo-baseline`）を記録します。次の実行は、それ以降に変わったファイルが影響するページだけを直します。

## 公開

ページは push した時点で公開されます（public リポジトリの場合）。手で実行すると差分を見せ、push の前に確認します。`[loop] update_wiki = true` では、ループが終了時に wiki を更新し、確認せずに push します（初回は人が必要なので、行いません）。`impl` は wiki に触れません。

## コマンド

```
deskil solo wiki sync | changed | pages | adopt <Page> | commit --message-file F | diff | push | enabled
```
