# Custom GPT - 独自REST API認証システム構築ガイド

## 概要
Custom GPT (GPTs) に独自のREST APIを使用してログイン機能・認証システムを追加する方法。
フルスタック開発によりComplete control可能。

## 必要な技術スタック

### バックエンド
- **Node.js** + Express / **Python** + FastAPI / **PHP** + Laravel
- **データベース**: PostgreSQL, MySQL, MongoDB
- **認証**: JWT, OAuth 2.0, API Keys
- **ホスティング**: Heroku, Vercel, AWS, Railway

### フロントエンド (Optional)
- React, Vue.js, Next.js (管理画面用)

## 実装フロー

### 1. 認証API開発

```javascript
// Node.js + Express例
const express = require('express');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

const app = express();

// ユーザー認証エンドポイント
app.post('/api/auth/login', async (req, res) => {
  const { username, password } = req.body;
  
  // データベースでユーザー検証
  const user = await User.findOne({ username });
  if (!user || !bcrypt.compareSync(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // JWT発行
  const token = jwt.sign({ userId: user.id, role: user.role }, process.env.JWT_SECRET);
  
  res.json({ 
    success: true, 
    token, 
    user: { id: user.id, username: user.username, role: user.role }
  });
});

// トークン検証エンドポイント
app.post('/api/auth/verify', (req, res) => {
  const token = req.headers.authorization?.split(' ')[1];
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    res.json({ valid: true, user: decoded });
  } catch {
    res.status(401).json({ valid: false });
  }
});

// データ取得API (認証必須)
app.get('/api/data/secure', authenticateToken, (req, res) => {
  res.json({ 
    message: 'Secure data', 
    user: req.user,
    data: getSecureData(req.user.role)
  });
});
```

### 2. データベース設計

```sql
-- Users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) DEFAULT 'user',
  created_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP
);

-- Sessions table (Optional)
CREATE TABLE sessions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  token_hash VARCHAR(255),
  expires_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 3. Custom GPT Actions設定

```yaml
openapi: 3.0.0
info:
  title: Custom Authentication API
  version: 1.0.0
servers:
  - url: https://your-api.herokuapp.com
paths:
  /api/auth/login:
    post:
      operationId: loginUser
      summary: User authentication
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                username:
                  type: string
                password:
                  type: string
      responses:
        '200':
          description: Login successful
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                  token:
                    type: string
                  user:
                    type: object

  /api/data/secure:
    get:
      operationId: getSecureData
      summary: Get authenticated user data
      security:
        - BearerAuth: []
      responses:
        '200':
          description: Secure data retrieved
        '401':
          description: Unauthorized

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

### 4. Custom GPTでの認証フロー

```
1. ユーザー: "ログインしてください"
2. GPT: "ユーザー名とパスワードを入力してください"
3. ユーザー: "username: admin, password: secret123"
4. GPT: loginUser API呼び出し
5. API: JWTトークン返却
6. GPT: "ログイン成功。データにアクセス可能です"
7. 以降の操作: Bearer トークンで認証
```

## 高度な機能実装

### セッション管理
```javascript
// トークンリフレッシュ機能
app.post('/api/auth/refresh', async (req, res) => {
  const refreshToken = req.body.refreshToken;
  const decoded = jwt.verify(refreshToken, process.env.REFRESH_SECRET);
  const newToken = jwt.sign({ userId: decoded.userId }, process.env.JWT_SECRET, { expiresIn: '1h' });
  res.json({ token: newToken });
});
```

### 権限管理
```javascript
// ロールベース認証
const requireRole = (roles) => (req, res, next) => {
  if (!roles.includes(req.user.role)) {
    return res.status(403).json({ error: 'Insufficient permissions' });
  }
  next();
};

app.get('/api/admin/users', authenticateToken, requireRole(['admin']), (req, res) => {
  // 管理者のみアクセス可能
});
```

## メリット

- ✅ **完全制御**: 認証ロジック、データベース、セキュリティ設定を完全制御
- ✅ **スケーラビリティ**: エンタープライズレベルまで対応
- ✅ **柔軟性**: 複雑なビジネスロジック実装可能
- ✅ **セキュリティ**: 業界標準の認証方式使用
- ✅ **拡張性**: 他システムとの連携容易

## デメリット

- ❌ **開発コスト**: フルスタック開発スキル必要
- ❌ **運用コスト**: サーバー・データベース維持費
- ❌ **保守性**: セキュリティアップデート等の継続的メンテナンス
- ❌ **開発時間**: 1-3週間程度の開発期間

## セキュリティ考慮点

1. **パスワード暗号化**: bcrypt使用
2. **JWT秘密鍵管理**: 環境変数で管理
3. **HTTPS必須**: SSL/TLS証明書設定
4. **レート制限**: API呼び出し頻度制限
5. **入力値検証**: SQLインジェクション対策
6. **ログ管理**: 認証失敗ログ監視

## 推奨開発環境

### 開発フロー
```bash
1. ローカル開発環境構築
npm create express-app my-auth-api
cd my-auth-api && npm install

2. データベース接続設定
npm install pg sequelize # PostgreSQLの場合

3. 認証ミドルウェア実装
4. API エンドポイント開発
5. テスト実行
6. 本番環境デプロイ (Heroku/Vercel)
```

### 本番運用
- **監視**: New Relic, DataDog
- **ログ管理**: Winston, Morgan
- **エラー追跡**: Sentry
- **デプロイ**: CI/CD パイプライン

## まとめ

独自REST API方式は最も柔軟で強力ですが、フルスタック開発スキルが必要。
エンタープライズレベルのシステムや複雑な要件に最適。

---

**Next Step**: 実際の実装では、まずMVP（最小機能版）から開始し、段階的に機能拡張していくことを推奨。