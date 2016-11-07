# 環境構築
## DB環境構築
1. postgres94のインストール
2. postgresにスーパー権限ユーザーでログイン
3. timekeeperユーザー作成 `CREATE USER timekeeper WITH PASSWORD 'timekeeper';`
4. timekeeperユーザーにスーパーユーザー権限付与 `ALTER ROLE timekeeper WITH SUPERUSER;`
5. timekeeperユーザーでログインし直す
6. time_keeperデータべースを作成 `CREATE DATABASE time_keeper;`

## コーディング規約
googleの規約に従う。

### eclipse
1. [eclipse-java-google-style.xml](https://github.com/google/styleguide/blob/gh-pages/eclipse-java-google-style.xml) をPC上に保存する
2. eclipse の Preferences を起動
3. Java > Code Style > Formatter を選択
4. import を選択し、保存した xml ファイルを指定する
5. Apply をするなり OK を押下するなりして変更を保存する

プロジェクト単位で変更したいなら Preferences ではなく Project の property から同じように設定できるんじゃない？

