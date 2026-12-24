<!-- solo:managed -->
# deskil

deskil は Claude Code のプラグインです。opencode への対応も始めています。この wiki は、特に断りがなければ Claude Code で使う場合の説明です。

deskil は 2 つの層でできています。

- **基盤: flow** — 長い手順書になりがちなスキルの手順を、ステートマシン（`flow.toml`）として実行するエンジンです。いまのステップだけを LLM に渡し、定義は lint と dry-run で検査できます。
- **その上の開発フレームワーク: solo** — flow の上に作った、バックログ運用と開発ループです。各スキルは 1 つの flow 定義として動き、git や GitHub の操作は `deskil solo` コマンドが行います。

```
+-----------------------------------------------------------+
| solo : backlog, implementation, unattended loop, wiki     |
|        (skills = flow definitions, `deskil solo ...`)     |
+-----------------------------------------------------------+
| flow : state-machine engine, lint, usage, timeline        |
|        (`deskil flow ...`, skills of the deskil plugin)   |
+-----------------------------------------------------------+
| Claude Code (main) / opencode (support started)           |
+-----------------------------------------------------------+
```

flow は solo がなくても使えます。solo は flow がないと動きません。

導入手順は [README](https://github.com/wtnb75/deskil#install) にあります。

## 目次

基盤: flow

- [flow の使い方](https://github.com/wtnb75/deskil/wiki/Usage-Flow) — 定義の書き方と実行
- [進捗パネル](https://github.com/wtnb75/deskil/wiki/Usage-Flow-Panel) — 実行中の run を会話の横に表示
- [flow リファレンス](https://github.com/wtnb75/deskil/wiki/Reference-Flow) — コマンド、トークン使用量、タイムライン

その上: solo

- [solo の使い方](https://github.com/wtnb75/deskil/wiki/Usage-Solo) — バックログの流れ、スキル、承認、publish
- [無人ループ](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Loop) — ready の項目を順に実装して merge
- [wiki スキル](https://github.com/wtnb75/deskil/wiki/Usage-Solo-Wiki)
- [solo コマンドリファレンス](https://github.com/wtnb75/deskil/wiki/Reference-Solo)
- [設定ファイル](https://github.com/wtnb75/deskil/wiki/Reference-Solo-Config) — `.solo/config.toml`

内部

- [構成と開発](https://github.com/wtnb75/deskil/wiki/Internals-Architecture)

Claude Code 以外

- [opencode で使う](https://github.com/wtnb75/deskil/wiki/Usage-OpenCode) — Claude Code との違いと制限
