# 環境構築
## DB環境構築
1. postgres94のインストール
2. postgresにスーパー権限ユーザーでログイン
3. timekeeperユーザー作成 `CREATE USER timekeeper WITH PASSWORD 'timekeeper';`
4. timekeeperユーザーにスーパーユーザー権限付与 `ALTER ROLE timekeeper WITH SUPERUSER;`
5. timekeeperユーザーでログインし直す
6. time_keeperデータべースを作成 `CREATE DATABASE time_keeper;`
