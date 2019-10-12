# API一覧
## 管理者機能
|API ID|メソッド|URI|コメント|
|---|---|---|---|
|1|GET|/settings/subjects|テスト科目一覧|
|2|POST|/settings/subjects|テスト科目作成|
|1|GET|/settings/subjects/:id|テスト科目詳細|
|3|POST|/settings/subjects:id|テスト科目編集|
|4|DELETE|/settings/subjects:id|テスト科目削除|
|5|GET|/settings/subjects/:id/questions|問題一覧|
|6|POST|/settings/subjects/:id/questions|問題追加|
|7|POST|/settings/subjects/:id/questions/:id/|問題編集|
|8|DELETE|/settings/subjects/:id/questions/:id/|問題削除|
|9|GET|/settings/users|受験者一覧|
|10|GET|/settings/users/:id|受験者詳細|
|11|POST|/settings/users|受験者追加|
|12|POST|/settings/users/:id|受験者編集|
|13|DELETE|/settings/users/:id|受験者削除|
|14|GET|/settings/users/:id/subjects|受験科目一覧|
|15|POST|/settings/users/:id/subjects|受験科目追加|
|16|DELETE|/settings/users/:id/subjects/:id/|受験科目削除|
|17|GET|/settings/users/:id/subjects/:id/|解答結果取得|


## 受験機能
|API ID|メソッド|URI|コメント|
|---|---|---|---|
|1|GET|/settings/users/:id/tests|受験科目一覧|
|2|GET|/tests/:id/|問題取得|
|3|POST|/tests/:id/|問題解答|


# API機能詳細
## テスト一覧
* 作成したテストの一覧を取得する
* 管理者以外のユーザーはエラー（管理者機能は以下同文）

## テスト作成
* テスト科目を作成する
* 以下の項目を科目の基本情報として登録する

|パラメータ|意味|
|---|---|
|id|テスト科目ID|
|name|テストの科目名|
|limit|制限時間|
|summary|概要|
|total_questions|設問数|
|total_scoring|配点|
|description|説明（但し書きや注意事項など？）|

## テスト編集
* 作成したテスト科目の基本情報を編集する
* 変更箇所のみ更新する
> テスト科目idを指定して編集する

## テスト削除
* 作成したテストを削除する
> テスト科目idを指定して削除する

## 問題一覧
*

## 問題追加
*

## 問題編集
*

## 問題削除
*

## 受験者一覧
*

## 受験科目追加
*
