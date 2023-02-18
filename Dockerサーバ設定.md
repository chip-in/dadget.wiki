## DockerHub
https://hub.docker.com/r/chipin/rn-mongodb-dadget

## docker-compose設定例
https://github.com/chip-in/dadget/blob/main/docker-server/docker-compose.yml

## Docker起動時環境変数
|環境変数名|説明|
|---|---|
|CORE_SERVER|コアサーバURL|
|RN_NAME|リソースノード名|
|ACCESS_CONTROL_ALLOW_ORIGIN|Access-Control-Allow-Origin レスポンスヘッダー|
|LOG_LEVEL|ログ出力レベル（デフォルトはinfo）|
|LOG_MAX_LENGTH|ログ文字列最大長（デフォルト1024）|
|USE_LOG_UPLOADER|文字列等が設定されている場合にログアップローダを使用する|
|ACCESS_TOKEN|JWT認証トークン|
|TOKEN_UPDATE_PATH|JWT更新パス|
|MONGODB_URL|MongoDB接続URI|
|MONGODB_SSL_VALIDATE|MongoDB接続オプションのsslValidate|
|MONGODB_SSL_CA|MongoDB接続オプションのsslCA|
|MONGODB_TLS_INSECURE|MongoDB接続オプションのtlsInsecure|
|MONGODB_USE_TRANSACTION|1の場合MongoDBのトランザクションを使用する。MongoDBはレプリカセット構成でなければならない。|
|MONGODB_{XXX}|{XXX}部分にMongoDB接続オプションを指定して設定可能|