# praxis

複数プロジェクトで共有する、Codex・Claude Code向けの共通スキル（プラグイン）を管理するリポジトリです。

このリポジトリ自体がCodexとClaude Codeのプラグイン・マーケットプレイスであり、
`plugins/` 配下に各プラグインを配置しています。

## 提供プラグイン

| プラグイン | 内容 |
|---|---|
| [`praxis`](plugins/praxis) | Spec Driven Developmentのワークフロースキル |

## 導入手順

### Codex

リポジトリをMarketplaceとして登録します。

```bash
codex plugin marketplace add ng3rdstmadgke/praxis
```

ローカルにcloneしたリポジトリを直接指定する場合はパスを渡します。

```bash
codex plugin marketplace add ./path/to/praxis
```

続けてプラグインをインストールします。

```bash
codex plugin add praxis@praxis
```

インストール後、新しい会話で `$sdd-workflow` を呼び出せます。スキルが表示されない場合はCodexを再起動してください。

### Claude Code

Claude Code上でMarketplaceを登録します。

```
/plugin marketplace add ng3rdstmadgke/praxis
```

ローカルにcloneしたリポジトリを直接指定する場合はパスを渡します。

```
/plugin marketplace add ./path/to/praxis
```

続けてプラグインをインストールします。

```
/plugin install praxis@praxis
```

インストール時にスコープ(ユーザー/プロジェクト/ローカル)を選択できます。

- **ユーザー**: `~/.claude/settings.json` に記録。すべてのプロジェクトで有効
- **プロジェクト**: `.claude/settings.json` に記録。バージョン管理され、チームで共有
- **ローカル**: `.claude/settings.local.json` に記録。このプロジェクトの自分だけ

## 利用ガイド

### sdd-workflow

Spec Driven Development (設計 → 実装計画 → 実装 → 確認・修正 → ADR記録 → 教訓抽出) を行うためのワークフローです。複雑な依存関係の考慮や設計判断を伴う非自明なタスクに使用します。

Codexでは次のように呼び出します。

```text
$sdd-workflow 注文APIにキャンセル機能を追加したい
```

Claude Codeでは次のように呼び出します。

```text
/praxis:sdd-workflow 注文APIにキャンセル機能を追加したい
```

要件定義から基本設計・詳細設計までユーザーと共同でブレインストーミングを行い、`.praxis/agent-tasks/<ブランチ名>/<TOPIC>/spec.md` に設計書、`plan.md` に実装計画を作成します。実装自体は完了条件を組み立てて `/goal` に委ねます。
