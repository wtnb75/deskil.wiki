<!-- solo:managed -->
# 進捗パネル

`deskil-panel` プラグインは、Claude Code の会話の横にパネルを出します。実行中の flow の全ステート、現在位置、通過した箇所、ループの回数、次のステップ、承認待ちかどうかが分かります。[flow](https://github.com/wtnb75/deskil/wiki/Usage-Flow) の run を表示するので、[solo](https://github.com/wtnb75/deskil/wiki/Usage-Solo) のスキルの進み具合もここに出ます。

```
/plugin install deskil-panel@deskil
```

deskil 1.1 以上と、function hooks を持つ Claude Code（2.1.337 で確認）が必要です。

- パネルは、セッションの run が最初に見つかったときに開き、`deskil flow start` か `deskil flow next` の Bash 呼び出しのたびに更新します。セッションの作業ディレクトリの既定の状態ディレクトリにある、このセッションの run だけを表示します。
- `/deskil-panel` で開きます。閉じるには閉じるマークを押すか、`ctrl+x tab` でパネルに移ってから `ctrl+x x` を押します。手で閉じると、`/deskil-panel` を実行するまでそのセッションでは閉じたままです。
- 狭い端末では、自動で開いたパネルが描画されないことがあります。`/deskil-panel` で表示できます。
- 会話の横では 40 桁を要求します。手で設定した幅が優先され、保持されます。

opencode での表示は [opencode で使う](https://github.com/wtnb75/deskil/wiki/Usage-OpenCode) を参照してください。
