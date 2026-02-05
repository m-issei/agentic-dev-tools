# コーディング規約

このファイルは、プロジェクトのコーディング規約を定義します。
各プロジェクトにコピーして、必要に応じてカスタマイズしてください。

## 基本方針

### 優先事項
1. **可読性**: コードは書くより読まれることが多い
2. **保守性**: 将来の変更を容易にする
3. **一貫性**: プロジェクト全体で統一されたスタイル
4. **シンプルさ**: 複雑さを避け、理解しやすいコードを書く

## 命名規則

### TypeScript/JavaScript

#### 変数・関数
- **camelCase** を使用
- 説明的な名前を使用
- 省略形は避ける（一般的なものを除く）

```typescript
// ✅ 良い例
const userId = '123';
const isAuthenticated = true;
function getUserProfile() { }
function calculateTotalPrice() { }

// ❌ 悪い例
const uid = '123';
const auth = true;
function getUsrProf() { }
function calc() { }
```

#### クラス・型・インターフェース
- **PascalCase** を使用

```typescript
// ✅ 良い例
class UserService { }
interface UserProfile { }
type RequestStatus = 'pending' | 'success' | 'error';

// ❌ 悪い例
class userService { }
interface userProfile { }
```

#### 定数
- **UPPER_SNAKE_CASE** を使用

```typescript
// ✅ 良い例
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = 'https://api.example.com';

// ❌ 悪い例
const maxRetryCount = 3;
const apiBaseUrl = 'https://api.example.com';
```

#### プライベートメンバー
- アンダースコアプレフィックスまたは `#` を使用

```typescript
class Example {
  #privateField: string;
  private _legacyPrivate: number;

  public publicMethod() { }
  #privateMethod() { }
}
```

#### ブール値
- `is`, `has`, `should`, `can` などのプレフィックスを使用

```typescript
const isValid = true;
const hasPermission = false;
const shouldUpdate = true;
const canEdit = false;
```

## ファイル・ディレクトリ構造

### ファイル名
- **kebab-case** を使用
- コンポーネントファイルは **PascalCase** も可

```
✅ 良い例
user-service.ts
api-client.ts
UserProfile.tsx
LoginForm.tsx

❌ 悪い例
user_service.ts
APIClient.ts
userprofile.tsx
```

### ディレクトリ構造
```
src/
├── components/      # UIコンポーネント
│   ├── common/     # 共通コンポーネント
│   └── features/   # 機能別コンポーネント
├── hooks/          # カスタムフック
├── utils/          # ユーティリティ関数
├── services/       # ビジネスロジック・API
├── types/          # 型定義
├── constants/      # 定数
└── tests/          # テスト
```

## フォーマット

### インデント
- **2スペース** を使用（スペース推奨、タブ禁止）

### 行の長さ
- 最大 **100文字** を推奨
- 長い行は適切に改行

### セミコロン
- 常に使用する

```typescript
// ✅ 良い例
const x = 1;
function test() { return 1; }

// ❌ 悪い例
const x = 1
function test() { return 1 }
```

### クォート
- シングルクォート `'` を優先
- JSX内ではダブルクォート `"` を使用

```typescript
// ✅ 良い例
const message = 'Hello';
const jsx = <div className="container">test</div>;

// ❌ 悪い例
const message = "Hello";
const jsx = <div className='container'>test</div>;
```

### import文の順序
```typescript
// 1. 外部ライブラリ
import React, { useState, useEffect } from 'react';
import axios from 'axios';

// 2. 内部モジュール（絶対パス）
import { Button } from '@/components/Button';
import { useAuth } from '@/hooks/useAuth';
import type { User } from '@/types/user';

// 3. 相対パス
import { helper } from './helper';
import { formatDate } from '../utils/date';

// 4. スタイル・アセット
import styles from './styles.module.css';
import logo from './logo.png';
```

## コメント

### JSDoc
- public な関数・クラスには必ず記述

```typescript
/**
 * ユーザー情報を取得する
 *
 * @param userId - ユーザーID
 * @returns ユーザー情報
 * @throws {NotFoundError} ユーザーが存在しない場合
 * @throws {UnauthorizedError} 認証が必要な場合
 *
 * @example
 * ```typescript
 * const user = await getUserById('123');
 * console.log(user.name);
 * ```
 */
async function getUserById(userId: string): Promise<User> {
  // 実装...
}
```

### インラインコメント
- 複雑なロジックには説明を追加
- 「何を」ではなく「なぜ」を説明

```typescript
// ✅ 良い例
// キャッシュの有効期限が切れている場合は再取得
if (cache.isExpired(key)) {
  data = await fetchFromAPI();
}

// ❌ 悪い例
// キャッシュが期限切れかチェック
if (cache.isExpired(key)) {
  // データを取得
  data = await fetchFromAPI();
}
```

### TODO/FIXME
- 一時的な処理には明示的にマーク

```typescript
// TODO: エラーハンドリングを改善
// FIXME: パフォーマンス問題を修正
// HACK: 一時的な回避策
```

## 型定義

### 型推論の活用
```typescript
// ✅ 型推論が明確な場合は省略可
const count = 0; // number
const message = 'hello'; // string
const users = []; // any[] - 注意！

// ❌ 型推論が不明確な場合は明示
const users: User[] = [];
const config: Config = {};
```

### any の禁止
- `any` は原則として使用禁止
- やむを得ない場合は `unknown` を使用

```typescript
// ❌ 悪い例
function process(data: any) { }

// ✅ 良い例
function process(data: unknown) {
  if (typeof data === 'string') {
    // 型ガードで安全に使用
  }
}
```

### Optional vs Undefined
```typescript
// ✅ 良い例
interface User {
  id: string;
  name: string;
  age?: number; // optional
}

// ❌ 悪い例
interface User {
  id: string;
  name: string;
  age: number | undefined;
}
```

## 関数

### 関数の長さ
- 1関数は **50行以内** を目安
- 長い場合は分割を検討

### 引数の数
- **3個以内** を推奨
- 多い場合はオブジェクトでまとめる

```typescript
// ❌ 引数が多い
function createUser(name: string, email: string, age: number, role: string) { }

// ✅ オブジェクトでまとめる
interface CreateUserParams {
  name: string;
  email: string;
  age: number;
  role: string;
}
function createUser(params: CreateUserParams) { }
```

### 単一責任の原則
- 1つの関数は1つの責任のみ

```typescript
// ❌ 複数の責任
function processUser(user: User) {
  validate(user);
  save(user);
  sendEmail(user.email);
}

// ✅ 単一責任
function validateUser(user: User): void { }
function saveUser(user: User): Promise<void> { }
function sendWelcomeEmail(email: string): Promise<void> { }
```

### デフォルト引数
```typescript
// ✅ デフォルト引数を活用
function fetchData(url: string, timeout: number = 5000) { }

// ✅ デストラクチャリングと組み合わせ
function createConfig({ host = 'localhost', port = 3000 } = {}) { }
```

## エラーハンドリング

### カスタムエラークラス
```typescript
class ApplicationError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500
  ) {
    super(message);
    this.name = 'ApplicationError';
  }
}

class NotFoundError extends ApplicationError {
  constructor(message: string) {
    super(message, 'NOT_FOUND', 404);
    this.name = 'NotFoundError';
  }
}
```

### try-catch
```typescript
// ✅ 適切なエラーハンドリング
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  logger.error('Operation failed', { error, context });

  if (error instanceof NotFoundError) {
    throw error; // 再スロー
  }

  throw new ApplicationError('Unexpected error occurred', 'INTERNAL_ERROR');
}
```

## 非同期処理

### async/await
- Promise より async/await を優先

```typescript
// ✅ async/await
async function fetchUser(id: string): Promise<User> {
  const response = await api.get(`/users/${id}`);
  return response.data;
}

// ❌ Promise チェーン（複雑な場合のみ使用）
function fetchUser(id: string): Promise<User> {
  return api.get(`/users/${id}`)
    .then(response => response.data);
}
```

### Promise.all の活用
```typescript
// ✅ 並列実行
const [user, posts, comments] = await Promise.all([
  fetchUser(id),
  fetchPosts(id),
  fetchComments(id),
]);

// ❌ 直列実行（不要な待機）
const user = await fetchUser(id);
const posts = await fetchPosts(id);
const comments = await fetchComments(id);
```

## テスト

### テストファイルの配置
- テスト対象と同じディレクトリに `.test.ts` または `.spec.ts`

```
src/
├── utils/
│   ├── helper.ts
│   └── helper.test.ts
```

### テストの構造
```typescript
describe('module name', () => {
  describe('function name', () => {
    it('should do something', () => {
      // Arrange
      const input = 'test';

      // Act
      const result = doSomething(input);

      // Assert
      expect(result).toBe('expected');
    });
  });
});
```

## セキュリティ

### 必須対策
- [ ] 入力値の検証
- [ ] SQLインジェクション対策（パラメータ化クエリ）
- [ ] XSS対策（エスケープ処理）
- [ ] CSRF対策（トークン使用）
- [ ] 機密情報の環境変数化

### 禁止事項
- ❌ 機密情報のハードコード
- ❌ eval() の使用
- ❌ dangerouslySetInnerHTML の安易な使用
- ❌ SQL文字列への直接埋め込み

## パフォーマンス

### 最適化のポイント
- 不要なループを避ける
- メモ化を活用
- 遅延読み込みを検討
- データベースクエリの最適化（N+1問題）

### React固有
```typescript
// ✅ メモ化
const memoizedValue = useMemo(() => expensiveCalc(input), [input]);
const memoizedCallback = useCallback(() => { }, []);

// ✅ 条件付きレンダリング
{isVisible && <Component />}

// ✅ 遅延読み込み
const HeavyComponent = lazy(() => import('./HeavyComponent'));
```

## ツール設定

### ESLint
```json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended"
  ],
  "rules": {
    "no-console": "warn",
    "@typescript-eslint/no-explicit-any": "error"
  }
}
```

### Prettier
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

## 参考資料
- [TypeScript公式ドキュメント](https://www.typescriptlang.org/docs/)
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
