<!-- solo:managed -->
# 構成と開発

## 2 層の依存関係

依存は solo から flow への一方向です。

- flow エンジン（`shared/flow/flow.py`）は単独で動きます。直接実行すると run を `.flow/runs` に置き、solo を知りません。
- `deskil` の入口（`shared/flow/deskil.py`）が、solo の状態ディレクトリを選び、solo のスキルの定義に [上書き](https://github.com/wtnb75/deskil/wiki/Reference-Solo-Config) を適用します。
- solo のスキルは `flow.toml` で、git と GitHub の操作は `deskil solo …` のモジュールが行います。

## ディレクトリ

```
.claude-plugin/marketplace.json   marketplace のカタログ
shared/scripts/                   プラグイン間で共有するスクリプト（実体）
shared/flow/flow.py               flow エンジン
shared/flow/deskil.py             `deskil` の入口（`deskil flow ...` はエンジン）
shared/flow/*.py                  コマンドのその他のモジュール（`deskil solo ...` と補助）
pyproject.toml                    shared/flow/ の全モジュール（`py-modules`）と plugins/solo の flow 定義を
                                  `deskil` コマンドとしてパッケージ化する
shared/backlog/backlog.py         バックログのツール
shared/panel/model.ts             進捗パネルの表示内容を組み立てる共有の入口
                                  （実体は plugins/deskil-panel/hooks/view.ts の再 export）
plugins/<name>/
  .claude-plugin/plugin.json
  skills/                         スキル
  scripts/<file> -> ../../../shared/scripts/<file>   相対 symlink
```

## プラグイン

| プラグイン | 層 | 内容 |
|---|---|---|
| `deskil` | flow | flow 定義の作成、レビュー、調査、改善、変換 |
| `deskil-panel` | flow | 進捗パネル |
| `solo` | solo | バックログと開発ループ |
| `feature-a` | サンプル | flow で書いた `review-loop` スキルを含む |
| `feature-b` | サンプル | 共有スクリプトを使う |

## 開発

```
task test   # pytest
task lint   # ruff
uv tool install --editable .   # 導入済みの `deskil` をこの作業ツリーにする
```

editable で導入しないと、スキルは編集中の `flow.py` ではなく、導入済み（リリース版）のエンジンを使います。

## 共有スクリプトと symlink

- 共有スクリプト（`backlog.py`、`common.sh`）は、相対 symlink で各プラグインに同梱します（プラグインは導入時にキャッシュへコピーされ、自分のディレクトリの外を参照できないため）。
- symlink には `core.symlinks` の対応が必要です。macOS / Linux のみで、Windows は非対応です。
- リンクは相対で、このリポジトリの中を指す必要があります。
- `shared/scripts/*` の実行権限を保ってください。

## ローカルでの確認

```
/plugin marketplace add ./
/plugin install feature-a@deskil
```

その後、`~/.claude/plugins/cache/` に `scripts/common.sh` が（切れたリンクではなく）実体のファイルとしてあることを確認します。

## 設計書

設計書は `docs/superpowers/specs/` にあります（日本語）。flow エンジンは `2026-11-22-flow-engine-design.md` です。
