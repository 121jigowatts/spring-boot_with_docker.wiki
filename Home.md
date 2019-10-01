# Welcome to the spring-boot_with_docker wiki!

### ローカルPCへのMongoDBのインストールメモ

```
$ brew tap mongodb/brew
$ brew install mongodb-community
```

#### データ格納用ディレクトリの作成

デフォルトでは`/data/db`となっている。ディレクトリを作成しないとエラーで落ちる。

```
$ sudo mkdir /var/lib/mongodb
```

### MongoDBの起動

```
$ sudo mongod --dbpath /var/lib/mongodb/
```
