# py_monopla/authモジュール

## クラス
### SipfAuthクラス
認証情報の保持と保持している認証情報を元にHTTPのAuthorizationで使用する値を生成するメソッドが含まれます。

#### メンバー変数
| 変数名 | 意味 | 値 |
|---|---|---|
| user_name | ユーザー名 | 文字列 |
| password | パスワード | 文字列 |

#### メソッド
##### basic_auth_value()
`user_name`、`password`からHTTPベーシック認証のパラメータで指定するBASE64文字列を取得します。

## 関数
### get_auth_info(auth)

パラメータ  
`auth`: 取得した認証情報を格納するSipfAuthクラスのインスタンス

戻り値
> `0`: 成功  
> `-1`: 失敗  
> `-1未満`: HTTPエラー(ステータスコード × -1) 例: ステータス451の場合`-451`