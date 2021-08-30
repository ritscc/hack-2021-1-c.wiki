## Front-end URI

### 一般ユーザページ

| ページ           | URI          |
| ---------------- | ------------ |
| トップページ     | /            |
| ログイン         | /login       |
| プロフィール編集 | /profile |
| 過去を復元（記録一覧） | /stamps |
| 記録を追加    | /stamps/new     |
| 記録の詳細ページ    | /stamps/${stamp_id}     |

### 管理者ページ

| ページ       | URI                          |
| ------------ | ---------------------------- |
| トップページ | /admin                       |
| ユーザ一覧   | /admin/users                 |
| ユーザ作成   | /admin/users/new             |
| ユーザ詳細   | /admin/users/${user_id}      |
| ユーザ編集   | /admin/users/${user_id}/edit |

