|  |  |
|:-----------|------------:|
| adapter|使用するデータベース種類 |
| adapter|文字コード |
| reconnect|再接続するかどうか |
| database|データベース名 |
| pool|コネクションプーリングで使用するコネクションの上限 |
| username|ユーザー名 |
| password|パスワード |
| host|MySQLが動作しているホスト名 |

```yaml:sample
development:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: [アプリ名]_development
  pool: 5
  username:設定したユーザー名
  password:設定したパスワード
  host: localhost

test:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: [アプリ名]_test
  pool: 5
  username:設定したユーザー名
  password:設定したパスワード
  host: localhost

production:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: [アプリ名]_production
  pool: 5
  username:設定したユーザー名
  password:設定したパスワード
  host: localhost
```

https://qiita.com/ryouya3948/items/ba3012ba88d9ea8fd43d
