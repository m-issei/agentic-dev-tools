# Dev Workflow Auto スキル（完全自動版）

## 概要
タスク計画→実装→テストを**完全自動で実行**するスキル。
通常の `/dev-workflow` より自動化を強化し、中間報告を最小限にします。

## 通常版との違い

### `/dev-workflow`（通常版）
- 各フェーズの完了を報告
- 繰り返し上限: 3回
- エラー時: ユーザーに判断を仰ぐ

### `/dev-auto`（完全自動版）
- 最終結果のみ報告
- 繰り返し上限: 10回
- エラー時: 自動で代替案を試行
- 完了時: 自動コミット（オプション）

## 使用方法

```bash
/dev-auto ログイン機能を追加してください
```

**実行中の表示**:
```
🚀 完全自動ワークフローを開始...
⏳ 処理中... (Phase 1/3: タスク計画)
⏳ 処理中... (Phase 2/3: 実装)
⏳ 処理中... (Phase 3/3: テスト)
✨ 完了！
```

**最後に完了レポートのみ表示**:
```markdown
# ✨ 開発完了レポート

## 成果
- 機能: ログイン機能
- 変更ファイル: 15件
- テスト: 28/28 成功 ✅
- カバレッジ: 87.3% ✅

## 所要時間
- タスク計画: 2分
- 実装: 8分
- テスト: 3分
- 合計: 13分

## 自動コミット
✓ コミット完了: feat: Add login functionality
✓ ブランチ: feature/login

## ドキュメント
- タスクリスト: .tasks/task-20260205-143025.md
- 実装記録: .tasks/implementation-20260205-144530.md
- テスト結果: .tasks/test-result-20260205-150215.md

次のステップ: git push origin feature/login
```

## 実行フロー

### Phase 1: タスク計画（自動・サイレント）

**サイレント実行**:
1. **プロジェクト仕様とルールの読み込み**
   - 必須: `docs/coding-rules.md`, `docs/review-checklist.md`
   - 条件付き: `SYSTEM-SPEC.md` / `docs/system-spec.md` / `.claude/system-spec.md`
     - 新機能追加、データモデル変更、API変更などの場合に読み込み
     - バグ修正、UI微調整などの場合はスキップ
   - 判断結果を簡潔に記録（画面出力なし、ファイルに保存）
2. タスクリスト作成
3. レビュー → 修正 → 再レビュー
4. 最大10回繰り返し（通常版は3回）
5. ファイルに保存のみ、画面出力なし

**進捗表示のみ**:
```
⏳ Phase 1/3: タスク計画中... (レビュー回数: 2/10)
```

### Phase 2: 実装（自動・サイレント）

**サイレント実行**:
1. タスクに従って実装
2. コードレビュー → 修正 → 再レビュー
3. 最大10回繰り返し
4. ファイルに保存のみ、画面出力なし

**進捗表示のみ**:
```
⏳ Phase 2/3: 実装中... (タスク: 3/5, レビュー回数: 1/10)
```

### Phase 3: テスト（自動・サイレント）

**サイレント実行**:
1. テスト実行
2. 失敗修正 → 再テスト
3. 最大10回繰り返し
4. ファイルに保存のみ、画面出力なし

**進捗表示のみ**:
```
⏳ Phase 3/3: テスト中... (成功: 24/28, 修正回数: 2/10)
```

## エラーハンドリング（強化版）

### 繰り返し上限に達した場合

**通常版**: ユーザーに判断を仰ぐ

**自動版**: 以下を自動実行
1. **エラーパターン分析**
   - 過去の成功例を検索
   - 類似問題の解決策を参照

2. **代替アプローチ自動試行**
   ```
   試行1: 標準的なアプローチ
   試行2: より保守的なアプローチ
   試行3: より積極的なアプローチ
   ...
   試行10: 最小限の実装で動作させる
   ```

3. **環境問題の自動修正**
   - タイムアウト値を自動調整
   - モック設定を自動最適化
   - 依存関係を自動確認

4. **それでも失敗する場合**
   - 現在の状態を保存
   - 部分的な成功でも完了レポート作成
   - ユーザーに詳細なエラーレポート提示

### テストが繰り返し失敗する場合

**自動対処**:
1. **環境依存チェック**
   ```bash
   # タイムアウト値を自動で2倍に
   # モックのセットアップを自動修正
   # 非同期処理の待機時間を自動調整
   ```

2. **テストの自動修正**
   - セレクタを自動で複数パターン試行
   - タイミング問題を自動解決
   - フレーキーテストを自動安定化

## 完了時の自動処理

### 1. ファイルの整理

```markdown
.tasks/
├── task-[timestamp].md
├── review-[timestamp].md (複数回分)
├── implementation-[timestamp].md
├── code-review-[timestamp].md (複数回分)
├── test-result-[timestamp].md (複数回分)
└── summary-[timestamp].md （自動生成サマリー）
```

### 2. 自動コミット（オプション）

デフォルトで有効。無効にするには `AUTO_COMMIT=false` を設定。

```bash
# 自動実行
git add .
git commit -m "feat: [機能名]

- タスク数: N件
- 変更ファイル: N件
- テスト: すべて成功 (N/N)
- カバレッジ: N%
- レビュー回数: タスク N回, コード N回
- テスト修正回数: N回

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

### 3. ブランチの自動作成（オプション）

`AUTO_BRANCH=true` で有効化：

```bash
# 機能名から自動生成
git checkout -b feature/login-functionality
```

### 4. 完了通知（オプション）

`NOTIFY=true` で有効化：

```bash
# macOS通知を表示
osascript -e 'display notification "開発ワークフローが完了しました" with title "Agentic Dev Tools"'
```

## 設定

### 環境変数

```bash
# ~/.bashrc または ~/.zshrc に追加

# 自動コミット（デフォルト: true）
export AGENTIC_AUTO_COMMIT=true

# 自動ブランチ作成（デフォルト: false）
export AGENTIC_AUTO_BRANCH=false

# 完了通知（デフォルト: false）
export AGENTIC_NOTIFY=false

# 繰り返し上限（デフォルト: 10）
export AGENTIC_MAX_RETRIES=10

# 進捗表示（デフォルト: minimal）
export AGENTIC_PROGRESS=minimal  # none, minimal, verbose
```

### プロジェクト設定

`.agentic.config.json` をプロジェクトルートに作成：

```json
{
  "autoCommit": true,
  "autoBranch": true,
  "notify": true,
  "maxRetries": 10,
  "progress": "minimal",
  "branchPrefix": "feature/",
  "commitTemplate": "feat: {title}\n\n{details}"
}
```

## 完了レポート

最後に表示される完了レポート：

```markdown
# ✨ 開発完了レポート

**完了時刻**: 2026-02-05 15:30:45
**所要時間**: 13分25秒

---

## 📊 実行サマリー

### Phase 1: タスク計画
- ステータス: ✅ 完了
- タスク数: 5件
- レビュー回数: 2回
- 所要時間: 2分15秒

### Phase 2: 実装
- ステータス: ✅ 完了
- 変更ファイル: 15件（新規: 8件, 変更: 7件）
- レビュー回数: 3回
- 所要時間: 8分30秒
- コード品質スコア: 95/100 ✅

### Phase 3: テスト
- ステータス: ✅ 完了
- テスト数: 28件（すべて成功）
- カバレッジ: 87.3%
- 修正回数: 2回
- 所要時間: 2分40秒

---

## 🎯 成果物

### 実装した機能
ログイン機能（JWT認証）

### 新規作成ファイル (8件)
- src/types/auth.ts
- src/api/auth/login.ts
- src/components/auth/LoginForm.tsx
- src/hooks/useAuth.ts
- src/utils/jwt.ts
- tests/api/auth.test.ts
- tests/components/LoginForm.test.tsx
- tests/hooks/useAuth.test.ts

### 変更ファイル (7件)
- src/api/routes.ts
- src/App.tsx
- package.json
- ...

---

## 📈 品質指標

- **コード品質**: 95/100 ✅
- **セキュリティ**: 98/100 ✅
- **パフォーマンス**: 92/100 ✅
- **可読性**: 95/100 ✅
- **テストカバレッジ**: 87.3% ✅

---

## 🔄 Git操作

✅ **自動コミット完了**
- コミットハッシュ: a1b2c3d
- メッセージ: feat: Add login functionality

✅ **ブランチ作成完了**
- ブランチ: feature/login-functionality

---

## 📝 生成ドキュメント

- タスクリスト: .tasks/task-20260205-143025.md
- レビュー履歴: .tasks/review-*.md (2件)
- 実装記録: .tasks/implementation-20260205-144530.md
- コードレビュー: .tasks/code-review-*.md (3件)
- テスト結果: .tasks/test-result-*.md (2件)
- サマリー: .tasks/summary-20260205-153045.md

---

## 🚀 次のステップ

### 推奨アクション
```bash
# リモートにプッシュ
git push origin feature/login-functionality

# プルリクエスト作成
gh pr create --title "feat: Add login functionality" --body "$(cat .tasks/summary-20260205-153045.md)"
```

### オプション
- 実装内容の確認
- 手動テストの実施
- ドキュメントの確認

---

✨ **自動ワークフローが正常に完了しました**
```

## 使用上の注意

### 自動コミットについて
- 自動コミット前に必ず内容を確認することを推奨
- 重要なプロジェクトでは `AUTO_COMMIT=false` を推奨

### 失敗時の対応
- 10回の試行後も失敗する場合、部分的な成果が保存されます
- `.tasks/` 内のドキュメントで進捗を確認できます

### 推奨される使用場面
- ✅ 新機能の追加
- ✅ バグ修正
- ✅ リファクタリング
- ⚠️ 大規模な変更（段階的に実行推奨）
- ❌ 本番環境への直接デプロイ

## 通常版への切り替え

より慎重に進めたい場合は通常版を使用：

```bash
# 通常版（各フェーズで報告あり）
/dev-workflow ログイン機能を追加

# 自動版（最終結果のみ）
/dev-auto ログイン機能を追加
```

## トラブルシューティング

### 自動コミットが動作しない
```bash
# Git設定を確認
git config user.name
git config user.email

# 未設定の場合
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 繰り返し上限に達する
- より小さな単位に分割して実行
- または通常版で手動確認しながら進める

## まとめ

`/dev-auto` スキルは：
- ✅ 完全自動実行
- ✅ 中間報告最小限
- ✅ エラー自動対処
- ✅ 自動コミット対応
- ✅ 最大10回まで自動修正

**最も自動化されたワークフロー**を提供します。
