# todo-app-ver2
todoアプリ※Spring Boot×DB連携

---

### Spring Boot × DB連携 ToDoアプリ構築手順書

#### 🧭 目的
Spring Bootとデータベース（H2）を使って、基本的なToDo管理APIを構築します。  
未経験者でも手順通りに進めれば、ローカル環境で動作確認できます。

---

#### 🛠️ 使用技術
- Java 17+
- Spring Boot 3.x
- Maven
- H2 Database（組み込み型）
- IntelliJ IDEA（Community版）
- Postman（APIテスト用）

---

#### 📁 プロジェクト構成（例）

```
demo/
├── src/
│   └── main/
│       ├── java/com/example/todo/
│       │   ├── TodoApplication.java
│       │   ├── controller/TodoController.java
│       │   ├── model/Todo.java
│       │   ├── repository/TodoRepository.java
│       │   └── service/TodoService.java
│       └── resources/
│           └── application.properties
├── pom.xml
├── request.http
```

---

#### 🚀 ステップ一覧

① プロジェクト作成
```bash
spring init --dependencies=web,data-jpa,h2 --name=todo-api-db todo-api-db
```

または [Spring Initializr](https://start.spring.io/) で以下を選択：
- Project: Maven
- Language: Java
- Dependencies: Spring Web, Spring Data JPA, H2 Database

---

② `Todo`エンティティ作成

```java
@Entity
public class Todo {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private boolean completed = false;

    // getter/setter省略（Lombok可）
}
```

---

③ `TodoRepository`作成

```java
public interface TodoRepository extends JpaRepository<Todo, Long> {
}
```

---

④ `TodoService`作成（任意）

```java
@Service
public class TodoService {
    @Autowired
    private TodoRepository repository;

    public List<Todo> findAll() {
        return repository.findAll();
    }

    public Todo save(Todo todo) {
        return repository.save(todo);
    }
}
```

---

⑤ `TodoController`作成

```java
@RestController
@RequestMapping("/todos")
public class TodoController {
    @Autowired
    private TodoService service;

    @GetMapping
    public List<Todo> getAll() {
        return service.findAll();
    }

    @PostMapping
    public Todo create(@RequestBody Todo todo) {
        return service.save(todo);
    }
}
```

---

⑥ `application.properties` 設定

```properties
spring.datasource.url=jdbc:h2:mem:todo-db
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
```

---

⑦ 起動と確認（詳細手順）

① アプリを起動
1. IntelliJで `TodoApplication.java` を開く
2. 上部の「▶」ボタンをクリック、または右クリック → `Run 'TodoApplication'`
3. コンソールに以下が出れば成功：
   ```
   Tomcat started on port(s): 8080 (http)
   Started TodoApplication in X.XXX seconds
   ```

② ブラウザで確認
- `http://localhost:8080/todos` にアクセス
- 初回は空の配列 `[]` が表示される

③ IntelliJの `.http` ファイルでAPI送信
- プロジェクト直下に `request.http` を作成し、以下を記述：

```http
POST http://localhost:8080/todos
Content-Type: application/json

{
  "title": "資料作成"
}
```

- `POST` の左にある「▶」をクリック
- レスポンス例：
```json
{
  "id": 1,
  "title": "資料作成",
  "completed": false
}
```

④ Postmanで確認（IntelliJが使えない場合）

1. Postmanをインストールして起動
    - [公式サイト](https://www.postman.com/downloads/) から無料でダウンロード可能

2. 新しいリクエストを作成
    - 左上の「＋」をクリック
    - メソッド：`POST`
    - URL：`http://localhost:8080/todos`

3. リクエストBodyを設定
    - 下部のタブから `Body` を選択
    - `raw` を選択
    - 右側のフォーマット選択で `JSON` を選ぶ
    - 以下を入力：

```json
{
  "title": "資料作成"
}
```

4. 「Send」ボタンをクリック
    - 下部にレスポンスが表示されれば成功！

---

#### ✅ 補足

- H2コンソール：`http://localhost:8080/h2-console`
    - JDBC URL: `jdbc:h2:mem:todo-db`
- `.http` ファイルは IntelliJで直接APIテスト可能
- DBをPostgreSQLやMySQLに変更する場合は `application.properties` を調整

---

#### 📚 参考リンク
- [Spring Boot公式ドキュメント](https://spring.io/projects/spring-boot)
- [Spring Data JPA入門](https://spring.io/projects/spring-data-jpa)
- [H2 Database](https://www.h2database.com/html/main.html)
```

---
