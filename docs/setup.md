# セットアップガイド

このガイドでは、Agentic Dev Tools のセットアップ方法を説明します。

## 前提条件

### 必須
- **Claude Code**: 最新版をインストール済み
- **Node.js**: v18以上
- **Git**: バージョン管理に使用

### 推奨
- **TypeScript**: プロジェクトで使用する場合
- **テストフレームワーク**: Jest, Vitest, Playwright等

## インストール

### 1. リポジトリのクローン

```bash
git clone https://github.com/yourusername/agentic-dev-tools.git
cd agentic-dev-tools
```

### 2. スキルの配置

Claude Codeの設定ディレクトリにスキルをリンクします。

#### macOS / Linux

```bash
# シンボリックリンクを作成
ln -s $(pwd)/skills ~/.claude/skills/agentic-dev-tools

# 確認
ls -la ~/.claude/skills/agentic-dev-tools
```

#### Windows (PowerShell)

```powershell
# シンボリックリンクを作成（管理者権限が必要）
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\agentic-dev-tools" -Target "$PWD\skills"

# 確認
Get-ChildItem "$env:USERPROFILE\.claude\skills\agentic-dev-tools"
```

### 3. スキルの確認

Claude Codeを起動し、以下のコマンドでスキルが認識されているか確認：

```
/help
```

以下のスキルが表示されるはずです：
- `/dev-workflow` - 完全ワークフロー
- `/task-plan` - タスク計画
- `/implement` - 実装
- `/test-workflow` - テスト

## プロジェクトへの適用

### 1. テンプレートのコピー

開発プロジェクトのルートで以下を実行：

```bash
# プロジェクトのdocsディレクトリを作成
mkdir -p docs

# テンプレートをコピー
cp /path/to/agentic-dev-tools/templates/coding-rules.md docs/
cp /path/to/agentic-dev-tools/templates/review-checklist.md docs/

# タスクリスト保存用ディレクトリを作成
mkdir -p .tasks
```

### 2. コーディング規約のカスタマイズ

`docs/coding-rules.md` を開いて、プロジェクトに合わせて編集：

```bash
# エディタで開く
code docs/coding-rules.md
# または
vi docs/coding-rules.md
```

カスタマイズ項目：
- プロジェクト固有の命名規則
- 使用するフレームワークの規約
- チーム独自のルール
- ツール設定（ESLint, Prettier等）

### 3. レビューチェックリストのカスタマイズ

`docs/review-checklist.md` を開いて編集：

```bash
code docs/review-checklist.md
```

カスタマイズ項目：
- プロジェクト固有のチェック項目
- セキュリティ要件
- コンプライアンス要件
- パフォーマンス基準

### 4. .gitignore の更新

プロジェクトの `.gitignore` に以下を追加：

```gitignore
# Agentic Dev Tools
.tasks/
tasks-*.md
```

ただし、タスクリストをバージョン管理したい場合は追加しない。

## 設定のカスタマイズ

### スキルの編集

スキルの動作をカスタマイズしたい場合：

```bash
cd /path/to/agentic-dev-tools/skills/dev-workflow
code instructions.md
```

編集可能な項目：
- ワークフローのステップ
- レビュー基準
- 繰り返し回数の上限
- 出力フォーマット

### エージェントの編集

エージェントの動作をカスタマイズしたい場合：

```bash
cd /path/to/agentic-dev-tools/agents/task-planner
code README.md
```

## 動作確認

### テストプロジェクトでの確認

1. サンプルプロジェクトを使用：

```bash
cd /path/to/agentic-dev-tools/examples/sample-project
```

2. Claude Codeを起動：

```bash
claude-code
```

3. テストコマンドを実行：

```
/task-plan サンプル機能を追加
```

4. 正常に動作することを確認

## トラブルシューティング

### スキルが認識されない

**症状**: `/dev-workflow` などのコマンドが使えない

**原因と対策**:
1. シンボリックリンクが正しく作成されていない
   ```bash
   # リンクを確認
   ls -la ~/.claude/skills/
   # 再作成
   ln -sf $(pwd)/skills ~/.claude/skills/agentic-dev-tools
   ```

2. Claude Codeを再起動
   ```bash
   # Claude Codeを終了して再起動
   ```

3. スキルディレクトリのパスを確認
   ```bash
   # 正しいパスか確認
   cat ~/.claude/skills/agentic-dev-tools/dev-workflow/skill.json
   ```

### タスクリストが保存されない

**症状**: `.tasks/` ディレクトリにファイルが作成されない

**原因と対策**:
1. ディレクトリの権限を確認
   ```bash
   ls -la .tasks/
   chmod 755 .tasks/
   ```

2. ディレクトリが存在するか確認
   ```bash
   mkdir -p .tasks
   ```

### エージェントが起動しない

**症状**: Task tool でエージェントが起動しない

**原因と対策**:
1. Claude Codeのバージョンを確認
   ```bash
   claude-code --version
   ```
   最新版にアップデート

2. エラーメッセージを確認
   - Task tool の使用方法が正しいか確認
   - プロンプトが適切か確認

### テンプレートファイルが見つからない

**症状**: `docs/coding-rules.md` が見つからない

**原因と対策**:
1. ファイルが正しくコピーされているか確認
   ```bash
   ls -la docs/
   ```

2. 再度コピー
   ```bash
   cp /path/to/agentic-dev-tools/templates/*.md docs/
   ```

## アップデート

### ツールの更新

```bash
cd /path/to/agentic-dev-tools
git pull origin main
```

### 既存プロジェクトへの適用

1. 新しいテンプレートを確認
   ```bash
   diff docs/coding-rules.md /path/to/agentic-dev-tools/templates/coding-rules.md
   ```

2. 必要に応じてマージ

3. スキルは自動的に更新される（シンボリックリンクのため）

## アンインストール

### スキルの削除

```bash
# シンボリックリンクを削除
rm ~/.claude/skills/agentic-dev-tools
```

### プロジェクトからの削除

```bash
# テンプレートファイルを削除
rm docs/coding-rules.md
rm docs/review-checklist.md

# タスクリストディレクトリを削除（任意）
rm -rf .tasks/
```

## 次のステップ

セットアップが完了したら：

1. [ワークフローガイド](workflow.md) でワークフローの詳細を確認
2. [使用例](examples.md) で実際の使い方を学習
3. 実際のプロジェクトで試用

## サポート

問題が解決しない場合：

- [GitHub Issues](https://github.com/yourusername/agentic-dev-tools/issues) で質問
- [Discussions](https://github.com/yourusername/agentic-dev-tools/discussions) で議論

## 参考資料

- [Claude Code 公式ドキュメント](https://docs.anthropic.com/claude-code)
- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk)
