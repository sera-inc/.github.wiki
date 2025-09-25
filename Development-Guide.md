# 🔧 開発ガイド

## 🏗️ 開発環境セットアップ

### 前提条件

**必須ツール**:
- Git (v2.30+)
- Node.js (v18.x LTS)
- Python (v3.11+)
- Docker & Docker Compose
- VS Code または IntelliJ IDEA

**推奨ツール**:
- Volta (Node.jsバージョン管理)
- pyenv (Pythonバージョン管理)
- Postman (API テスト)
- TablePlus (データベース管理)

### 🚀 クイックスタート

```bash
# 1. リポジトリのクローン
git clone https://github.com/sera-inc/[repository-name].git
cd [repository-name]

# 2. 環境変数ファイルの作成
cp .env.example .env

# 3. 依存関係のインストール
npm install
pip install -r requirements.txt

# 4. データベースのセットアップ
docker-compose up -d postgres
npm run db:migrate

# 5. 開発サーバーの起動
npm run dev
```

### 🐳 Docker環境

```bash
# 全サービスの起動
docker-compose up -d

# 特定サービスのみ
docker-compose up -d postgres redis

# ログ確認
docker-compose logs -f app

# 環境のクリーンアップ
docker-compose down -v
```

## 📝 コーディング規約

### JavaScript/TypeScript

**eslint + prettier設定**: 自動フォーマット有効

```typescript
// ✅ 良い例
interface User {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
}

const getUserById = async (id: number): Promise<User | null> => {
  try {
    const user = await userRepository.findById(id);
    return user;
  } catch (error) {
    logger.error('ユーザー取得エラー', { id, error });
    return null;
  }
};

// ❌ 悪い例
var user = function(id) {
  return db.query("SELECT * FROM users WHERE id = " + id)
}
```

**命名規則**:
- **変数・関数**: camelCase (`getUserList`)
- **定数**: UPPER_SNAKE_CASE (`MAX_RETRY_COUNT`)
- **クラス・インターフェース**: PascalCase (`UserService`)
- **ファイル名**: kebab-case (`user-service.ts`)

### Python

**Black + isort + flake8設定**: 自動フォーマット有効

```python
# ✅ 良い例
from typing import Optional
import logging

logger = logging.getLogger(__name__)

class UserService:
    def __init__(self, repository: UserRepository) -> None:
        self.repository = repository
    
    async def get_user_by_id(self, user_id: int) -> Optional[User]:
        """IDによるユーザー取得"""
        try:
            return await self.repository.find_by_id(user_id)
        except Exception as e:
            logger.error("ユーザー取得エラー", extra={"user_id": user_id, "error": str(e)})
            return None

# ❌ 悪い例  
def getUser(id):
    return db.execute(f"SELECT * FROM users WHERE id = {id}").fetchone()
```

**命名規則**:
- **変数・関数**: snake_case (`get_user_list`)
- **定数**: UPPER_SNAKE_CASE (`MAX_RETRY_COUNT`)
- **クラス**: PascalCase (`UserService`)
- **ファイル名**: snake_case (`user_service.py`)

### SQL

```sql
-- ✅ 良い例
SELECT 
    u.id,
    u.name,
    u.email,
    p.title AS project_title
FROM users u
    LEFT JOIN project_members pm ON u.id = pm.user_id
    LEFT JOIN projects p ON pm.project_id = p.id
WHERE 
    u.status = 'active'
    AND u.created_at >= '2024-01-01'
ORDER BY u.created_at DESC
LIMIT 100;

-- ❌ 悪い例
select * from users where status='active' order by id
```

## 🌟 Git ワークフロー

### ブランチ戦略

```mermaid
gitGraph
    commit id: "main"
    branch develop
    checkout develop
    commit id: "develop初期化"
    
    branch feature/user-auth
    checkout feature/user-auth
    commit id: "ログイン機能"
    commit id: "テスト追加"
    
    checkout develop
    merge feature/user-auth
    commit id: "統合テスト"
    
    branch hotfix/security-fix
    checkout main
    checkout hotfix/security-fix
    commit id: "セキュリティ修正"
    
    checkout main
    merge hotfix/security-fix
    checkout develop
    merge hotfix/security-fix
    
    checkout main
    merge develop
    commit id: "v1.0.0リリース"
```

### ブランチ命名規則

```bash
# 機能開発
feature/issue-123-user-authentication
feature/add-payment-system

# バグ修正
bugfix/issue-456-login-error
bugfix/fix-memory-leak

# 緊急修正
hotfix/security-vulnerability
hotfix/critical-production-bug

# リリース準備
release/v1.2.0
release/2024-01-sprint
```

### コミットメッセージ

**Conventional Commits** 形式を使用:

```bash
# ✅ 良い例
feat: ユーザー認証機能を追加

- JWTベースの認証システム実装
- ログイン・ログアウト機能
- パスワードハッシュ化対応

fix: ログイン時のメモリリーク修正

closes #123

docs: API仕様書を更新

test: ユーザー認証のテストケース追加

refactor: 認証ミドルウェアを分離

# ❌ 悪い例
update
fix bug
add feature
```

**プレフィックス**:
- `feat:` - 新機能
- `fix:` - バグ修正
- `docs:` - ドキュメント
- `test:` - テスト関連
- `refactor:` - リファクタリング
- `style:` - フォーマット修正
- `chore:` - 設定・ツール関連

### Pull Request

**PRテンプレート**:
```markdown
## 📋 変更概要
[変更内容の簡潔な説明]

## 🎯 関連Issue
Closes #[issue番号]

## ✅ 変更内容
- [ ] [変更内容1]
- [ ] [変更内容2]
- [ ] [変更内容3]

## 🧪 テスト
- [ ] ユニットテスト追加・更新
- [ ] 統合テスト実行
- [ ] 手動テスト実行

## 📸 スクリーンショット
[必要に応じて画像を添付]

## ⚠️ 注意事項
[レビュワーが知っておくべき重要な情報]

## 🔗 参考資料
[関連するドキュメント・資料のリンク]
```

**レビュー観点**:
- [ ] 機能が要件を満たしているか
- [ ] コーディング規約に準拠しているか
- [ ] テストが適切に書かれているか
- [ ] セキュリティ上の問題はないか
- [ ] パフォーマンスへの影響はないか
- [ ] ドキュメントは更新されているか

## 🧪 テスト戦略

### テストピラミッド

```
        /\
       /  \
      / E2E \     ← 少数（ブラウザ自動化）
     /______\
    /        \
   /統合テスト \   ← 中程度（API・DB）
  /____________\
 /              \
/  ユニットテスト  \  ← 多数（関数・クラス）
/________________\
```

### JavaScript/TypeScript

```typescript
// Jest + Testing Library
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { UserProfile } from './UserProfile';

describe('UserProfile', () => {
  it('ユーザー名が正しく表示される', () => {
    const user = { id: 1, name: '佐藤太郎', email: 'sato@example.com' };
    
    render(<UserProfile user={user} />);
    
    expect(screen.getByText('佐藤太郎')).toBeInTheDocument();
    expect(screen.getByText('sato@example.com')).toBeInTheDocument();
  });

  it('編集ボタンクリックで編集モードになる', async () => {
    const user = { id: 1, name: '佐藤太郎', email: 'sato@example.com' };
    
    render(<UserProfile user={user} />);
    
    fireEvent.click(screen.getByRole('button', { name: '編集' }));
    
    await waitFor(() => {
      expect(screen.getByDisplayValue('佐藤太郎')).toBeInTheDocument();
    });
  });
});
```

### Python

```python
# pytest + FastAPI TestClient
import pytest
from fastapi.testclient import TestClient
from app.main import app
from app.models import User

client = TestClient(app)

@pytest.fixture
def sample_user():
    return {
        "name": "佐藤太郎",
        "email": "sato@example.com",
        "password": "secure_password123"
    }

def test_create_user_success(sample_user):
    """ユーザー作成成功ケース"""
    response = client.post("/api/users", json=sample_user)
    
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == sample_user["name"]
    assert data["email"] == sample_user["email"]
    assert "password" not in data  # パスワードが含まれていないことを確認

def test_create_user_duplicate_email(sample_user):
    """重複メールアドレスでのユーザー作成"""
    # 最初のユーザーを作成
    client.post("/api/users", json=sample_user)
    
    # 同じメールアドレスで再作成
    response = client.post("/api/users", json=sample_user)
    
    assert response.status_code == 400
    assert "already exists" in response.json()["detail"]

@pytest.mark.asyncio
async def test_user_service_get_by_email():
    """ユーザーサービスの単体テスト"""
    service = UserService(repository=MockUserRepository())
    
    user = await service.get_user_by_email("sato@example.com")
    
    assert user is not None
    assert user.email == "sato@example.com"
```

### 実行コマンド

```bash
# JavaScript/TypeScript
npm test                    # 全テスト実行
npm run test:watch         # ファイル変更監視
npm run test:coverage      # カバレッジ計測

# Python
pytest                     # 全テスト実行
pytest -v                  # 詳細出力
pytest --cov=app          # カバレッジ計測
pytest -k "test_user"     # 特定テストのみ

# E2E テスト
npm run test:e2e          # Playwright実行
npm run test:e2e:ui       # UIモードで実行
```

## 🔍 デバッグ・ログ管理

### ログレベル

```typescript
// TypeScript
import logger from './logger';

logger.error('致命的なエラー', { userId: 123, error: e.message });
logger.warn('警告: APIレスポンス時間が長い', { duration: 5000 });
logger.info('ユーザーログイン', { userId: 123, ip: req.ip });
logger.debug('デバッグ情報', { query: sqlQuery, params });
```

```python
# Python
import logging
import structlog

logger = structlog.get_logger()

logger.error("致命的なエラー", user_id=123, error=str(e))
logger.warning("API応答時間警告", duration_ms=5000)
logger.info("ユーザーログイン", user_id=123, ip=request.client.host)
logger.debug("SQLクエリ", query=query, params=params)
```

### VS Code デバッグ設定

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Node.js Debug",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.ts",
      "env": {
        "NODE_ENV": "development"
      },
      "runtimeArgs": ["-r", "ts-node/register"],
      "sourceMaps": true
    },
    {
      "name": "Python Debug",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}/main.py",
      "env": {
        "PYTHONPATH": "${workspaceFolder}"
      },
      "console": "integratedTerminal"
    }
  ]
}
```

## 🚀 パフォーマンス・セキュリティ

### パフォーマンス最適化

**フロントエンド**:
```typescript
// ✅ 良い例 - React最適化
import { memo, useMemo, useCallback } from 'react';

const UserList = memo(({ users, onUserClick }) => {
  const sortedUsers = useMemo(() => 
    users.sort((a, b) => a.name.localeCompare(b.name)), 
    [users]
  );

  const handleClick = useCallback((user) => {
    onUserClick(user.id);
  }, [onUserClick]);

  return (
    <>
      {sortedUsers.map(user => (
        <UserCard key={user.id} user={user} onClick={handleClick} />
      ))}
    </>
  );
});
```

**バックエンド**:
```python
# ✅ 良い例 - データベース最適化
async def get_users_with_projects(limit: int = 100):
    """N+1クエリ問題を回避した効率的なデータ取得"""
    query = (
        select(User, Project)
        .join(ProjectMember, User.id == ProjectMember.user_id)
        .join(Project, ProjectMember.project_id == Project.id)
        .options(selectinload(User.projects))
        .limit(limit)
    )
    
    result = await db.execute(query)
    return result.unique().scalars().all()
```

### セキュリティチェックリスト

- [ ] **入力検証**: 全ての入力データをバリデーション
- [ ] **SQLインジェクション対策**: パラメータ化クエリ使用
- [ ] **XSS対策**: 出力エスケープ・CSP設定
- [ ] **CSRF対策**: CSRFトークン実装
- [ ] **認証・認可**: JWT・RBAC実装
- [ ] **HTTPS強制**: 全通信の暗号化
- [ ] **センシティブデータ**: パスワード・APIキーの暗号化
- [ ] **ログ**: セキュリティイベントの記録
- [ ] **依存関係**: 脆弱性スキャン・定期更新

---

*最終更新: $(date '+%Y-%m-%d %H:%M:%S JST')*
