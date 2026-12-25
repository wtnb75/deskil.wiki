<!-- solo:managed -->
# opencode で使う

deskil は Claude Code が基本で、opencode への対応は始めたところです。一部の機能は非対応で、実機で確かめていない部分もあります。このページは Claude Code との違いをまとめます。

opencode は `.claude-plugin/` と marketplace を読みません。導入手順は [README](https://github.com/wtnb75/deskil#opencode) にあります。プラグインは [flow](https://github.com/wtnb75/deskil/wiki/Usage-Flow) の `deskil` スキル（`flow-optimize` を除く）と [solo](https://github.com/wtnb75/deskil/wiki/Usage-Solo) のスキル、ループ用のエージェントを登録します。`deskil` コマンドは別に導入します。

## `skills` 指定による代替

プラグインの代わりに、このリポジトリの clone のスキルディレクトリを `opencode.json` に指定できます（絶対パス）。

```json
{
  "skills": [
    "/path/to/deskil/plugins/deskil/skills",
    "/path/to/deskil/plugins/solo/skills"
  ]
}
```

## Claude Code との違い

- プラグイン経由の solo のスキル ID には `solo-` が付きます（`solo-idea`、`solo-loop`）。ほかのスキルと衝突しないためです。`deskil` のスキルは ID が変わりません（`flow-author`）。front matter の `name` は表示名のままです。`skills` 指定では prefix なしのディレクトリ名（`idea`）で登録され、同じ ID は 1 つだけ残ります。
- `SKILL.md` の `allowed-tools` は無視します。スキルが実行できることは opencode の権限で決まります（既定の `build` エージェントはすべて許可）。
- `delegate` のエージェント定義は、`.claude/agents/` やプラグインの `agents/` ではなく `.opencode/agents/` から読みます（プラグインは solo ループの 2 つのワーカーを自分で登録します）。
- `init` は opencode の組み込みコマンド（`AGENTS.md` の準備）でもあり、スキルはサーバー API のコマンド一覧に出ません。solo のスキルは、`/init` ではなく `@solo-init` と書くか、言葉で依頼します（"use the init skill"）。
- `flow-optimize` は非対応です。

## レビュー用のスキル

`solo` のレビューのステップは、`code-review` と `security-review` があれば使い、なければモデル自身がレビューします。opencode にはないことがあります。サードパーティの [opencode-power-pack](https://github.com/waybarrios/opencode-power-pack) が両方を提供しています。そのプロジェクトによる導入方法は 2 つです（どちらも solo とは未確認）。

すべてをプラグインとして入れる場合:

```
opencode plugin add github:waybarrios/opencode-power-pack
```

選んだスキルを `~/.agents/skills` にコピーする場合:

```
npx @waybarrios/opencode-power-pack@latest install code-review security-review
```

どちらのコマンドも版を固定しません。プラグインは `opencode plugin update` で更新し、コピーしたスキルは同じ `npx` コマンドをもう一度実行して更新します。サードパーティのコードであり、opencode の既定の `build` エージェントはほぼすべてを許可するので、導入前と更新前に内容を読んでください。

## solo ループ

ループにはプラグインが必要です（`skills` 指定だけではエージェントが登録されません）。`solo-loop` エージェントを選んでから `loop` スキルを依頼します。`solo-loop` とワーカー `solo:impl-worker`、`solo:wiki-worker` は、シェルツールで `gh *` と `git *push*` を拒否します。`deskil solo` は git と gh を自分で実行するので影響しません。

制限:

- 規則はコマンド文字列の一致なので、完全な壁ではありません。`git *push*` は `git stash push` など `push` を含むほかの git コマンドにも一致します。
- 自分やプロジェクトの opencode 設定の権限規則は、プラグインの規則の後に来て、後の規則が勝ちます。シェルを許可する設定（例 `"bash": "allow"`）があると拒否が無効になります。ループの前に設定を確認してください。
- ワーカー定義の `tools` は無視されます。上の規則以外は、権限が許すすべてのツールを使えます。
- ほかのエージェント（`build` など）からループを動かすと、merge するセッションは制限されません。
- 独立レビューは組み込みの `general` エージェントで動き、これらの規則はかかりません。

## 利用枠と費用の上限

`CLAUDE_CODE_SESSION_ID` がなく `OPENCODE_SESSION_ID` があるときに、opencode でも働きます。費用は `opencode.db`（`$XDG_DATA_HOME`、なければ `~/.local/share` の下）から、利用枠は `opencode api get /api/experimental/usage/limits --param location=<repo root>` から読みます。

利用枠の API は実験的で、Go プランの枠だけを返します。別のプラン、サインインなし、コマンドの失敗では、警告して利用枠の上限を無視します。費用が 0（無料モデルや価格なし）か DB を読めない場合も、警告して費用の上限を無視します。ほかの条件（件数、連続失敗、open な PR）は通常どおりです。

## 進捗パネル

同じプラグインが TUI の部品を追加し、現在のセッションと子セッション（`context.data.session.family`）の flow の run を、サイドバー（`sidebar.content`）に現在のステートと状態付きで表示します。ループの run も flow の run なので同じ一覧に出ます。ループ自身の記録は別には表示しません。

`/deskil-panel` は広い `session.panel` を開きます。内容は Claude Code の [進捗パネル](https://github.com/wtnb75/deskil/wiki/Usage-Flow-Panel) と同じで、flow の全ステート、現在位置、訪問回数、次の遷移、承認待ちかどうかが分かります。エラーは RPC のメッセージをそのまま表示します。

- サーバー部分は `deskil.progress` RPC を登録し、各セッション ID に `deskil flow progress --session <id> --json` を実行して結果をまとめます（`run_id` で重複を除く）。
- 描画は OpenTUI を使うので、パッケージは `@opentui/core`、`@opentui/solid`、`solid-js` を peer dependency に挙げます。TUI 部分は Solid JSX の `tui/index.tsx` で、セッションの location で RPC を呼び、テーマの色を使うので、run の追加やステートの変化は再起動なしで反映されます。
- 利用枠の保存と表示は別の項目です（B-197）。
