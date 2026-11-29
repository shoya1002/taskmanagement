# backend（学習用 Spring Boot 環境）

Spring Boot と PostgreSQL の連携を学ぶための環境です。

- かんばんアプリ本体（React + IndexedDB）とはつながっていません。アプリのデータはこれまでどおりブラウザ内に保存されます。
- そのため、ここに書いた内容は `docs/` の要件定義には含めていません。

## 構成

| 項目 | 内容 |
|---|---|
| フレームワーク | Spring Boot 4.1.2（Java 21 / Gradle Wrapper） |
| DB | PostgreSQL 17（Docker コンテナ、[compose.yaml](compose.yaml)） |
| DB アクセス | Spring Data JPA |
| サンプル API | [task/](src/main/java/com/example/taskmanagement/task/) の `/api/tasks`（作成・一覧・取得・更新・削除） |

## 前提

- Docker Desktop がインストールされ、起動していること
- ターミナルで `docker version` を実行して Server の行が出ること
  - `docker` が見つからないときは、ターミナルを開き直すか `source ~/.zprofile` を実行します

## 起動

`backend/` で実行します。

```sh
docker compose up -d   # PostgreSQL を起動（初回はイメージのダウンロードで数分かかる）
./gradlew bootRun      # Spring Boot を起動（http://localhost:8080）
```

起動すると、`tasks` 表がエンティティから自動で作られます（`ddl-auto=update`）。

## 停止

```sh
# Spring Boot：bootRun を実行したターミナルで Ctrl+C
docker compose down      # PostgreSQL を停止（データは残る）
docker compose down -v   # PostgreSQL を停止し、データも削除する
```

## 動作確認

### ブラウザ（取得のみ）

Safari などのアドレス欄に貼り付けて開きます。`https://` ではなく `http://` です。

| URL | 内容 |
|---|---|
| http://localhost:8080/api/tasks | タスク一覧 |
| http://localhost:8080/api/tasks/1 | ID 1 のタスク |
| http://localhost:8080/actuator/health | 稼働確認（`"status":"UP"` なら正常） |

### curl（作成・更新・削除）

ブラウザのアドレス欄からは送れないので、ターミナルで実行します。

```sh
# 作成
curl -X POST localhost:8080/api/tasks -H 'Content-Type: application/json' \
  -d '{"title":"テスト","description":"確認用"}'

# 更新
curl -X PUT localhost:8080/api/tasks/1 -H 'Content-Type: application/json' \
  -d '{"title":"更新","description":"PUT"}'

# 削除（成功すると 204）
curl -X DELETE -w '%{http_code}\n' localhost:8080/api/tasks/1
```

### DB の中身を直接見る

```sh
docker compose exec postgres psql -U taskuser -d taskmanagement -c 'select * from tasks;'
```

## 接続設定

[application.properties](src/main/resources/application.properties) に書いてあります。環境変数を設定すると上書きできます。

| 環境変数 | 既定値 |
|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/taskmanagement` |
| `DB_USERNAME` | `taskuser` |
| `DB_PASSWORD` | `taskpass` |

パスワードは学習用の固定値です。外部に公開する環境では使わないでください。

## テスト

```sh
./gradlew test
open build/reports/tests/test/index.html   # 結果レポート
```

- テストは DB に接続するので、先に `docker compose up -d` を実行しておきます。
- 今あるテストは `contextLoads()`（アプリが起動して DB に接続できるかの確認）の1件だけです。API の動きは自動テストの対象外です。

## うまく動かないとき

| 症状 | 対処 |
|---|---|
| `Cannot connect to the Docker daemon` | Docker Desktop が止まっています。起動してから再実行します |
| `bootRun` が DB 接続エラーで止まる | `docker compose up -d` を先に実行し、`docker compose ps` で `healthy` になるのを待ちます |
| ポート 5432 / 8080 が使用中 | `lsof -nP -iTCP:5432 -sTCP:LISTEN` で使っているプロセスを確認します |
