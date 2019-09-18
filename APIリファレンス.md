# API一覧
## 管理者機能
|API ID|メソッド|URI|コメント|
|---|---|---|---|
|1|GET|/settings/tests|テスト一覧|
|2|POST|/settings/tests|テスト作成|
|3|DELETE|/settings/tests:id|テスト削除|
|4|GET|/settings/tests/:id|問題一覧|
|5|POST|/settings/tests/:id/questions|問題追加|
|6|POST|/settings/tests/:id/questions/:id/|問題編集|
|7|DELETE|/settings/tests/:id/questions/:id/|問題削除|
|8|GET|/settings/users|受験者一覧|
|9|GET|/settings/users/:id/tests|受験科目一覧|
|10|POST|/settings/users/:id/tests|受験科目追加|
|11|DELETE|/settings/users/:id/tests/:id/|受験科目削除|
|12|GET|/settings/users/:id/tests/:id/|解答結果取得|

## 受験機能
|API ID|メソッド|URI|コメント|
|---|---|---|---|
|1|GET|/settings/users/:id/tests|受験科目一覧|
|2|GET|/tests/:id/|問題取得|
|3|POST|/tests/:id/|問題解答|


# API機能詳細
