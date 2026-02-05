# 使用例

このドキュメントでは、Agentic Dev Tools の実践的な使用例を紹介します。

## 例1: ログイン機能の追加

### シナリオ
既存のWebアプリケーションにログイン機能を追加します。

### 手順

#### 1. タスク計画の作成

```bash
/task-plan メールアドレスとパスワードによるログイン機能を追加してください。
JWTトークンを使用し、セキュアに実装してください。
```

#### 2. 生成されたタスクリスト

`.tasks/task-20260205-100000.md`:

```markdown
# タスクリスト: ログイン機能追加

## タスク一覧

### タスク1: 認証用の型定義作成
**優先度**: 🔴 高
**推定時間**: 30分

#### 実装内容
1. LoginRequest型の定義
2. LoginResponse型の定義
3. User型の拡張

#### 影響範囲
- 新規作成: `src/types/auth.ts`

### タスク2: ログインAPIエンドポイント作成
**優先度**: 🔴 高
**推定時間**: 2時間
**依存**: タスク1

#### 実装内容
1. POST /api/auth/login エンドポイント作成
2. メールアドレス・パスワードの検証
3. データベースからユーザー取得
4. パスワード照合（bcrypt）
5. JWTトークン生成
6. レスポンス返却

#### セキュリティ対策
- 入力値検証
- SQLインジェクション対策（ORMパラメータ化）
- レート制限（最大5回/分）
- パスワードのハッシュ化（bcrypt）
- JWTトークンの安全な生成

#### 影響範囲
- 新規作成: `src/api/auth/login.ts`
- 変更: `src/api/routes.ts`

### タスク3: ログインフォームコンポーネント作成
**優先度**: 🔴 高
**推定時間**: 1.5時間
**依存**: タスク1

#### 実装内容
1. LoginFormコンポーネント作成
2. バリデーション実装
3. エラー表示機能
4. ローディング状態の管理

#### 影響範囲
- 新規作成: `src/components/auth/LoginForm.tsx`
- 新規作成: `src/components/auth/LoginForm.module.css`

### タスク4: 認証状態管理
**優先度**: 🔴 高
**推定時間**: 1時間
**依存**: タスク2

#### 実装内容
1. AuthContextの作成
2. useAuthフックの実装
3. トークンの保存（localStorage）
4. トークンの自動更新

#### 影響範囲
- 新規作成: `src/contexts/AuthContext.tsx`
- 新規作成: `src/hooks/useAuth.ts`

### タスク5: テスト作成
**優先度**: 🟡 中
**推定時間**: 2時間
**依存**: タスク2, タスク3, タスク4

#### テストケース
- ユニットテスト: ログインAPI
- ユニットテスト: LoginFormコンポーネント
- E2Eテスト: ログインフロー
```

#### 3. 実装

```bash
/implement
```

実行内容：
1. 型定義の作成
2. APIエンドポイントの実装
3. フロントエンドコンポーネントの実装
4. 認証状態管理の実装

#### 4. 生成されたコード例

`src/api/auth/login.ts`:
```typescript
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';
import { db } from '@/lib/db';
import { LoginRequest, LoginResponse } from '@/types/auth';
import { UnauthorizedError } from '@/lib/errors';

/**
 * ログイン処理
 *
 * @param req - ログインリクエスト
 * @returns JWTトークンとユーザー情報
 * @throws {UnauthorizedError} 認証情報が不正な場合
 */
export async function login(req: LoginRequest): Promise<LoginResponse> {
  // 入力値検証
  if (!req.email || !req.password) {
    throw new ValidationError('Email and password are required');
  }

  // ユーザー取得（パラメータ化クエリ）
  const user = await db.users.findUnique({
    where: { email: req.email },
  });

  // ユーザーが存在しない、またはパスワードが一致しない
  if (!user || !await bcrypt.compare(req.password, user.password)) {
    throw new UnauthorizedError('Invalid credentials');
  }

  // JWTトークン生成
  const token = jwt.sign(
    { userId: user.id, email: user.email },
    process.env.JWT_SECRET!,
    { expiresIn: '7d' }
  );

  return {
    token,
    user: {
      id: user.id,
      email: user.email,
      name: user.name,
    },
  };
}
```

#### 5. コードレビュー結果

`.tasks/code-review-20260205-102000.md`:

```markdown
# コードレビュー結果

## ステータス: ✅ 承認

## コード品質スコア
- 全体: 95/100 ✅
- セキュリティ: 98/100 ✅
- パフォーマンス: 92/100 ✅

## ✅ 良い実装
1. パラメータ化クエリでSQLインジェクション対策
2. bcryptでパスワードハッシュ化
3. JWTトークンの適切な使用
4. エラーハンドリングが適切
```

#### 6. テスト実行

```bash
/test-workflow
```

テスト結果：
```markdown
# テスト結果

## サマリー
- 総テスト数: 12件
- 成功: ✅ 12件 (100%)
- カバレッジ: 89.5% ✅

## 成功したテスト
- ✅ ログインAPI: 正常なログイン
- ✅ ログインAPI: 不正な認証情報
- ✅ LoginForm: バリデーション
- ✅ E2E: ログインフロー
```

#### 7. 完了

```bash
git add .
git commit -m "feat: Add login functionality

- Implement JWT-based authentication
- Add login API endpoint
- Create LoginForm component
- Add authentication state management
- Test coverage: 89.5%

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"

git push origin feature/login
```

---

## 例2: APIレート制限の実装

### シナリオ
既存のAPIにレート制限機能を追加します。

### 手順

#### 1. 完全ワークフローで実行

```bash
/dev-workflow APIにレート制限を実装してください。
Redis を使用し、IPアドレスごとに1分間に60リクエストまでに制限してください。
```

#### 2. 実行結果

##### タスクリスト
- タスク1: Redis接続設定
- タスク2: レート制限ミドルウェア実装
- タスク3: エラーレスポンス実装
- タスク4: 既存エンドポイントへの適用

##### 実装コード

`src/middleware/rate-limit.ts`:
```typescript
import { Request, Response, NextFunction } from 'express';
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL!);

const WINDOW = 60; // 1分
const MAX_REQUESTS = 60;

export async function rateLimitMiddleware(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const ip = req.ip;
  const key = `rate_limit:${ip}`;

  try {
    // 現在のリクエスト数を取得
    const requests = await redis.incr(key);

    // 初回リクエストの場合、有効期限を設定
    if (requests === 1) {
      await redis.expire(key, WINDOW);
    }

    // リクエスト数をヘッダーに追加
    res.setHeader('X-RateLimit-Limit', MAX_REQUESTS);
    res.setHeader('X-RateLimit-Remaining', Math.max(0, MAX_REQUESTS - requests));

    // 制限を超えた場合
    if (requests > MAX_REQUESTS) {
      return res.status(429).json({
        error: 'Too Many Requests',
        message: 'Rate limit exceeded. Please try again later.',
        retryAfter: await redis.ttl(key),
      });
    }

    next();
  } catch (error) {
    // Redis エラー時はレート制限をスキップ
    logger.error('Rate limit error', { error, ip });
    next();
  }
}
```

##### テスト

```typescript
describe('rate limit middleware', () => {
  it('制限内のリクエストを許可', async () => {
    const responses = await Promise.all(
      Array.from({ length: 50 }, () =>
        request(app).get('/api/test')
      )
    );

    responses.forEach(res => {
      expect(res.status).toBe(200);
    });
  });

  it('制限を超えたリクエストを拒否', async () => {
    // 60回リクエスト
    await Promise.all(
      Array.from({ length: 60 }, () =>
        request(app).get('/api/test')
      )
    );

    // 61回目は拒否される
    const res = await request(app).get('/api/test');
    expect(res.status).toBe(429);
    expect(res.body.error).toBe('Too Many Requests');
  });
});
```

---

## 例3: バグ修正

### シナリオ
ユーザーから報告されたバグを修正します。

### 手順

#### 1. バグの再現手順を含めてタスク計画

```bash
/task-plan 以下のバグを修正してください：

【バグ内容】
ユーザープロフィール画面で、画像アップロード後にページをリロードすると
画像が表示されない。

【再現手順】
1. プロフィール編集画面を開く
2. 画像をアップロード
3. ページをリロード
4. 画像が表示されない（デフォルト画像が表示される）

【期待される動作】
リロード後もアップロードした画像が表示される
```

#### 2. 生成されたタスクリスト

```markdown
# タスクリスト: プロフィール画像バグ修正

## 原因分析
- 画像URLがキャッシュされていない可能性
- データベース保存が非同期で完了前にリロードされている可能性
- 画像URLの生成ロジックに問題がある可能性

## タスク一覧

### タスク1: 原因特定のための調査
1. 画像アップロードAPIのログ確認
2. データベースの保存タイミング確認
3. フロントエンドのキャッシュ状態確認

### タスク2: 画像保存処理の修正
1. アップロード完了を待つように修正
2. データベース保存の確認処理追加
3. エラーハンドリング強化

### タスク3: テストケース追加
1. 画像アップロード後のリロードテスト
2. 非同期処理のテスト
```

#### 3. 実装と修正

```bash
/implement
```

修正コード：
```typescript
// 修正前
async function uploadProfileImage(file: File) {
  const url = await uploadToS3(file);
  updateProfile({ imageUrl: url }); // 非同期処理を待たない
  showSuccessMessage();
}

// 修正後
async function uploadProfileImage(file: File) {
  try {
    // S3にアップロード
    const url = await uploadToS3(file);

    // データベース更新を待つ
    await updateProfile({ imageUrl: url });

    // キャッシュを更新
    queryClient.invalidateQueries(['user', 'profile']);

    showSuccessMessage();
  } catch (error) {
    logger.error('Profile image upload failed', { error });
    showErrorMessage('画像のアップロードに失敗しました');
  }
}
```

#### 4. テスト

```typescript
describe('プロフィール画像アップロード', () => {
  it('アップロード後のリロードで画像が表示される', async () => {
    // 画像アップロード
    await uploadProfileImage(testImage);

    // ページリロード
    await page.reload();

    // 画像が表示されることを確認
    const img = await page.locator('[data-testid="profile-image"]');
    expect(await img.getAttribute('src')).toContain(testImage.name);
  });
});
```

---

## 例4: 既存コードのリファクタリング

### シナリオ
複雑になったコンポーネントをリファクタリングします。

### 手順

#### 1. リファクタリング計画

```bash
/task-plan 以下のコンポーネントをリファクタリングしてください：

src/components/Dashboard.tsx (500行)

【現在の問題】
- 1つのコンポーネントに多くの責任がある
- 状態管理が複雑
- テストが困難

【目標】
- 単一責任の原則に従って分割
- カスタムフックで状態管理を分離
- テスト可能な設計
```

#### 2. 生成されたリファクタリング計画

```markdown
# タスクリスト: Dashboard コンポーネントリファクタリング

## 分割方針
Dashboard.tsx (500行) を以下に分割：

1. DashboardLayout.tsx - レイアウト
2. DashboardHeader.tsx - ヘッダー
3. DashboardStats.tsx - 統計情報
4. DashboardChart.tsx - グラフ
5. DashboardTable.tsx - テーブル
6. useDashboardData.ts - データ取得フック
7. useDashboardFilters.ts - フィルターフック

## タスク一覧

### タスク1: カスタムフック抽出
**優先度**: 🔴 高

データ取得ロジックをカスタムフックに分離

### タスク2: 子コンポーネント作成
**優先度**: 🔴 高

各セクションを独立したコンポーネントに分割

### タスク3: 親コンポーネント整理
**優先度**: 🟡 中

DashboardLayout で子コンポーネントを組み合わせ

### タスク4: テスト追加
**優先度**: 🟡 中

各コンポーネント・フックのテストを作成
```

#### 3. リファクタリング実行

```bash
/implement
```

リファクタリング後：

```typescript
// src/components/dashboard/DashboardLayout.tsx
export function DashboardLayout() {
  const { data, loading, error } = useDashboardData();
  const { filters, setFilters } = useDashboardFilters();

  if (loading) return <Loading />;
  if (error) return <Error error={error} />;

  return (
    <div className={styles.dashboard}>
      <DashboardHeader filters={filters} onFiltersChange={setFilters} />
      <DashboardStats data={data} />
      <DashboardChart data={data} />
      <DashboardTable data={data} />
    </div>
  );
}

// src/hooks/useDashboardData.ts
export function useDashboardData() {
  return useQuery(['dashboard'], fetchDashboardData);
}
```

---

## 例5: E2Eテストの追加

### シナリオ
既存の機能にE2Eテストを追加します。

### 手順

```bash
/test-workflow
```

自動的にE2Eテストが生成されます：

```typescript
// e2e/user-flow.spec.ts（自動生成）
import { test, expect } from '@playwright/test';

test.describe('ユーザーフロー', () => {
  test('ログインから商品購入まで', async ({ page }) => {
    // ログイン
    await page.goto('/login');
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'password123');
    await page.click('button[type="submit"]');

    // ダッシュボードへ遷移
    await expect(page).toHaveURL('/dashboard');

    // 商品一覧へ
    await page.click('a[href="/products"]');
    await expect(page.locator('h1')).toContainText('商品一覧');

    // 商品を選択
    await page.click('[data-testid="product-1"]');
    await expect(page).toHaveURL(/\/products\/\d+/);

    // カートに追加
    await page.click('button:has-text("カートに追加")');
    await expect(page.locator('.cart-count')).toContainText('1');

    // チェックアウト
    await page.click('a[href="/cart"]');
    await page.click('button:has-text("購入手続きへ")');

    // 決済完了
    await page.fill('input[name="cardNumber"]', '4242424242424242');
    await page.click('button[type="submit"]');

    await expect(page.locator('.success-message')).toContainText('ご購入ありがとうございます');
  });
});
```

---

## ベストプラクティス

### 1. 具体的な要求を書く

```bash
# ❌ 曖昧
/dev-workflow ログイン機能

# ✅ 具体的
/dev-workflow メールアドレスとパスワードによるログイン機能を追加。
JWTトークンを使用し、トークンの有効期限は7日間。
レート制限は1分間に5回まで。
```

### 2. セキュリティ要件を明示

```bash
/dev-workflow ユーザー登録機能を追加。
以下のセキュリティ要件を満たすこと：
- パスワードは bcrypt でハッシュ化
- メールアドレスは検証必須
- SQLインジェクション対策
- XSS対策
```

### 3. 既存コードを参考に

```bash
/dev-workflow ログアウト機能を追加。
src/api/auth/login.ts の実装を参考にしてください。
```

### 4. エラーケースを明示

```bash
/task-plan 決済機能を実装。
以下のエラーケースに対応：
- カード情報が不正
- 残高不足
- ネットワークエラー
- タイムアウト
```

## まとめ

Agentic Dev Tools を使うことで：

- ✅ 計画的な開発が可能
- ✅ セキュアなコードが自動生成
- ✅ レビューによる品質保証
- ✅ テストの自動作成・実行
- ✅ ドキュメントの自動生成

効率的かつ高品質な開発を実現できます。

## 次のステップ

- 実際のプロジェクトで試用
- チームに展開
- フィードバックの共有

## 参考資料

- [セットアップガイド](setup.md)
- [ワークフローガイド](workflow.md)
- [GitHub Issues](https://github.com/yourusername/agentic-dev-tools/issues)
