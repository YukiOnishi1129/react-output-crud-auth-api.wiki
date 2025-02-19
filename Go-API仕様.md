# API仕様

### 認証
※ `accessToken`: 認証したjwtトークン 

|   | メソッド | URI | 権限 | リクエスト | レスポンス |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| ログイン  | POST  | /api/v1/auth/login  | なし  | { email: string, password: string } | { user: User, accessToken: string } |
| 会員登録  | POST  | /api/v1/auth/signup  | なし  | { name: string, email: string, password: string } | { user: User, accessToken: string } |
| 認証チェック  | POST  | /api/v1/auth/authentication  | あり  | なし  | { user: User, accessToken: string }  |

### Todo
|   | メソッド | URI | 権限 | リクエスト | レスポンス |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Todo一覧取得  | GET  | /api/v1/todos  | あり  | なし  | Todo[]  |
| Todo詳細取得  | GET  | /api/v1/todo/:id  | あり  | なし  | Todo  |
| Todo新規登録  | POST  | /api/v1/todo  | あり  | { title: string, content: string }  | Todo  |
| Todo更新  | PATCH  | /api/v1/todo/:id  | あり  | { title: string, content: string }    | Todo  |
| Todo削除  | DELETE  | /api/v1/todo/:id  | あり  | なし  | Todo  |


## スキーマ

### User

```
{
  id: string,
  name: string,
  email: string,
  createdAt: Date,
  updatedAt: Date,
}

```

### Todo

```
{
  id: string,
  title: string,
  content: string,
  userId: string,
  createdAt: Date,
  updatedAt: Date,
}

```

