## Start container
```
docker compose up -d
//コンテナをバックグラウンドで起動
```

```
docker compose up
//default
```

```
docker-compose up --build
//イメージのビルドから始めてコンテナを起動
```

## Enter Conatainer command
1. `docker compose exec rails /bin/bash`
1. `docker compose exec next /bin/bash`

## Docker command Options
オプション名 | 効果
-- | --
--force | 生成ファイルと同名のファイルが存在する場合は上書きする
--api | APIモードのRailsアプリとして新規作成する
--database=mysql | DBとしてMySQLを利用する
--skip-action-cable | Action Cable関連の設定ファイルの作成をスキップする
--skip-sprockets | Sprockets の設定をスキップする
--skip-turbolinks | Turbolinks の設定をスキップする
--skip-webpack-install | webpackのインストールをスキップする
-skip-test | minitest の設定をスキップする
--skip-bundle | 新規作成時のbundle install実行をスキップする


