# サンプルプロジェクト

このディレクトリは、Agentic Dev Tools を試すためのサンプルプロジェクトです。

## 使い方

1. このディレクトリに移動：
   ```bash
   cd examples/sample-project
   ```

2. テンプレートをコピー：
   ```bash
   mkdir -p docs
   cp ../../templates/coding-rules.md docs/
   cp ../../templates/review-checklist.md docs/
   mkdir -p .tasks
   ```

3. Claude Code を起動：
   ```bash
   claude-code
   ```

4. サンプル機能を追加：
   ```
   /dev-workflow シンプルなTODOリスト機能を追加してください。
   以下の要件を満たすこと：
   - タイトルと説明を持つTODOアイテム
   - 追加・削除・完了機能
   - ローカルストレージに保存
   ```

## サンプル実装例

この例では、TODOリスト機能が自動的に実装されます：

### 生成されるファイル例

```
src/
├── components/
│   ├── TodoList.tsx
│   ├── TodoItem.tsx
│   └── TodoForm.tsx
├── hooks/
│   └── useTodos.ts
├── types/
│   └── todo.ts
└── utils/
    └── storage.ts

tests/
├── components/
│   ├── TodoList.test.tsx
│   └── TodoItem.test.tsx
└── hooks/
    └── useTodos.test.ts
```

### タスクリスト

`.tasks/task-[timestamp].md` に詳細なタスクリストが生成されます。

### テスト結果

`.tasks/test-result-[timestamp].md` にテスト結果が記録されます。

## 次のステップ

1. 生成されたコードを確認
2. `.tasks/` 内のドキュメントを読む
3. 実際のプロジェクトで試す

## ヒント

- 小さな機能から始めてください
- 生成されたタスクリストを必ず確認しましょう
- レビュー結果から学習しましょう
