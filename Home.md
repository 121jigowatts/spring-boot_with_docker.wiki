# Welcome to the spring-boot_with_docker wiki!

## MongoDB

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

## Docker

### Dockerイメージの作成

ビルドによって生成されたjarファイルを引数に指定します。`JAR_FILE`はDockerfileに定義されています。

```
$ docker build -t springboot-docker:0.0.1-SNAPSHOT ./ --build-arg JAR_FILE=./build/libs/spring-boot_with_docker-0.0.1-SNAPSHOT.jar
```

### Dockerコンテナの生成／起動

SpringBootアプリケーションはデフォルトで8080ポートで実行されますが、ホスト側のポートは3000にマッピングしています。また、コンテナ名は`springboot-app`としています。

```
$ docker run --name springboot-app -p 3000:8080 springboot-docker:0.0.1-SNAPSHOT
```

### Dockerコンテナの停止／起動

次のコマンドでコンテナ名を指定して停止します。

```
$ docker stop springboot-app
```

停止したコンテナを起動するには次のコマンドを実行します。

```
$ docker start springboot-app
```
