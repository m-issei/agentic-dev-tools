# Agentic Dev Tools

Claude Codeを使ったAI駆動開発ワークフローを実現するツールセット

## 概要

このプロジェクトは、Claude Codeを使った開発において、計画→実装→レビュー→テストのサイクルを自動化するためのスキルとエージェントを提供します。

## 特徴

- **完全自動ワークフロー**: タスク計画からテストまでを一貫して実行
- **日本語対応**: 日本語でのプロンプト入力に最適化
- **レビュー機能**: タスク計画と実装の両方で自動レビュー
- **繰り返し改善**: 指摘がなくなるまで自動的に修正とレビューを繰り返す

## ワークフロー

1. **コーディングルールと既存コード読み込み**
2. **タスクリスト作成**
3. **タスクレビュー**
4. **レビュー指摘の修正**（指摘がなくなるまで繰り返し）
5. **実装**
6. **実装レビュー**
7. **レビュー指摘の修正**（指摘がなくなるまで繰り返し）
8. **テスト実行**
9. **テスト修正**（NGがなくなるまで繰り返し）

## セットアップ

### 1. Claude Codeのインストール

```bash
# Claude Codeがまだインストールされていない場合
npm install -g @anthropic-ai/claude-code
```

### 2. スキルの配置

このリポジトリをクローンし、スキルをClaude Codeの設定ディレクトリにリンクします：

```bash
# リポジトリをクローン
git clone https://github.com/yourusername/agentic-dev-tools.git
cd agentic-dev-tools

# スキルをClaude Codeの設定ディレクトリにリンク
# macOS/Linuxの場合
ln -s $(pwd)/skills ~/.claude/skills/agentic-dev-tools

# Windowsの場合（PowerShell）
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\agentic-dev-tools" -Target "$PWD\skills"
```

### 3. テンプレートのコピー

プロジェクトにテンプレートファイルをコピーします：

```bash
# プロジェクトルートで実行
cp path/to/agentic-dev-tools/templates/* ./docs/
```

## 使い方

### 基本的な使い方

Claude Codeを起動し、プロジェクトディレクトリで以下のコマンドを実行：

```
/dev-workflow ユーザー認証機能を追加してください
```

### 完全自動モード（NEW!）🚀

中間報告を最小限にして完全自動実行：

```
/dev-auto ユーザー認証機能を追加してください
```

**特徴**:
- ✨ 最終結果のみ表示（サイレント実行）
- 🔄 繰り返し上限10回（通常版は3回）
- 🛠️ エラー時の自動対処強化
- 📦 完了時の自動コミット（オプション）
- ⚡ より積極的な自動化

### 個別ステップの実行

#### タスク計画のみ

```
/task-plan ログイン機能を追加
```

#### 実装のみ

```
/implement タスクリストに従って実装してください
```

#### テストのみ

```
/test-workflow 実装したコードをテストしてください
```

## プロジェクト構成

```
agentic-dev-tools/
├── README.md              # このファイル
├── LICENSE                # MITライセンス
├── docs/                  # ドキュメント
│   ├── setup.md          # セットアップガイド
│   ├── workflow.md       # ワークフロー詳細
│   └── examples.md       # 使用例
├── skills/               # Claude Codeスキル
│   ├── dev-workflow/    # 完全ワークフロー
│   ├── dev-workflow-auto/ # 完全自動ワークフロー（NEW!）
│   ├── task-plan/       # タスク計画
│   ├── implement/       # 実装
│   └── test-workflow/   # テスト
├── agents/              # エージェント設定
│   ├── task-planner/   # タスク計画エージェント
│   ├── task-reviewer/  # タスクレビューエージェント
│   ├── implementer/    # 実装エージェント
│   ├── code-reviewer/  # コードレビューエージェント
│   └── test-runner/    # テスト実行エージェント
├── templates/           # プロジェクトテンプレート
│   ├── coding-rules.md        # コーディング規約テンプレート
│   ├── review-checklist.md    # レビューチェックリスト
│   └── task-template.md       # タスクリストテンプレート
└── examples/            # サンプルプロジェクト
    └── sample-project/
```

## 必要なファイル

プロジェクトルートに以下のファイルを配置してください：

### 必須ファイル
- `docs/coding-rules.md` - コーディング規約（テンプレート: `templates/coding-rules.md`）
- `docs/review-checklist.md` - レビューチェックリスト（テンプレート: `templates/review-checklist.md`）
- `.tasks/` - タスクリスト保存ディレクトリ（自動作成されます）

### オプションファイル（推奨）
- `SYSTEM-SPEC.md` または `docs/system-spec.md` - システム全体仕様書（テンプレート: `templates/system-spec.md`）
  - **効果**: 新機能追加時に既存システムとの整合性を自動的に考慮
  - **読み込みタイミング**: 新機能追加、データモデル変更、API変更時のみ（条件付き読み込み）
  - **詳細**: [システム仕様書の使い方ガイド](docs/how-to-use-system-spec.md) を参照

## カスタマイズ

各スキルやエージェントの動作は、対応する `instructions.md` や `agent.json` を編集することでカスタマイズできます。

## ライセンス

MIT License - 詳細は [LICENSE](LICENSE) を参照してください。

## 貢献

プルリクエストを歓迎します！大きな変更の場合は、まずissueを開いて変更内容を議論してください。

## サポート

- Issues: https://github.com/yourusername/agentic-dev-tools/issues
- Discussions: https://github.com/yourusername/agentic-dev-tools/discussions
