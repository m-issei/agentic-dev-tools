# Test Workflow スキル

## 概要
このスキルは、テスト実行と修正のプロセス（ステップ10-12）を実行します。実装されたコードに対してテストを実行し、失敗したテストを修正して、すべてのテストが成功するまで繰り返します。

## 前提条件
- 実装が完了していること
- `package.json` にテストスクリプトが定義されていること（または作成する）

## 実行フロー

### ステップ10: テスト実行

#### 10.1 テスト環境の確認

1. **package.jsonの確認**
   ```
   Read tool: package.json
   ```
   - テストフレームワークの確認
   - テストスクリプトの確認

2. **テストフレームワークの検出**
   - **Jest**: `jest.config.js` または `package.json` の `jest` フィールド
   - **Vitest**: `vitest.config.ts`
   - **Mocha**: `.mocharc.json`
   - **Playwright**: `playwright.config.ts`
   - **Cypress**: `cypress.config.ts`

3. **テストファイルの確認**
   ```
   Glob tool:
   - **/*.test.ts
   - **/*.test.tsx
   - **/*.spec.ts
   - **/*.spec.tsx
   - tests/**/*
   - e2e/**/*
   ```

#### 10.2 テストの種類と優先順位

**優先順位1: 単体テスト（Unit Tests）**
- 個別の関数・コンポーネントのテスト
- 実行速度が速い
- 問題の特定が容易

**優先順位2: 統合テスト（Integration Tests）**
- 複数のモジュール間の連携テスト
- APIエンドポイントのテスト

**優先順位3: E2Eテスト（End-to-End Tests）**
- ユーザー視点での動作確認
- 実行時間が長い
- 環境依存が多い

#### 10.3 テストが存在しない場合の対応

**テストファイルが0件の場合:**

1. **実装記録からテストケースを取得**
   - `.tasks/task-[timestamp].md` を読み込み
   - 各タスクの「テストケース」セクションを抽出

2. **テストファイルの作成**

**単体テストの例（Jest/Vitest）:**
```typescript
// src/utils/auth.test.ts
import { describe, it, expect } from 'vitest';
import { validateEmail, hashPassword } from './auth';

describe('auth utilities', () => {
  describe('validateEmail', () => {
    it('正常なメールアドレスを受け入れる', () => {
      expect(validateEmail('test@example.com')).toBe(true);
      expect(validateEmail('user+tag@domain.co.jp')).toBe(true);
    });

    it('不正なメールアドレスを拒否する', () => {
      expect(validateEmail('')).toBe(false);
      expect(validateEmail('invalid')).toBe(false);
      expect(validateEmail('@example.com')).toBe(false);
      expect(validateEmail('user@')).toBe(false);
    });

    it('特殊文字を適切に処理する', () => {
      expect(validateEmail('user"@example.com')).toBe(false);
      expect(validateEmail('user<script>@example.com')).toBe(false);
    });
  });

  describe('hashPassword', () => {
    it('パスワードをハッシュ化する', async () => {
      const password = 'securePassword123';
      const hash = await hashPassword(password);

      expect(hash).not.toBe(password);
      expect(hash).toHaveLength(60); // bcryptのハッシュ長
    });

    it('同じパスワードでも異なるハッシュを生成する', async () => {
      const password = 'securePassword123';
      const hash1 = await hashPassword(password);
      const hash2 = await hashPassword(password);

      expect(hash1).not.toBe(hash2);
    });
  });
});
```

**E2Eテストの例（Playwright）:**
```typescript
// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('ログイン機能', () => {
  test('正常なログイン', async ({ page }) => {
    await page.goto('/login');

    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'password123');
    await page.click('button[type="submit"]');

    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('h1')).toContainText('ダッシュボード');
  });

  test('不正な認証情報でログイン失敗', async ({ page }) => {
    await page.goto('/login');

    await page.fill('input[name="email"]', 'wrong@example.com');
    await page.fill('input[name="password"]', 'wrongpassword');
    await page.click('button[type="submit"]');

    await expect(page.locator('.error-message')).toContainText(
      'メールアドレスまたはパスワードが正しくありません'
    );
  });

  test('バリデーションエラー表示', async ({ page }) => {
    await page.goto('/login');

    await page.click('button[type="submit"]');

    await expect(page.locator('.error-message')).toContainText(
      'メールアドレスを入力してください'
    );
  });
});
```

3. **テスト設定ファイルの作成（必要な場合）**

**vitest.config.ts:**
```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/test/',
      ],
    },
  },
});
```

#### 10.4 テストの実行

**1. 単体テストの実行**
```bash
Bash tool:
npm test
# または
npm run test:unit
# または
npx vitest run
```

**2. E2Eテストの実行**
```bash
Bash tool:
npm run test:e2e
# または
npx playwright test
# または
npx cypress run
```

**3. カバレッジの取得**
```bash
Bash tool:
npm test -- --coverage
```

#### 10.5 テスト結果の分析

**成功時の出力例:**
```
✓ src/utils/auth.test.ts (8 tests) 245ms
  ✓ auth utilities (8)
    ✓ validateEmail (3)
      ✓ 正常なメールアドレスを受け入れる
      ✓ 不正なメールアドレスを拒否する
      ✓ 特殊文字を適切に処理する
    ✓ hashPassword (2)
      ✓ パスワードをハッシュ化する
      ✓ 同じパスワードでも異なるハッシュを生成する

Test Files  1 passed (1)
     Tests  8 passed (8)
  Start at  14:30:25
  Duration  1.24s
```

**失敗時の出力例:**
```
✗ src/api/auth.test.ts (3 tests | 1 failed) 342ms
  ✓ login API (2)
    ✓ 正常なログインで200とトークンを返す
    ✗ 不正な認証情報で401を返す
      AssertionError: expected 500 to equal 401
        at auth.test.ts:25:32
    ✓ バリデーションエラーで400を返す

Test Files  1 failed (1)
     Tests  1 failed | 2 passed (3)
```

#### 10.6 テスト結果の記録
`.tasks/test-result-[タイムスタンプ].md` に保存：

```markdown
# テスト結果

**実行日時**: YYYY-MM-DD HH:mm:ss
**実行コマンド**: npm test

---

## 📊 テストサマリー
- **総テスト数**: N件
- **成功**: ✅ N件
- **失敗**: ❌ N件
- **スキップ**: ⏭️ N件
- **実行時間**: N秒

### テストスイート
- **総ファイル数**: N件
- **成功**: N件
- **失敗**: N件

---

## ✅ 成功したテスト

### `src/utils/auth.test.ts` (8/8)
- ✅ validateEmail: 正常なメールアドレスを受け入れる (45ms)
- ✅ validateEmail: 不正なメールアドレスを拒否する (32ms)
- ✅ validateEmail: 特殊文字を適切に処理する (28ms)
- ✅ hashPassword: パスワードをハッシュ化する (120ms)
- ✅ hashPassword: 同じパスワードでも異なるハッシュを生成する (125ms)
- ✅ comparePassword: 正しいパスワードでtrueを返す (110ms)
- ✅ comparePassword: 間違ったパスワードでfalseを返す (105ms)
- ✅ generateToken: JWTトークンを生成する (50ms)

---

## ❌ 失敗したテスト

### `src/api/auth.test.ts` (2/3)

#### ❌ テスト: 不正な認証情報で401を返す
**ファイル**: `src/api/auth.test.ts:20`
**実行時間**: 250ms

**エラー内容**:
```
AssertionError: expected 500 to equal 401

Expected: 401
Received: 500

  at auth.test.ts:25:32
  at processTicksAndRejections (node:internal/process/task_queues:95:5)
```

**テストコード**:
```typescript
it('不正な認証情報で401を返す', async () => {
  const response = await request(app)
    .post('/api/auth/login')
    .send({ email: 'wrong@example.com', password: 'wrong' });

  expect(response.status).toBe(401); // ← ここで失敗
  expect(response.body.error).toBe('Invalid credentials');
});
```

**原因分析**:
1. **期待**: 不正な認証情報で401 Unauthorizedを返す
2. **実際**: 500 Internal Server Errorを返している
3. **推測される原因**:
   - エラーハンドリングが不適切
   - データベースクエリでエラーが発生している可能性
   - try-catchが不足している

**関連コード**: `src/api/auth.ts:45-60`

**修正方針**:
```typescript
// 現在（推測）
export async function login(email: string, password: string) {
  const user = await db.findUserByEmail(email); // エラーが発生
  if (!user || !await comparePassword(password, user.password)) {
    throw new Error('Invalid credentials'); // 500になる
  }
  return generateToken(user);
}

// 修正案
export async function login(email: string, password: string) {
  try {
    const user = await db.findUserByEmail(email);
    if (!user || !await comparePassword(password, user.password)) {
      throw new UnauthorizedError('Invalid credentials'); // 401
    }
    return generateToken(user);
  } catch (error) {
    if (error instanceof UnauthorizedError) {
      throw error;
    }
    logger.error('Login failed', { error, email });
    throw new InternalServerError('Login failed');
  }
}
```

---

### `e2e/checkout.spec.ts` (3/4)

#### ❌ テスト: 決済処理の完了
**ファイル**: `e2e/checkout.spec.ts:45`
**実行時間**: 5.2s

**エラー内容**:
```
TimeoutError: Timeout 5000ms exceeded waiting for element 'text=注文完了'
```

**原因分析**:
- 決済APIのレスポンスが遅い可能性
- 要素のセレクタが間違っている可能性
- 非同期処理の待機が不足

**修正方針**:
1. タイムアウトを延長
2. より確実なセレクタを使用
3. APIモックの検討

---

## ⏭️ スキップされたテスト

### `src/features/payment.test.ts` (0/5)
**理由**: `test.skip()` が使用されている
**コメント**: "Payment integration not ready"

---

## 📈 カバレッジ

### 全体
- **ライン**: 75.4% (520/690)
- **ブランチ**: 68.2% (120/176)
- **関数**: 82.1% (92/112)
- **ステートメント**: 74.8% (518/692)

### ファイル別

#### 良好なカバレッジ (80%以上)
- `src/utils/auth.ts`: 95.2%
- `src/utils/validation.ts`: 88.7%
- `src/components/LoginForm.tsx`: 82.1%

#### 改善が必要 (80%未満)
- `src/api/auth.ts`: 65.4% ⚠️
- `src/api/payment.ts`: 45.2% ⚠️
- `src/services/notification.ts`: 38.9% ❌

### カバレッジされていないコード

#### `src/api/auth.ts`
```typescript
// 行52-58: エラーハンドリング部分がテストされていない
} catch (error) {
  if (error instanceof TokenExpiredError) {
    throw new UnauthorizedError('Token expired');
  }
  throw error;
}
```

#### `src/api/payment.ts`
```typescript
// 行120-135: リトライロジックがテストされていない
for (let i = 0; i < MAX_RETRIES; i++) {
  try {
    return await processPayment(data);
  } catch (error) {
    if (i === MAX_RETRIES - 1) throw error;
    await delay(RETRY_DELAY * (i + 1));
  }
}
```

---

## 🎯 修正が必要な項目

### 優先度: 高
1. ❌ `src/api/auth.test.ts`: 不正な認証情報のテスト
   - 推定修正時間: 15分
   - 影響: 認証システム全体

2. ❌ `e2e/checkout.spec.ts`: 決済処理のテスト
   - 推定修正時間: 30分
   - 影響: E2Eテスト全体

### 優先度: 中
3. ⚠️ カバレッジ不足: `src/api/auth.ts`
   - 推定修正時間: 30分
   - 目標: 80%以上

4. ⚠️ カバレッジ不足: `src/api/payment.ts`
   - 推定修正時間: 1時間
   - 目標: 80%以上

### 優先度: 低
5. ⏭️ スキップされたテスト: `src/features/payment.test.ts`
   - 理由の明確化が必要

---

## 次のステップ
1. 失敗したテストの修正
2. カバレッジ不足箇所のテスト追加
3. 再テスト実行

---
**テスト完了**: ❌ 修正が必要（N件の失敗）
```

### ステップ11: テスト失敗の修正

#### 11.1 失敗の分類

**タイプ1: コードのバグ**
- 実装コードに問題がある
- 修正: 実装コードを直す

**タイプ2: テストのバグ**
- テストコードに問題がある
- 修正: テストコードを直す

**タイプ3: 仕様の誤解**
- 期待値が間違っている
- 修正: 仕様を確認して調整

**タイプ4: 環境依存**
- タイムアウト、非同期処理等
- 修正: テスト設定を調整

#### 11.2 修正プロセス

**各失敗テストごとに:**

1. **原因の特定**
   - エラーメッセージを分析
   - スタックトレースを確認
   - 関連コードを読む

2. **修正方針の決定**
   - 実装コードを修正すべきか
   - テストコードを修正すべきか
   - 設定を調整すべきか

3. **修正の実施**

**例1: 実装コードのバグ修正**
```typescript
// src/api/auth.ts

// 修正前
export async function login(email: string, password: string) {
  const user = await db.findUserByEmail(email);
  if (!user || !await comparePassword(password, user.password)) {
    throw new Error('Invalid credentials'); // 500エラーになる
  }
  return generateToken(user);
}

// 修正後
export async function login(email: string, password: string) {
  try {
    const user = await db.findUserByEmail(email);
    if (!user || !await comparePassword(password, user.password)) {
      throw new UnauthorizedError('Invalid credentials'); // 401エラー
    }
    return generateToken(user);
  } catch (error) {
    if (error instanceof UnauthorizedError) {
      throw error;
    }
    logger.error('Login error', { error, email });
    throw new InternalServerError('An error occurred during login');
  }
}
```

**例2: テストコードの修正**
```typescript
// e2e/checkout.spec.ts

// 修正前
test('決済処理の完了', async ({ page }) => {
  await page.click('button[type="submit"]');
  await expect(page.locator('text=注文完了')).toBeVisible(); // タイムアウト
});

// 修正後
test('決済処理の完了', async ({ page }) => {
  await page.click('button[type="submit"]');

  // APIレスポンスを待つ
  await page.waitForResponse(
    response => response.url().includes('/api/orders') && response.status() === 201
  );

  // より長いタイムアウトで要素を待つ
  await expect(page.locator('[data-testid="order-success"]'))
    .toBeVisible({ timeout: 10000 });
});
```

**例3: モックの追加**
```typescript
// src/api/payment.test.ts

import { vi } from 'vitest';
import { processPayment } from './payment';
import * as stripeModule from '../services/stripe';

// 外部APIをモック
vi.mock('../services/stripe', () => ({
  createPaymentIntent: vi.fn(),
}));

describe('processPayment', () => {
  it('正常な決済処理', async () => {
    // モックの設定
    vi.mocked(stripeModule.createPaymentIntent).mockResolvedValue({
      id: 'pi_123',
      status: 'succeeded',
    });

    const result = await processPayment({
      amount: 1000,
      currency: 'jpy',
    });

    expect(result.status).toBe('succeeded');
    expect(stripeModule.createPaymentIntent).toHaveBeenCalledTimes(1);
  });
});
```

4. **修正の記録**

#### 11.3 カバレッジ不足への対応

**不足しているテストを追加:**

```typescript
// src/api/auth.test.ts に追加

describe('error handling', () => {
  it('トークン期限切れで401を返す', async () => {
    const expiredToken = generateExpiredToken();

    const response = await request(app)
      .get('/api/user/profile')
      .set('Authorization', `Bearer ${expiredToken}`);

    expect(response.status).toBe(401);
    expect(response.body.error).toBe('Token expired');
  });

  it('データベースエラーで500を返す', async () => {
    vi.mocked(db.findUserByEmail).mockRejectedValue(
      new Error('Database connection failed')
    );

    const response = await request(app)
      .post('/api/auth/login')
      .send({ email: 'test@example.com', password: 'password' });

    expect(response.status).toBe(500);
  });
});
```

#### 11.4 修正記録の保存
`.tasks/test-fix-[タイムスタンプ].md` に保存：

```markdown
# テスト修正記録

**修正日時**: YYYY-MM-DD HH:mm:ss
**対象テスト結果**: test-result-[timestamp].md

---

## 📊 修正サマリー
- 失敗テスト: N件 → N件修正完了
- カバレッジ改善: 75.4% → 85.2%

---

## ✅ 修正内容

### 修正1: 認証エラーのステータスコード
**テスト**: `src/api/auth.test.ts` - 不正な認証情報で401を返す
**原因**: 実装コードでErrorクラスを使用していたため500エラーになっていた

**修正ファイル**: `src/api/auth.ts`
**修正内容**:
```typescript
// 修正前
throw new Error('Invalid credentials');

// 修正後
throw new UnauthorizedError('Invalid credentials');
```

**検証**: ✅ テスト成功

---

### 修正2: E2Eテストのタイムアウト
**テスト**: `e2e/checkout.spec.ts` - 決済処理の完了
**原因**: APIレスポンス待機とタイムアウト設定の不足

**修正ファイル**: `e2e/checkout.spec.ts`
**修正内容**:
- APIレスポンスの明示的な待機を追加
- タイムアウトを5秒から10秒に延長
- より確実なセレクタに変更

**検証**: ✅ テスト成功

---

### 修正3: カバレッジ改善 - エラーハンドリング
**ファイル**: `src/api/auth.test.ts`
**追加テスト**:
1. トークン期限切れのテスト
2. データベースエラーのテスト
3. バリデーションエラーのテスト

**カバレッジ**: 65.4% → 88.9% (+23.5%)

---

## 📈 改善結果

### テスト成功率
- 修正前: 85.7% (24/28)
- 修正後: 100% (28/28) ✅

### カバレッジ
- 修正前: 75.4%
- 修正後: 85.2% (+9.8%)

### ファイル別カバレッジ改善
- `src/api/auth.ts`: 65.4% → 88.9%
- `src/api/payment.ts`: 45.2% → 78.3%

---

## 次のステップ
1. 再テスト実行
2. すべてのテストが成功することを確認
```

### ステップ12: 再テスト

#### 12.1 全テストの再実行

```bash
Bash tool:
# 単体テスト
npm test

# E2Eテスト
npm run test:e2e

# カバレッジ付き
npm test -- --coverage
```

#### 12.2 結果の確認

**成功時:**
```markdown
# ✅ テスト完了

**実行日時**: YYYY-MM-DD HH:mm:ss

## テストサマリー
- 総テスト数: 28件
- 成功: ✅ 28件 (100%)
- 失敗: ❌ 0件
- 実行時間: 15.3秒

## カバレッジ
- ライン: 85.2% ✅
- ブランチ: 78.9% ✅
- 関数: 88.4% ✅
- ステートメント: 84.7% ✅

すべてのテストが成功しました。実装は完了です。

## 次のステップ
1. 変更内容をコミット
2. プルリクエストを作成
3. デプロイ準備

---
✨ テストが正常に完了しました
```

**一部失敗時:**
- ステップ11に戻る
- 繰り返し上限（3回）を超えた場合はエスカレーション

#### 12.3 繰り返し制御

- **1回目の再テスト**: 全テスト実行
- **2回目の再テスト**: 修正箇所に関連するテストを重点実行
- **3回目の再テスト**: ユーザーにエスカレーション

**3回でも解決しない場合:**
```markdown
# ⚠️ テスト修正上限に達しました

修正を3回繰り返しましたが、以下のテストが失敗し続けています:

## 未解決の失敗
### テスト: [テスト名]
- **試した修正**:
  1. [修正内容1]
  2. [修正内容2]
  3. [修正内容3]
- **課題**: [なぜ解決できないか]
- **推奨**: [どうするべきか]

ユーザーの判断を仰ぎます:
1. このまま進める（リスクあり）
2. 手動で修正する
3. テストをスキップする（非推奨）
4. 仕様を見直す
```

## 完了時の出力

```markdown
# 🧪 テストワークフロー完了レポート

**完了日時**: YYYY-MM-DD HH:mm:ss

---

## 実行サマリー
- テスト実行回数: N回
- 修正回数: N回
- 最終ステータス: ✅ すべて成功

---

## テスト結果

### 全体
- **総テスト数**: 28件
- **成功**: ✅ 28件 (100%)
- **失敗**: ❌ 0件
- **実行時間**: 15.3秒

### テストスイート
- **単体テスト**: 18件 ✅
- **統合テスト**: 6件 ✅
- **E2Eテスト**: 4件 ✅

---

## カバレッジ

### 全体スコア: 85.2% ✅
- **ライン**: 85.2% (588/690)
- **ブランチ**: 78.9% (139/176)
- **関数**: 88.4% (99/112)
- **ステートメント**: 84.7% (586/692)

### ファイル別カバレッジ（80%以上）
- ✅ `src/utils/auth.ts`: 88.9%
- ✅ `src/utils/validation.ts`: 88.7%
- ✅ `src/api/auth.ts`: 88.9%
- ✅ `src/api/user.ts`: 82.4%
- ✅ `src/components/LoginForm.tsx`: 82.1%

### 改善されたファイル
- `src/api/auth.ts`: 65.4% → 88.9% (+23.5%)
- `src/api/payment.ts`: 45.2% → 78.3% (+33.1%)

---

## 生成されたドキュメント
- **テスト結果**: `.tasks/test-result-[timestamp].md` (x N回)
- **修正記録**: `.tasks/test-fix-[timestamp].md` (x N回)

---

## 次のアクション

### 推奨: コミットとプルリクエスト
```bash
git add .
git commit -m "実装完了: [機能名]

- タスクリスト: .tasks/task-[timestamp].md
- テスト: すべて成功 (28/28)
- カバレッジ: 85.2%

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"

git push origin feature-branch
gh pr create
```

### オプション: 追加の確認
1. パフォーマンステスト
2. セキュリティスキャン
3. アクセシビリティチェック

---
✨ テストワークフローが正常に完了しました
```

## エラーハンドリング

### テスト環境が整っていない
```markdown
⚠️ テスト環境のセットアップが必要です

## 不足している項目
- [ ] テストフレームワーク（推奨: Vitest）
- [ ] E2Eツール（推奨: Playwright）

## セットアップ方法
```bash
npm install -D vitest @vitest/ui jsdom
npm install -D @playwright/test
```

自動でセットアップしますか？ [Y/n]
```

### テストファイルが存在しない
```markdown
⚠️ テストファイルが見つかりません

テストファイルを自動生成します。
```

## 使用するツール
- **Bash**: テスト実行
- **Read**: テスト結果・設定ファイル読み込み
- **Write**: テストファイル・結果記録作成
- **Edit**: 実装コード・テストコード修正
- **Glob**: テストファイル検索
- **Task**: 必要に応じてエージェント起動

## 注意事項
- すべての出力は日本語
- テストは確実に実行（環境依存を最小化）
- カバレッジは80%以上を目標
- 失敗原因を明確に分析
- セキュリティとパフォーマンスのテストも重視
