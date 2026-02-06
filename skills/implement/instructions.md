# Implement スキル

## 概要
このスキルは、実装とコードレビューのプロセス（ステップ6-9）を実行します。承認されたタスクリストに従ってコードを実装し、レビューを経て品質を保証します。

## 前提条件
- `.tasks/task-[timestamp].md` にタスクリストが存在すること
- タスクリストがレビュー承認済みであること

## 実行フロー

### ステップ6: 実装

#### 6.1 タスクリストの読み込み
1. `.tasks/` ディレクトリから最新のタスクリストを取得
2. タスクリストが複数ある場合：
   - 最新のタイムスタンプのファイルを使用
   - ユーザーに確認を求める

3. タスクリストが存在しない場合：
   ```markdown
   ⚠️ タスクリストが見つかりません

   以下のいずれかを実行してください：
   1. `/task-plan` でタスクリストを作成
   2. 既存のタスクリストファイルパスを指定
   ```

#### 6.2 実装環境の準備

1. **コーディング規約の確認**
   - `docs/coding-rules.md` を読み込む
   - 既存コードのスタイルを分析

2. **システム仕様の条件付き読み込み**

   **ファイルの探索**（優先順位順）:
   - `SYSTEM-SPEC.md` (プロジェクトルート)
   - `docs/system-spec.md`
   - `.claude/system-spec.md`

   **読み込むべきケース**:
   - ✅ 新機能の追加
   - ✅ データモデルやスキーマの変更
   - ✅ API の追加・変更
   - ✅ 複数のコンポーネントにまたがる変更
   - ✅ システム横断的な機能の実装

   **スキップ可能なケース**:
   - ❌ 単純なバグ修正
   - ❌ UIの微調整
   - ❌ 限定的なリファクタリング

   **判断プロセス**:
   - タスクリストの内容を分析
   - 上記の基準に基づいて判断
   - 判断結果を簡潔に報告（例: 「新機能追加のため、SYSTEM-SPEC.md を読み込みます」）

   **活用方法**:
   - 既存のデータモデルとの整合性確保
   - API設計の一貫性保持
   - ビジネスルールの遵守
   - 命名規則の統一

3. **必要なツール・ライブラリの確認**
   - `package.json` の確認
   - 不足しているパッケージの特定

4. **Gitの状態確認**
   ```bash
   git status
   git diff
   ```
   - 未コミットの変更があれば警告

#### 6.3 タスクの順次実装
タスクリストの順序に従って実装：

**実装ループ（各タスクごと）:**

1. **タスク開始の宣言**
   ```markdown
   ## 🔨 タスクN実装中: [タスク名]
   優先度: [高/中/低]
   推定時間: [時間]
   ```

2. **影響範囲の確認**
   - 変更が必要なファイルをリストアップ
   - 既存ファイルの場合はReadで内容確認
   - 依存関係の把握

3. **実装の実行**

   **新規ファイルの場合:**
   ```
   Write tool を使用:
   - ファイルパス: タスクリストで指定された場所
   - 内容: コーディング規約に従った実装
   ```

   **既存ファイルの変更:**
   ```
   Edit tool を使用:
   - 対象箇所を特定
   - 最小限の変更で実装
   - 既存の動作を壊さないよう注意
   ```

4. **コーディング規約の遵守**
   - 命名規則（camelCase, PascalCase等）
   - インデント・フォーマット
   - コメントスタイル
   - import/export の順序

5. **セキュリティ対策**
   - 入力値検証
   - SQLインジェクション対策（パラメータ化クエリ）
   - XSS対策（エスケープ処理）
   - CSRF対策（トークン使用）
   - 機密情報のハードコード禁止

6. **エラーハンドリング**
   ```typescript
   // 適切な例
   try {
     const result = await apiCall();
     return result;
   } catch (error) {
     logger.error('API call failed', { error, context });
     throw new ApiError('Failed to fetch data', { cause: error });
   }
   ```

7. **パフォーマンス考慮**
   - 不要なループの削除
   - メモ化の活用
   - 遅延読み込み
   - データベースクエリの最適化

8. **テスト可能な設計**
   - 依存性注入の活用
   - Pure関数の作成
   - モック可能なインターフェース

9. **コメントの追加**
   ```typescript
   /**
    * ユーザー情報を取得する
    *
    * @param userId - ユーザーID
    * @returns ユーザー情報
    * @throws {NotFoundError} ユーザーが存在しない場合
    */
   async function getUserById(userId: string): Promise<User> {
     // 実装
   }
   ```

10. **タスク完了の記録**
    ```markdown
    ✅ タスクN完了: [タスク名]
    - 実装時間: [実際の時間]
    - 変更ファイル: [ファイルリスト]
    ```

#### 6.4 実装記録の作成
`.tasks/implementation-[タイムスタンプ].md` に保存：

```markdown
# 実装記録

**実装日時**: YYYY-MM-DD HH:mm:ss
**対象タスクリスト**: task-[timestamp].md
**実装者**: implementer agent

---

## 📊 実装サマリー
- 総タスク数: N件
- 完了タスク: N件
- 未完了タスク: N件
- 実装時間: N時間

---

## ✅ 実装済みタスク

### タスク1: [タスク名]
**優先度**: 🔴 高
**推定時間**: 1時間
**実際の時間**: 1.2時間

#### 変更ファイル
1. **`src/components/LoginForm.tsx`** (新規作成)
   - 行数: 150行
   - 主な内容: ログインフォームコンポーネント

2. **`src/api/auth.ts`** (変更)
   - 変更箇所: 行42-80
   - 変更内容: ログインAPIの追加

3. **`src/types/auth.ts`** (新規作成)
   - 行数: 30行
   - 主な内容: 認証関連の型定義

#### 実装内容
[具体的に何を実装したか]

#### 技術的判断
- [実装中に行った技術的な判断]
- [タスクリストから変更した点があれば理由と共に記載]

#### セキュリティ対策
- ✅ 入力値検証実装
- ✅ XSS対策（エスケープ処理）
- ✅ CSRF トークン実装

#### パフォーマンス最適化
- ✅ メモ化実装
- ✅ 遅延読み込み

---

### タスク2: [タスク名]
...

---

## ⏸️ 未完了タスク

### タスクN: [タスク名]
**理由**: [なぜ未完了か]
**ブロッカー**: [何が問題か]
**対処方針**: [どうするべきか]

---

## 📝 実装中の気づき
1. [実装中に気づいた改善点]
2. [追加で必要になったタスク]
3. [技術的な課題]

---

## 🔄 追加で必要なタスク
1. [実装中に判明した追加タスク]
   - 優先度: [高/中/低]
   - 理由: [なぜ必要か]

---

## 📂 変更ファイル一覧
### 新規作成 (N件)
- `src/components/LoginForm.tsx`
- `src/types/auth.ts`
...

### 変更 (N件)
- `src/api/auth.ts`
- `src/App.tsx`
...

### 削除 (N件)
- `src/legacy/oldAuth.ts`
...

---

## 次のステップ
1. コードレビューの実施
2. 指摘事項の修正
3. テストの実行
```

### ステップ7: 実装レビュー

#### 7.1 レビューエージェントの起動
Task toolを使用して`code-reviewer`エージェントを起動：
```
Task tool with subagent_type: "general-purpose"
Prompt: "実装されたコードをレビューしてください。
レビュー観点: コーディング規約、セキュリティ、パフォーマンス、可読性、保守性"
```

#### 7.2 レビュー実行
以下の観点で詳細にレビュー：

**1. コーディング規約チェック**
```typescript
// ❌ 悪い例
function get_user(id: string) {
  const Data = fetchUser(id)
  return Data
}

// ✅ 良い例
function getUser(id: string): User {
  const userData = fetchUser(id);
  return userData;
}
```

- [ ] 命名規則（camelCase, PascalCase）
- [ ] インデント・フォーマット
- [ ] import文の順序
- [ ] 不要なコメント・コードの削除

**2. セキュリティチェック**

**SQLインジェクション:**
```typescript
// ❌ 危険
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ 安全
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [userId]);
```

**XSS:**
```typescript
// ❌ 危険
element.innerHTML = userInput;

// ✅ 安全
element.textContent = userInput;
// または
element.innerHTML = DOMPurify.sanitize(userInput);
```

**認証・認可:**
```typescript
// ❌ 不十分
if (user) {
  // 処理
}

// ✅ 適切
if (user && user.hasPermission('admin')) {
  // 処理
}
```

**機密情報:**
```typescript
// ❌ ハードコード
const apiKey = 'sk-1234567890abcdef';

// ✅ 環境変数
const apiKey = process.env.API_KEY;
```

**3. パフォーマンスチェック**

**不要なループ:**
```typescript
// ❌ 非効率
const ids = [];
for (let i = 0; i < users.length; i++) {
  ids.push(users[i].id);
}

// ✅ 効率的
const ids = users.map(user => user.id);
```

**メモリリーク:**
```typescript
// ❌ リークの可能性
useEffect(() => {
  const interval = setInterval(() => {}, 1000);
}, []);

// ✅ クリーンアップ
useEffect(() => {
  const interval = setInterval(() => {}, 1000);
  return () => clearInterval(interval);
}, []);
```

**4. 可読性チェック**
- [ ] 関数は単一の責任を持つか
- [ ] 変数名は意図を表しているか
- [ ] マジックナンバーを避けているか
- [ ] 複雑なロジックにコメントがあるか

**5. 保守性チェック**
- [ ] DRY原則（重複コードがないか）
- [ ] SOLID原則
- [ ] 適切な抽象化レベル
- [ ] テスト可能な設計

**6. エラーハンドリングチェック**
```typescript
// ❌ 不十分
try {
  await apiCall();
} catch (e) {
  console.log(e);
}

// ✅ 適切
try {
  await apiCall();
} catch (error) {
  logger.error('API call failed', {
    error,
    context: { userId, action: 'fetchData' }
  });
  throw new ApiError('Failed to fetch data', { cause: error });
}
```

#### 7.3 レビュー結果の保存
`.tasks/code-review-[タイムスタンプ].md` に保存：

```markdown
# コードレビュー結果

**レビュー日時**: YYYY-MM-DD HH:mm:ss
**対象実装**: implementation-[timestamp].md
**レビュアー**: code-reviewer agent

---

## 📊 レビューサマリー
- **ステータス**: ✅ 承認 / ⚠️ 要修正 / ❌ 却下
- **レビューファイル数**: N件
- **指摘件数**: Critical: N件 / Warning: N件 / Info: N件
- **推定修正時間**: N時間

---

## 🔴 Critical（必須修正）

### ファイル: `src/api/auth.ts`

#### 📍 行42-50: SQLインジェクションの脆弱性
**問題コード**:
```typescript
const query = `SELECT * FROM users WHERE email = '${email}'`;
const result = await db.query(query);
```

**問題点**:
ユーザー入力を直接SQL文字列に埋め込んでいるため、SQLインジェクション攻撃が可能です。

**影響**:
- データベースの不正アクセス
- データ改ざん・削除
- 機密情報の漏洩

**修正方法**:
```typescript
const query = 'SELECT * FROM users WHERE email = ?';
const result = await db.query(query, [email]);
```

**参考**:
- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)

---

#### 📍 行65: 機密情報のハードコード
**問題コード**:
```typescript
const secretKey = 'my-secret-key-12345';
```

**修正方法**:
```typescript
const secretKey = process.env.JWT_SECRET_KEY;
if (!secretKey) {
  throw new Error('JWT_SECRET_KEY is not configured');
}
```

---

### ファイル: `src/components/UserProfile.tsx`

#### 📍 行120: XSSの脆弱性
**問題コード**:
```typescript
<div dangerouslySetInnerHTML={{ __html: userBio }} />
```

**修正方法**:
```typescript
import DOMPurify from 'dompurify';

<div dangerouslySetInnerHTML={{
  __html: DOMPurify.sanitize(userBio)
}} />
```

---

## 🟡 Warning（推奨修正）

### ファイル: `src/utils/helper.ts`

#### 📍 行30-45: パフォーマンス改善
**問題コード**:
```typescript
function findUserById(users: User[], id: string): User | undefined {
  for (let i = 0; i < users.length; i++) {
    if (users[i].id === id) {
      return users[i];
    }
  }
  return undefined;
}
```

**提案**:
```typescript
function findUserById(users: User[], id: string): User | undefined {
  return users.find(user => user.id === id);
}
```

**理由**: より簡潔で可読性が高い

---

#### 📍 行80: メモリリークの可能性
**問題コード**:
```typescript
useEffect(() => {
  const ws = new WebSocket(url);
  ws.onmessage = handleMessage;
}, [url]);
```

**提案**:
```typescript
useEffect(() => {
  const ws = new WebSocket(url);
  ws.onmessage = handleMessage;
  return () => ws.close();
}, [url]);
```

---

## 🟢 Info（情報・提案）

### ファイル: `src/types/user.ts`

#### 型定義の改善提案
現在の型定義は機能的ですが、より厳密にできます：

```typescript
// 現在
interface User {
  role: string;
}

// 提案
interface User {
  role: 'admin' | 'user' | 'guest';
}
```

---

## ✅ 良い実装

### ファイル: `src/components/LoginForm.tsx`
- 適切なバリデーション実装
- エラーハンドリングが適切
- アクセシビリティ考慮（aria-label等）

### ファイル: `src/hooks/useAuth.ts`
- カスタムフックの適切な使用
- 依存配列が正しい
- メモ化が適切

---

## 📋 チェックリスト結果

### コーディング規約
- ✅ 命名規則に従っている
- ✅ インデント統一
- ✅ import順序正しい
- ⚠️ 一部コメント不足

### セキュリティ
- ❌ SQLインジェクション対策不足 (Critical)
- ❌ XSS対策不足 (Critical)
- ❌ 機密情報ハードコード (Critical)
- ✅ CSRF対策実装済み

### パフォーマンス
- ⚠️ ループの最適化余地あり
- ⚠️ メモリリーク可能性あり
- ✅ 不要なレンダリングなし

### 可読性
- ✅ 関数名が適切
- ✅ 変数名が明確
- ⚠️ 複雑なロジックにコメント不足

### 保守性
- ✅ DRY原則遵守
- ✅ 適切な抽象化
- ✅ テスト可能な設計

### エラーハンドリング
- ✅ 適切なtry-catch
- ✅ エラーログ記録
- ⚠️ 一部エラー型が不明確

---

## 📈 コード品質スコア
- **全体**: 65/100
- **セキュリティ**: 40/100 ⚠️
- **パフォーマンス**: 75/100
- **可読性**: 80/100
- **保守性**: 85/100

---

## 🎯 優先修正タスク
1. 🔴 **SQLインジェクション対策** (最優先)
2. 🔴 **XSS対策** (最優先)
3. 🔴 **機密情報の環境変数化** (最優先)
4. 🟡 パフォーマンス改善
5. 🟡 メモリリーク対策

---

## 次のアクション
1. Critical指摘をすべて修正
2. Warning指摘を検討・修正
3. 修正後に再レビュー実施

---
**レビュー完了**: 修正後に再レビューが必要
```

### ステップ8: 実装レビュー指摘の修正

#### 8.1 指摘事項の確認
1. ステップ7のレビュー結果を読み込む
2. 指摘がない場合：
   - 実装を承認
   - 完了レポートを生成
   - スキル終了

3. 指摘がある場合：
   - Critical指摘を優先的に対応
   - Warning指摘を検討
   - Info指摘は任意で対応

#### 8.2 修正の実施

**修正プロセス（各指摘ごと）:**

1. **指摘箇所の特定**
   - ファイルと行番号を確認
   - Readで現在のコードを確認

2. **修正コードの作成**
   - レビューの修正案を参考に
   - コーディング規約を遵守
   - 他の部分への影響を考慮

3. **Editツールで修正**
   ```
   Edit tool:
   - file_path: [対象ファイル]
   - old_string: [問題のあるコード]
   - new_string: [修正後のコード]
   ```

4. **修正の検証**
   - 文法エラーがないか確認
   - 論理エラーがないか確認
   - 他の機能への影響確認

5. **修正記録**
   ```markdown
   ✅ 修正完了: [ファイル名:行番号]
   - 指摘: [問題点]
   - 修正内容: [何を修正したか]
   ```

#### 8.3 修正履歴の記録
`.tasks/code-fix-[タイムスタンプ].md` に保存：

```markdown
# コード修正記録

**修正日時**: YYYY-MM-DD HH:mm:ss
**対象レビュー**: code-review-[timestamp].md

---

## 📊 修正サマリー
- Critical指摘: N件 → N件修正完了
- Warning指摘: N件 → N件修正完了
- Info提案: N件 → N件対応

---

## ✅ 修正内容

### 修正1: SQLインジェクション対策
**ファイル**: `src/api/auth.ts`
**行**: 42-50

**修正前**:
```typescript
const query = `SELECT * FROM users WHERE email = '${email}'`;
const result = await db.query(query);
```

**修正後**:
```typescript
const query = 'SELECT * FROM users WHERE email = ?';
const result = await db.query(query, [email]);
```

**修正理由**: SQLインジェクション対策としてパラメータ化クエリを使用

---

### 修正2: XSS対策
**ファイル**: `src/components/UserProfile.tsx`
**行**: 120

**修正前**:
```typescript
<div dangerouslySetInnerHTML={{ __html: userBio }} />
```

**修正後**:
```typescript
import DOMPurify from 'dompurify';

<div dangerouslySetInnerHTML={{
  __html: DOMPurify.sanitize(userBio)
}} />
```

**追加作業**:
- DOMPurifyパッケージの追加が必要 (`npm install dompurify`)

---

## 📝 対応しなかった指摘
### Info提案1: 型定義の厳密化
**理由**: 現在の実装で十分機能しており、将来のリファクタリングで対応予定

---

## 次のステップ
1. パッケージのインストール（必要な場合）
2. 再レビューの実施
```

### ステップ9: 再度コードレビュー

#### 9.1 修正確認
1. 修正されたコードを再度レビュー
2. 新たな問題が発生していないか確認
3. 修正が適切に行われたか確認

#### 9.2 繰り返し制御
- **1回目の再レビュー**: Critical指摘箇所を重点チェック
- **2回目の再レビュー**: 修正箇所のみチェック
- **3回目の再レビュー**: ユーザーにエスカレーション

#### 9.3 承認
すべての指摘が解決した場合：

```markdown
# ✅ 実装承認

**承認日時**: YYYY-MM-DD HH:mm:ss
**最終実装**: implementation-[timestamp].md
**レビュー回数**: N回
**修正回数**: N回

## コード品質スコア（最終）
- **全体**: 95/100 ✅
- **セキュリティ**: 95/100 ✅
- **パフォーマンス**: 90/100 ✅
- **可読性**: 95/100 ✅
- **保守性**: 95/100 ✅

## 承認コメント
すべての指摘事項が適切に修正され、コード品質基準を満たしています。
テストフェーズに進むことができます。

## 次のステップ
1. テスト実行 (`/test-workflow` スキルを使用)
2. または完全ワークフロー継続 (`/dev-workflow` で起動した場合)

---
✨ 実装が完了しました。テストを開始できます。
```

## 完了時の出力

```markdown
# 🔨 実装完了レポート

**完了日時**: YYYY-MM-DD HH:mm:ss
**対象タスクリスト**: task-[timestamp].md

---

## 実行サマリー
- 実装タスク: N件 / N件完了
- コードレビュー: N回実施
- 修正回数: N回
- 最終ステータス: ✅ 承認

---

## 成果物

### 新規作成ファイル (N件)
1. `src/components/LoginForm.tsx` (150行)
2. `src/types/auth.ts` (30行)
...

### 変更ファイル (N件)
1. `src/api/auth.ts` (50行追加)
2. `src/App.tsx` (20行変更)
...

### 削除ファイル (N件)
1. `src/legacy/oldAuth.ts`
...

---

## コード品質
- **全体スコア**: 95/100 ✅
- **セキュリティ**: 95/100 ✅
- **パフォーマンス**: 90/100 ✅
- **可読性**: 95/100 ✅
- **保守性**: 95/100 ✅

---

## 生成されたドキュメント
- **実装記録**: `.tasks/implementation-[timestamp].md`
- **コードレビュー**: `.tasks/code-review-[timestamp].md`
- **修正記録**: `.tasks/code-fix-[timestamp].md`

---

## 次のアクション

### オプション1: テストフェーズへ進む
```
/test-workflow
```

### オプション2: 実装内容を確認してからテスト
1. 変更ファイルを確認
2. 動作確認
3. `/test-workflow` でテスト開始

### オプション3: 完全ワークフローで継続
すでに `/dev-workflow` で起動している場合は自動的にテストフェーズへ進みます。

---
✨ 実装が正常に完了しました
```

## エラーハンドリング

### タスクリストが見つからない
```markdown
⚠️ エラー: タスクリストが見つかりません

`.tasks/` ディレクトリにタスクリストファイルが存在しません。

対処方法:
1. `/task-plan` スキルでタスクリストを作成
2. 既存のタスクリストファイルパスを指定
3. タスクリストを手動で作成
```

### 繰り返し上限に達した
```markdown
⚠️ レビュー上限に達しました

3回の修正でも以下の指摘が残っています:

## 未解決の指摘
1. [指摘内容]
   - 試した修正: [何を試したか]
   - 課題: [なぜ解決できないか]

ユーザーの判断を仰ぎます:
1. このまま次のフェーズに進む
2. 手動で修正する
3. 要求を見直す
```

## 使用するツール
- **Read**: ファイル読み込み
- **Write**: 新規ファイル作成
- **Edit**: ファイル編集
- **Glob**: ファイル検索
- **Grep**: コード検索
- **Task**: レビューエージェント起動
- **Bash**: Git操作（必要に応じて）

## 注意事項
- すべての出力は日本語
- セキュリティを最優先
- パフォーマンスを常に考慮
- コーディング規約を厳守
- レビューは客観的で建設的に
- 既存コードとの整合性を保つ
