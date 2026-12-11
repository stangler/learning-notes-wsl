---
title: 学習メモ（1/2）
---

<style>
table { border-collapse: collapse !important; width: 100% !important; margin: 1.2em 0 !important; }
th, td { border: 1px solid #888 !important; padding: 8px 12px !important; text-align: left !important; }
th { background: #f0f0f0 !important; font-weight: 600 !important; }
pre { background: #f6f8fa !important; border: 1px solid #ccc !important; border-radius: 6px !important; padding: 12px 14px !important; overflow-x: auto !important; }
code { background: #f0f3f6 !important; padding: 0.15em 0.35em !important; border-radius: 4px !important; }
pre code { background: transparent !important; border: none !important; padding: 0 !important; }
</style>
# Laravel・Rails・Django・Spring Boot 学習メモ（並行学習 1/2）

WSL2（Ubuntu）上で、8つのフレームワークを同じ課題で学んだ記録のうち、**Laravel・Rails・Django・Spring Boot の4つ**をまとめたファイルです。**まず「早見表」を見て、細かい点は各モジュールで確認する**使い方を想定しています。

> 表が横に長くなりすぎないよう、8つを2つのファイルに分けています。残りの4つ（Next.js・Next.js + Go・Rust・Go）は [学習メモ（2/2）](part2.html) にあります。

|略称|正式な呼び方|言語|
|---|---|---|
|Laravel|Laravel（PHP 版）|PHP|
|Rails|Ruby on Rails|Ruby|
|Django|Django|Python|
|Spring Boot|Spring Boot|Java|

## 目次

- [進捗](#進捗)
- [0. 早見表（まずここだけ）](#0-早見表まずここだけ)
- [モジュール1：環境構築と全体像](#モジュール1環境構築と全体像)
- [モジュール2：ルーティングとコントローラ](#モジュール2ルーティングとコントローラ)
- [モジュール3：ビュー・テンプレート（Blade 課題）](#モジュール3ビューテンプレートblade-課題)
- [モジュール4：バリデーションとフォーム](#モジュール4バリデーションとフォーム)
- [モジュール5：Eloquent基礎（モデルと公開スコープ）](#モジュール5eloquent基礎モデルと公開スコープ)
- [つまずき早見表（症状 → 対処）](#つまずき早見表症状--対処)

## 進捗

|モジュール|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|1 環境構築と全体像|✅|✅|✅|✅|
|2 ルーティングとコントローラ|✅|✅|✅|✅|
|3 ビュー・テンプレート|✅|✅|✅|✅|
|4 バリデーションとフォーム|✅|✅|✅|✅|
|5 Eloquent基礎（モデルと公開スコープ）|✅|✅|✅|✅|
|6 （次の課題）|⬜|⬜|⬜|⬜|

> **ノート：追記のしかた**
>
> 新しいモジュールは、**どちらのファイルにも**「つまずき早見表」の**手前**に `## モジュールN：…` として追加する。あわせて、この「進捗」の表、目次、早見表（コマンド・テンプレートなど）も更新する。

---

## 0. 早見表（まずここだけ）

### 一言でいうと

|フレームワーク|特徴|
|---|---|
|Laravel|部品が揃った PHP のフルスタック。`artisan` コマンドで何でも生成|
|Rails|「設定より規約」の Ruby フレームワーク。`rails` コマンドで生成|
|Django|「プロジェクト」と「アプリ」の2層構造。Python のフルスタック。`manage.py` が中心|
|Spring Boot|アノテーションで設定する Java のフルスタック。JPA で ORM、Thymeleaf でテンプレート|

### コマンド早見表

|やること|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|新規作成|`composer create-project laravel/laravel <名前>`|`rails new <名前>`|`django-admin startproject config .`（事前に `mkdir` / `cd`）|`curl https://start.spring.io/starter.tgz -d ... \| tar -xzvf -`（Spring Initializr）|
|アプリ作成|組み込み|組み込み|`python manage.py startapp articles`|組み込み|
|開発サーバー|`php artisan serve`|`rails server`|`python manage.py runserver`|`./mvnw spring-boot:run`|
|対話コンソール|`php artisan tinker`|`rails console`|`python manage.py shell`|`CommandLineRunner`|
|マイグレーション|`php artisan migrate`|`rails db:migrate`|`python manage.py migrate`|`ddl-auto=create-drop`|
|ルート確認|`php artisan route:list`|`rails routes`|`show_urls`（拡張）|Actuator 等が必要|
|型・コンパイル|なし|なし|なし|コンパイルあり（Maven）|

### テンプレート早見表（モジュール3）

|やること|Laravel（Blade）|Rails（ERB）|Django（Template）|Spring Boot（Thymeleaf）|
|---|---|---|---|---|
|出力（自動エスケープ）|`{{ $x }}`|`<%= x %>`|`{{ x }}`|`th:text="${x}"`|
|エスケープ解除|`{!! $x !!}`|`raw x`|`{{ x\|safe }}`|`th:utext="${x}"`|
|繰り返し|`@foreach`|`each`|`{% for %}`|`th:each`|
|条件分岐|`@if`|`if`|`{% if %}`|`th:if`|
|部品化|`<x-card>`|パーシャル|`{% include %}`|`th:fragment` + `th:replace`|

### バリデーション早見表（モジュール4）

|やること|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|検証の置き場所|FormRequest|モデル|フォームクラス|フォームクラス + アノテーション|
|必須 / 最大100文字|`required` / `max:100`|`presence` / `length`|`CharField(max_length=100)`|`@NotBlank` / `@Size(max = 100)`|
|失敗時|302 リダイレクト|422 で再描画|422 で再描画|200 で再描画|
|入力値の復元|`old()`|自動|自動|`th:field`（自動）|
|日本語化|`lang/ja`|`ja.yml`|`LANGUAGE_CODE = 'ja'`|`messages_ja.properties`|

### ORM・スコープ早見表（モジュール5）

|やること|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|モデル定義|`class Article extends Model`|`class Article < ApplicationRecord`|`class Article(models.Model)`|`@Entity class Article`|
|テーブル作成|`make:migration`|`rails generate migration`|`makemigrations`|`ddl-auto`|
|公開済みスコープ|`scopePublished`|`scope :published`|`QuerySet.published()`|`findBy...LessThanEqual...(now)`|
|許可する属性|`$fillable`|`permit`|`Meta.fields`|フォームクラス（DTO）|
|作成|`Article::create($request->validated())`|`Article.new(article_params)`|`form.save()`|`articleRepository.save(article)`|
|テスト実行|`php artisan test`|`bin/rails test`|`python manage.py test`|`./mvnw test`|

### 作業ディレクトリと URL

- Laravel / Rails / Django は開発サーバーを立てると、ブラウザで `http://localhost:8000`（Rails は `3000`）にウェルカムページが出る
- Spring Boot は `8080` で起動するが、ウェルカムページは無い。`/` にアクセスすると Whitelabel Error Page（404）になる

---

## モジュール1：環境構築と全体像

### このモジュールのゴール

1. 開発サーバーを起動する（Spring Boot 以外はウェルカムページが表示される）
2. コンソールで User を「作成 → 取得 → 削除」する（Spring Boot は `CommandLineRunner` で代用）

### 1-1. 環境構築の比較

|項目|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|言語の導入|mise で PHP 8.3 をソースからビルド|mise で Ruby をソースからビルド|mise で Python 3.12|mise で Java（Temurin 25）|
|追加ツール|Composer|`gem install rails`|uv（`uv venv` / `uv pip install`）|Maven Wrapper（`./mvnw`）|
|作成コマンド|`composer create-project`|`rails new`|`mkdir` / `cd` の後に `django-admin startproject config .` + `python manage.py startapp articles`|`curl https://start.spring.io/starter.tgz -d ... \| tar -xzvf -`（Spring Initializr）|
|初期 DB|設定が必要|`rails db:create`|SQLite（デフォルト）|H2（インメモリ）|
|必要バージョン|PHP 8.3|記載なし|Python 3.12|Java 17 以上|

### 1-2. 課題: User を作成 → 取得 → 削除

#### 操作の対応表

|操作|Laravel（tinker）|Rails（console）|Django（shell）|Spring Boot（Runner）|
|---|---|---|---|---|
|作成|`User::create([...])`|`User.create(...)`|`User.objects.create_user(...)`|`userRepository.save(user)`|
|1件取得|`User::first()`|`User.first`|`User.objects.first()`|`userRepository.findById(id).orElse(null)`|
|全件取得|`User::all()`|`User.all`|`User.objects.all()`|`userRepository.findAll()`|
|削除|`$user->delete()`|`user.destroy`|`user.delete()`|`userRepository.deleteById(id)`|
|件数|`User::count()`|`User.count`|`User.objects.count()`|`userRepository.count()`|

> **注意：Spring Boot には tinker のような対話環境がありません**
>
> Spring Boot は **`CommandLineRunner` コンポーネントとして実行**しました。

> **注意：パスワードの扱いが違います**
>
> Laravel は `bcrypt()` を自分で呼ぶ、Spring Boot・Rails は**ハッシュ化されない**（今回の使い捨て行は平文のまま）。

---

### Laravel

#### 環境構築

- WSL2（Ubuntu 22.04）上で、導入済みの mise を使い、PHP 8.3 をソースからビルドしてインストール
- Ubuntu に導入済みだった Composer で Laravel プロジェクトを作成
- `php artisan serve` で開発サーバーを起動し、ウェルカムページを確認

#### 課題: tinker で User を1件作って取得する

前提: `.env` の DB 設定が完了し、`php artisan migrate` で `users` テーブルが作成済みであること。

```bash
php artisan tinker
```

```php
$user = App\Models\User::create([
    'name'     => 'Test User',
    'email'    => 'test@example.com',
    'password' => bcrypt('password'),
]);

App\Models\User::first()->toArray();
App\Models\User::all();

$user = App\Models\User::first();
$user->delete();

App\Models\User::count();
App\Models\User::first();
```

```bash
exit
```

#### つまずいた点

- `apt update` を忘れるとパッケージが 404 Not Found で取得できない
- PHP 拡張（mbstring、openssl、pdo、xml、curl、zip など）は、依存ライブラリを入れておけばビルドに有効になる。確認は `php -m`
- tinker を `exit` して再起動すると、変数 `$user` はリセットされる
- `Call to a member function toArray() on null` は削除成功の証拠（`first()` が `null` を返す）

---

### Rails

#### 環境構築

- WSL2（Ubuntu）上で、導入済みの mise を使って Ruby をソースからビルドしてインストール
- `gem install rails` で Rails をインストール
- `rails new` でプロジェクトを作成し、`bundle install` と `rails db:create` を実行
- `rails server` で開発サーバーを起動し、ウェルカムページを確認

#### 課題: rails console で User を1件作って取得する

前提:

```bash
rails generate scaffold User name:string email:string password:string
rails db:migrate
rails console
```

```ruby
user = User.create(
  name: 'Test User',
  email: 'test@example.com',
  password: 'password'
)

User.first
User.all

user = User.first
user.destroy

User.count
User.first
```

```bash
exit
```

#### つまずいた点

- `apt update` を忘れるとパッケージが 404 Not Found で取得できない
- Ruby のビルドに必要な依存ライブラリ（`libssl-dev`、`libyaml-dev`、`zlib1g-dev`、`libgmp-dev`）は事前に入れておく
- `NameError: uninitialized constant User` は User モデルが無いときのエラー → `rails generate scaffold User name:string email:string password:string` と `rails db:migrate` で解決
- 削除後に `User.first` が `nil` を返すので、続けてメソッドを呼ぶと `NoMethodError` になる → `User.count` で確認する

---

### Django

#### 環境構築

- WSL2（Ubuntu）上で、導入済みの mise を使って Python 3.12 をインストール（`mise use python@3.12`）
- `mkdir django-wsl && cd django-wsl` で作業ディレクトリを作成（`startproject` の末尾 `.` は「今のディレクトリに作る」指定のため、先に用意する）
- uv で仮想環境を作成し、Django をインストール（`uv venv && uv pip install django`）
- `django-admin startproject config .` でプロジェクト作成、`python manage.py startapp articles` でアプリ作成
- `config/settings.py` の `INSTALLED_APPS` に `articles` を追加
- `python manage.py runserver` で開発サーバーを起動し、ウェルカムページを確認

#### 課題: shell で User を1件作って取得する

```bash
uv run python manage.py shell
```

```python
from django.contrib.auth.models import User

user = User.objects.create_user(
    username="testuser",
    email="test@example.com",
    password="password"
)

User.objects.first()
User.objects.all()

user.delete()

User.objects.count()
```

```bash
exit()
```

#### つまずいた点

- `mise use python@3.12`（@区切り）が正しい書式。`mise use python 3.12`（スペース区切り）は不正
- `INSTALLED_APPS` に `articles` を追加しないとテンプレートが見つからない（`TemplateDoesNotExist`）
- `sed` での改行含む置換は `s` コマンドではなく `a`（append）コマンドを使う

---

### Spring Boot

#### 環境構築

- WSL2（Ubuntu）上で、導入済みの mise を使って Java（Temurin 25）をインストール（`mise use java@temurin-25`）
- Spring Initializr（curl）でプロジェクトを作成。依存関係は `web`、`thymeleaf`、`data-jpa`、`h2`
- `./mvnw spring-boot:run` で開発サーバーを起動し、起動ログの `Started ...Application` を確認（ウェルカムページは無く、`/` は 404 の Whitelabel Error Page になる）

#### プロジェクト作成コマンド

```bash
curl https://start.spring.io/starter.tgz \
  -d type=maven-project \
  -d language=java \
  -d javaVersion=25 \
  -d groupId=com.example \
  -d artifactId=springboot-wsl \
  -d name=springboot-wsl \
  -d packageName=com.example.springbootwsl \
  -d dependencies=web,thymeleaf,data-jpa,h2 \
  -d baseDir=springboot-wsl \
  | tar -xzvf -
cd springboot-wsl
```

`baseDir` を指定すると展開時にディレクトリが作られるため、事前の `mkdir` は不要。

#### 課題: CommandLineRunner で User を1件作って取得する

Spring Boot には tinker のような対話シェルが標準ではないため、`CommandLineRunner`（アプリ起動時に1回だけ実行されるコンポーネント）で同じ流れを実装します。

**ディレクトリを作成**

```bash
mkdir -p src/main/java/com/example/springbootwsl/entity
mkdir -p src/main/java/com/example/springbootwsl/repository
```

**User エンティティ（`entity/User.java`）**

```java
package com.example.springbootwsl.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String email;
    private String password;

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }
}
```

**UserRepository（`repository/UserRepository.java`）**

```java
package com.example.springbootwsl.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import com.example.springbootwsl.entity.User;

public interface UserRepository extends JpaRepository<User, Long> {
}
```

**CommandLineRunner（`DemoRunner.java`）**

```java
package com.example.springbootwsl;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import com.example.springbootwsl.entity.User;
import com.example.springbootwsl.repository.UserRepository;

@Component
public class DemoRunner implements CommandLineRunner {

    private final UserRepository userRepository;

    public DemoRunner(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    @Transactional
    public void run(String... args) {
        User user = new User();
        user.setName("Test User");
        user.setEmail("test@example.com");
        user.setPassword("password");
        userRepository.save(user);
        System.out.println("[create] id=" + user.getId() + " name=" + user.getName());

        User found = userRepository.findById(user.getId()).orElse(null);
        System.out.println("[find] id=" + found.getId() + " email=" + found.getEmail());

        long count = userRepository.count();
        System.out.println("[all] count=" + count);

        userRepository.deleteById(user.getId());
        System.out.println("[delete] done");

        long afterCount = userRepository.count();
        System.out.println("[count] " + afterCount);
    }
}
```

**H2 DB の設定（`application.properties`）**

```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
```

**実行して確認**

```bash
./mvnw spring-boot:run
```

コンソール出力:

```
[create] id=1 name=Test User
[find] id=1 email=test@example.com
[all] count=1
[delete] done
[count] 0
```

#### つまずいた点

- `mise use java@temurin-25`（@区切り）が正しい書式
- H2 データベースでは `user` は予約語なので、`@Table(name = "users")` が必要。`@Entity` だけだとテーブル名が `user` になり SQL エラーになる
- `ddl-auto=create-drop` は起動時にテーブルを作成、終了時に削除する。開発中の学習に適している
- JPA のエンティティクラスには `@Entity` と `@Id` が必須

---

## モジュール2：ルーティングとコントローラ

### このモジュールのゴール

記事（articles）の CRUD 用 **7 ルート**を一括で定義し、ルート一覧で確認する。

### 2-1. 一括定義の比較

|項目|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|一括定義|`Route::resource('articles', ArticleController::class)`|`resources :articles`|手書き（7ルート）|アノテーション7つ|
|書く場所|`routes/web.php`|`config/routes.rb`|`articles/urls.py` + `config/urls.py`|`ArticleController.java`|
|コントローラ|クラス（`ArticleController`）|クラス（`ArticlesController`）|関数ベースビュー|クラスメソッド|
|置き場所|`app/Http/Controllers/ArticleController.php`|`app/controllers/articles_controller.rb`|`articles/views.py`|`controller/ArticleController.java`|
|生成コマンド|`php artisan make:controller`|`rails generate controller`|なし（手書き）|なし（手書き）|
|ルート確認|`php artisan route:list`|`rails routes`|`show_urls`（拡張）|Actuator 等が必要|
|ルート名|あり（`articles.index`）|あり（`article`）|あり（`articles:index`）|なし（デフォルト）|
|パラメータ表記|`{article}`|`:id`|`<int:pk>`|`{id}`|
|URL パラメータの受け取り|引数 `show(string $id)`|`params[:id]`|引数 `show(request, pk)`|`@PathVariable Long id`|

### 2-2. 記事 CRUD の 7 ルート対応表

|HTTP メソッド|URL|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|---|
|GET|`/articles`|`index`|`index`|`index`|`index()`|
|GET|`/articles/create`（Rails は `new`）|`create`|`new`|`create`|`create()`|
|POST|`/articles`|`store`|`create`|`store`|`store()`|
|GET|`/articles/{id}`|`show`|`show`|`show`|`show()`|
|GET|`/articles/{id}/edit`|`edit`|`edit`|`edit`|`edit()`|
|PUT / PATCH|`/articles/{id}`|`update`|`update`|`update`|`update()`|
|DELETE|`/articles/{id}`|`destroy`|`destroy`|`destroy`|`destroy()`|

> **ヒント：覚え方**
>
> Laravel・Django の `create`/`store` が、Rails では `new`/`create` に対応する（名前が1つずれる）。

### 2-3. 7 ルートの URL とルート名（Laravel / Rails / Django）

|HTTP メソッド|URL|アクション|Laravel のルート名|Rails のルート名|Django のルート名|
|---|---|---|---|---|---|
|GET|`/articles`|`index`|`articles.index`|`articles`|`articles:index`|
|GET|`/articles/create`（Rails は `/articles/new`）|`create` / `new`|`articles.create`|`new_article`|`articles:create`|
|POST|`/articles`|`store` / `create`|`articles.store`|`articles`|`articles:store`|
|GET|`/articles/{article}`（Rails は `:id`）|`show`|`articles.show`|`article`|`articles:show`|
|GET|`/articles/{article}/edit`|`edit`|`articles.edit`|`edit_article`|`articles:edit`|
|PUT / PATCH|`/articles/{article}`|`update`|`articles.update`|`article`|`articles:update`|
|DELETE|`/articles/{article}`|`destroy`|`articles.destroy`|`article`|`articles:destroy`|

#### ルート名とは（Spring Boot にない理由）

ルート名は、URL に付ける「あだ名」。リンクを作るときに URL を直接書かず、あだ名を使える。URL を変えても、定義の1か所を直せばリンク側は直さずに済む。

**Laravel（あだ名あり）**

```php
Route::get('/articles/{id}', ...)->name('articles.show');  // 定義時にあだ名を付ける
route('articles.show', 1)                                  // リンク作成：あだ名と値を渡す → /articles/1
```

**Spring Boot（あだ名なし）**

あだ名も関数の名前も使わず、リンクに URL の形を直接書く。

```html
<a th:href="@{/articles/{id}(id=${article.id})}">
```

URL を変えると、この書き方をしたリンクをすべて探して直す必要がある。

|フレームワーク|リンクの作り方|URL を変えたとき|
|---|---|---|
|Laravel / Rails / Django|あだ名を渡す|定義の1か所だけ直す|
|Spring Boot|URL を直接書く|リンクを全部直す|

---

### Laravel

#### やったこと

- `routes/web.php` に `Route::resource('articles', ArticleController::class)` を追加し、7 ルートを一括定義
- `php artisan make:controller ArticleController` でコントローラを生成
- `php artisan route:list` で 7 ルートを確認
- `ArticleController` に 7 アクションを実装し、ブラウザで `/articles`、`/articles/create`、`/articles/1`、`/articles/1/edit` を確認

```php
class ArticleController extends Controller
{
    public function index()
    {
        return '記事一覧ページ';
    }

    public function create()
    {
        return '記事作成フォーム';
    }

    public function store(Request $request)
    {
        return '記事を保存しました';
    }

    public function show(string $id)
    {
        return '記事詳細: ID = ' . $id;
    }

    public function edit(string $id)
    {
        return '記事編集フォーム: ID = ' . $id;
    }

    public function update(Request $request, string $id)
    {
        return '記事を更新しました: ID = ' . $id;
    }

    public function destroy(string $id)
    {
        return '記事を削除しました: ID = ' . $id;
    }
}
```

#### つまずいた点

- `Route::resource()` を書いただけではコントローラが存在しないため、`php artisan route:list` が `ReflectionException` を出す → 先に `php artisan make:controller` を実行する
- コントローラの名前空間は `App\Http\Controllers` でなければならない

---

### Rails

#### やったこと

- `config/routes.rb` に `resources :articles` を追加し、7 ルートを一括定義
- `rails generate controller Articles` でコントローラを生成
- `rails routes` で 7 ルートを確認
- `ArticlesController` に 7 アクションを実装し、ブラウザで `/articles`、`/articles/new`、`/articles/1`、`/articles/1/edit` を確認

```ruby
class ArticlesController < ApplicationController
  def index
    render plain: '記事一覧ページ'
  end

  def new
    render plain: '記事作成フォーム'
  end

  def create
    render plain: '記事を保存しました'
  end

  def show
    render plain: "記事詳細: ID = #{params[:id]}"
  end

  def edit
    render plain: "記事編集フォーム: ID = #{params[:id]}"
  end

  def update
    render plain: "記事を更新しました: ID = #{params[:id]}"
  end

  def destroy
    render plain: "記事を削除しました: ID = #{params[:id]}"
  end
end
```

#### つまずいた点

- Rails のコントローラ名は複数形（`ArticlesController`）、Laravel は単数形（`ArticleController`）
- URL パラメータは、Rails では `params[:id]`、Laravel では引数で受け取る

---

### Django

#### やったこと

- `articles/urls.py` を手書きで作成し、記事CRUDの7ルートを定義
- `config/urls.py` に `path("articles/", include("articles.urls"))` を追加
- `articles/views.py` に7つのアクション（関数ベースビュー）を実装
- ブラウザで `/articles/`、`/articles/create/`、`/articles/1/` などにアクセスし、各アクションが呼ばれることを確認

**`articles/urls.py`**

```python
from django.urls import path
from . import views

app_name = "articles"

urlpatterns = [
    path("", views.index, name="index"),
    path("create/", views.create, name="create"),
    path("store/", views.store, name="store"),
    path("<int:pk>/", views.show, name="show"),
    path("<int:pk>/edit/", views.edit, name="edit"),
    path("<int:pk>/update/", views.update, name="update"),
    path("<int:pk>/destroy/", views.destroy, name="destroy"),
]
```

**`config/urls.py`**

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("articles/", include("articles.urls")),
]
```

**`articles/views.py`**

```python
from django.http import HttpResponse

def index(request):
    return HttpResponse("記事一覧ページ")

def create(request):
    return HttpResponse("記事作成フォーム")

def store(request):
    return HttpResponse("記事を保存しました")

def show(request, pk):
    return HttpResponse(f"記事詳細: ID = {pk}")

def edit(request, pk):
    return HttpResponse(f"記事編集フォーム: ID = {pk}")

def update(request, pk):
    return HttpResponse(f"記事を更新しました: ID = {pk}")

def destroy(request, pk):
    return HttpResponse(f"記事を削除しました: ID = {pk}")
```

#### つまずいた点

- Django には `Route::resource()` や `resources` のような一括定義がない。7ルートを手書きで定義する
- Django のルート確認コマンド（`route:list` 相当）は標準ではない。`django-extensions` を入れると `show_urls` が使える
- ルート `/` には何も定義していないので、`/articles/` からアクセスする必要がある

---

### Spring Boot

#### やったこと

- `ArticleController.java` にアノテーションで記事CRUDの7ルートを定義
- `@GetMapping`、`@PostMapping`、`@PutMapping`、`@DeleteMapping` で HTTP メソッドと URL を対応付ける
- `@ResponseBody` で文字列を直接返す
- ブラウザで `/articles`、`/articles/create`、`/articles/1`、`/articles/1/edit` にアクセスし、各アクションが呼ばれることを確認

```java
package com.example.springbootwsl.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
public class ArticleController {

    @GetMapping("/articles")
    @ResponseBody
    public String index() {
        return "記事一覧ページ";
    }

    @GetMapping("/articles/create")
    @ResponseBody
    public String create() {
        return "記事作成フォーム";
    }

    @PostMapping("/articles")
    @ResponseBody
    public String store() {
        return "記事を保存しました";
    }

    @GetMapping("/articles/{id}")
    @ResponseBody
    public String show(@PathVariable Long id) {
        return "記事詳細: ID = " + id;
    }

    @GetMapping("/articles/{id}/edit")
    @ResponseBody
    public String edit(@PathVariable Long id) {
        return "記事編集フォーム: ID = " + id;
    }

    @PutMapping("/articles/{id}")
    @ResponseBody
    public String update(@PathVariable Long id) {
        return "記事を更新しました: ID = " + id;
    }

    @DeleteMapping("/articles/{id}")
    @ResponseBody
    public String destroy(@PathVariable Long id) {
        return "記事を削除しました: ID = " + id;
    }
}
```

#### つまずいた点

- アノテーションを使う場合は import 文を忘れない。`@ResponseBody`、`@PostMapping`、`@PutMapping`、`@DeleteMapping` など
- `@Controller` を使うとデフォルトでテンプレートを返す。文字列を直接返す場合は `@ResponseBody` が必要
- Spring Boot のルート確認は標準ではできない。Spring Boot Actuator などを追加する必要がある

---

## モジュール3：ビュー・テンプレート（Blade 課題）

### このモジュールのゴール

記事一覧・記事詳細の 2 画面を、**共通レイアウト付き**で作る。あわせて次の 4 点を押さえる。

1. レイアウト継承（共通のヘッダー・フッターを 1 か所で書く）
2. 値の出力と**エスケープ**（自動エスケープあり / なし）
3. 繰り返しと条件分岐
4. 部品化（コンポーネントとスロット）

データは DB を使わず、コントローラ（ハンドラ）に配列で固定。存在しない ID は 404。

### 3-1. 仕組みの比較

|項目|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|テンプレートエンジン|Blade|ERB|Django Template|Thymeleaf|
|ビューの場所|`resources/views/*.blade.php`|`app/views/`|`articles/templates/`|`src/main/resources/templates/*.html`|
|共通レイアウトの場所|`layouts/app.blade.php`|`layouts/articles.html.erb`|`articles/templates/layouts/base.html`|`templates/layout.html`|
|レイアウトの適用|`@extends('layouts.app')` と書く|**コントローラ名と同じ名前で自動適用**|子ビューで `{% extends %}` と書く|親レイアウトに `th:fragment` を定義し `th:replace` で呼ぶ|
|差し込み位置（レイアウト側）|`@yield('content')`|`yield`|`{% block content %}`|`th:replace="${content}"`|
|差し込み内容（ページ側）|`@section('content')`|ページ本体がそのまま入る|`{% block content %}`|`th:fragment="content"`|
|タイトルの差し替え|`@section('title', ...)`|`content_for :title`|`{% block title %}`|`th:text="${title}"`|
|描画の呼び出し|`view('articles.index', [...])`|インスタンス変数（`@articles`）|`render(request, "...", {...})`|`return "articles/index"` + `model.addAttribute`|
|ビューのパス表記|`articles.index`（ドット）|`articles/index`|スラッシュ（`articles/index.html`）|`articles/index`（スラッシュ）|

### 3-2. 出力・エスケープ・制御構文の比較

|項目|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|出力（エスケープあり）|`{{ $x }}`|`<%= x %>`|`{{ x }}`|`th:text="${x}"`|
|エスケープなし|`{!! $x !!}`|`raw x`|`{{ x\|safe }}`|`th:utext="${x}"`|
|繰り返し|`@foreach` / `@forelse`|`each`|`{% for %}`|`th:each`|
|条件分岐|`@if`|`if`|`{% if %}`|`th:if`|
|部品化|`<x-card>`|パーシャル|`{% include %}`|`th:fragment` + `th:replace`|
|部分テンプレート|`@include`|`render "partial"`|`{% include %}`|`th:replace="~{...}"`|
|リンク（URL 生成）|`route('articles.show', $id)`|`article_path(id)`|`{% url "articles:show" article.id %}`|`th:href="@{/articles/{id}(id=${article.id})}"`|

> **ヒント：覚え方**
>
> エスケープなしは名前が**危険を示す**（`raw` / `safe` / `{!! !!}` / `th:utext`）。普通に出力すれば安全、わざわざ書いたときだけ解除される。

> **注意：自動エスケープが基本**
>
> 4 つとも、**自動エスケープが基本**。信頼できる HTML にだけエスケープ解除を使う。

### 3-3. 動作確認

どのフレームワークも、同じ 3 点を確認しました。

- `/articles` → 一覧、リンク 3 件、共通ヘッダー・フッター
- `/articles/1` → 詳細、カード表示。エスケープなしは**太字**、通常出力は**タグが文字のまま**表示
- `/articles/99` → 404

---

### Laravel

#### ファイル構成

```
resources/views/
├── layouts/app.blade.php        共通レイアウト
├── components/card.blade.php    コンポーネント
└── articles/
    ├── index.blade.php          一覧
    └── show.blade.php           詳細
```

#### レイアウト（`layouts/app.blade.php`）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title') | Articles</title>
    <style>
        body { font-family: sans-serif; margin: 0; color: #222; }
        header { background: #ff2d20; padding: 12px 24px; }
        header a { color: #fff; font-weight: bold; text-decoration: none; }
        main { max-width: 720px; margin: 24px auto; padding: 0 16px; }
        footer { text-align: center; color: #888; padding: 24px; }
        .card { border: 1px solid #ddd; border-radius: 8px; padding: 16px; }
    </style>
</head>
<body>
    <header><a href="{{ route('articles.index') }}">Articles</a></header>
    <main>
        @yield('content')
    </main>
    <footer>laravel-wsl</footer>
</body>
</html>
```

#### コンポーネント（`components/card.blade.php`）

```html
<div class="card">
    <h2>{{ $title }}</h2>
    <div>{{ $slot }}</div>
</div>
```

#### 一覧（`articles/index.blade.php`）

```html
@extends('layouts.app')

@section('title', '記事一覧')

@section('content')
    <h1>記事一覧</h1>

    @if (count($articles) === 0)
        <p>記事なし</p>
    @else
        <ul>
            @foreach ($articles as $article)
                <li>
                    <a href="{{ route('articles.show', $article['id']) }}">{{ $article['title'] }}</a>
                </li>
            @endforeach
        </ul>
    @endif
@endsection
```

#### 詳細（`articles/show.blade.php`）

```html
@extends('layouts.app')

@section('title', $article['title'])

@section('content')
    <x-card>
        <x-slot:title>{{ $article['title'] }}</x-slot:title>

        <p>{!! $article['body'] !!}</p>
        <p>エスケープ表示: {{ $article['body'] }}</p>
    </x-card>

    <p><a href="{{ route('articles.index') }}">一覧へ戻る</a></p>
@endsection
```

#### コントローラ（抜粋）

```php
private function articles(): array
{
    return [
        ['id' => 1, 'title' => 'Bladeの基本', 'body' => 'レイアウト継承は <strong>@extends</strong> を使う'],
        ['id' => 2, 'title' => 'コンポーネント', 'body' => '<em>x-card</em> とスロットで部品化'],
        ['id' => 3, 'title' => 'ディレクティブ', 'body' => '@foreach と @if で繰り返しと分岐'],
    ];
}

public function index()
{
    return view('articles.index', ['articles' => $this->articles()]);
}

public function show(string $id)
{
    $article = collect($this->articles())->firstWhere('id', (int) $id);

    abort_if($article === null, 404);

    return view('articles.show', ['article' => $article]);
}
```

#### つまずいた点・ポイント

- Blade 構文のチェックは `php artisan view:cache`（成功したら `php artisan view:clear` で戻す）
- コンポーネントは `resources/views/components/` に置くと `<x-card>` で呼べる。スロットは `$slot`、名前付きスロットは `<x-slot:title>`
- 存在しない ID は `abort_if($article === null, 404)`

---

### Rails

#### ファイル構成

```
app/views/
├── layouts/articles.html.erb    共通レイアウト（ArticlesController 専用）
├── shared/_card.html.erb        パーシャル（部品）
└── articles/
    ├── index.html.erb           一覧
    └── show.html.erb            詳細
```

#### レイアウト（`layouts/articles.html.erb`）

```erb
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title><%= yield(:title) %> | Articles</title>
  <%= csrf_meta_tags %>
  <style>
    body { font-family: sans-serif; margin: 0; color: #222; }
    header { background: #cc0000; padding: 12px 24px; }
    header a { color: #fff; font-weight: bold; text-decoration: none; }
    main { max-width: 720px; margin: 24px auto; padding: 0 16px; }
    footer { text-align: center; color: #888; padding: 24px; }
    .card { border: 1px solid #ddd; border-radius: 8px; padding: 16px; }
  </style>
</head>
<body>
  <header><%= link_to "Articles", articles_path %></header>
  <main>
    <%= yield %>
  </main>
  <footer>rails-wsl</footer>
</body>
</html>
```

#### パーシャル（`shared/_card.html.erb`）

```erb
<div class="card">
  <h2><%= title %></h2>
  <div><%= yield %></div>
</div>
```

#### 一覧（`articles/index.html.erb`）

```erb
<% content_for :title, "記事一覧" %>

<h1>記事一覧</h1>

<% if @articles.empty? %>
  <p>記事なし</p>
<% else %>
  <ul>
    <% @articles.each do |article| %>
      <li>
        <%= link_to article[:title], article_path(article[:id]) %>
      </li>
    <% end %>
  </ul>
<% end %>
```

#### 詳細（`articles/show.html.erb`）

```erb
<% content_for :title, @article[:title] %>

<%= render layout: "shared/card", locals: { title: @article[:title] } do %>
  <p><%= raw @article[:body] %></p>
  <p>エスケープ表示: <%= @article[:body] %></p>
<% end %>

<p><%= link_to "一覧へ戻る", articles_path %></p>
```

#### コントローラ（抜粋）

```ruby
def index
  @articles = articles
end

def show
  @article = articles.find { |article| article[:id] == params[:id].to_i }

  head :not_found if @article.nil?
end

private

def articles
  [
    { id: 1, title: 'ERBの基本', body: 'レイアウトは <strong>yield</strong> を使う' },
    { id: 2, title: 'パーシャル', body: '<em>render layout</em> とブロックで部品化' },
    { id: 3, title: '制御構文', body: 'each と if で繰り返しと分岐' }
  ]
end
```

#### つまずいた点・ポイント

- `layouts/articles.html.erb` は `ArticlesController` と**名前が一致するので自動で適用**される（`@extends` のような宣言は不要）
- タイトルの差し替えは `content_for :title`（ページ側）と `yield(:title)`（レイアウト側）
- 部品にブロックを渡すには `render layout: "shared/card", locals: { ... } do ... end`。パーシャル側では `yield` で中身を出す
- 描画チェックは `bin/rails runner "puts ArticlesController.render(:index, assigns: { ... })"` が便利（サーバーを立てずに HTML を確認できる）

---

### Django

#### ファイル構成

```
articles/templates/
├── layouts/base.html           共通レイアウト
├── components/card.html        コンポーネント
└── articles/
    ├── index.html              一覧
    └── show.html               詳細
```

#### 共通レイアウト（`layouts/base.html`）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{% block title %}{% endblock %} | Articles</title>
  <style>
    body { font-family: sans-serif; margin: 0; color: #222; }
    header { background: #092e20; padding: 12px 24px; }
    header a { color: #fff; font-weight: bold; text-decoration: none; }
    main { max-width: 720px; margin: 24px auto; padding: 0 16px; }
    footer { text-align: center; color: #888; padding: 24px; }
    .card { border: 1px solid #ddd; border-radius: 8px; padding: 16px; }
  </style>
</head>
<body>
  <header><a href="{% url "articles:index" %}">Articles</a></header>
  <main>{% block content %}{% endblock %}</main>
  <footer>django-wsl</footer>
</body>
</html>
```

#### コンポーネント（`components/card.html`）

```html
<div class="card">
  <h2>{{ title }}</h2>
  <div>{{ content }}</div>
</div>
```

#### 一覧（`articles/index.html`）

```html
{% extends "layouts/base.html" %}

{% block title %}記事一覧{% endblock %}

{% block content %}
  <h1>記事一覧</h1>
  {% if articles %}
    <ul>
      {% for article in articles %}
        <li><a href="{% url "articles:show" article.id %}">{{ article.title }}</a></li>
      {% endfor %}
    </ul>
  {% else %}
    <p>記事なし</p>
  {% endif %}
{% endblock %}
```

#### 詳細（`articles/show.html`）

```html
{% extends "layouts/base.html" %}

{% block title %}{{ article.title }}{% endblock %}

{% block content %}
  {% include "components/card.html" with title=article.title content=article.body %}
  <p><a href="{% url "articles:index" %}">一覧へ戻る</a></p>
{% endblock %}
```

#### ビュー（抜粋）

```python
from django.shortcuts import render
from django.http import Http404

ARTICLES = [
    {"id": 1, "title": "Djangoテンプレートの基本", "body": "レイアウト継承は {% extends %} を使う"},
    {"id": 2, "title": "テンプレートタグ", "body": "{% for %} と {% if %} で繰り返しと分岐"},
    {"id": 3, "title": "フィルタ", "body": "{{ value|safe }} でエスケープ解除"},
]

def index(request):
    return render(request, "articles/index.html", {"articles": ARTICLES})

def show(request, pk):
    article = next((a for a in ARTICLES if a["id"] == pk), None)
    if article is None:
        raise Http404("記事が見つかりません")
    return render(request, "articles/show.html", {"article": article})
```

#### つまずいた点・ポイント

- `INSTALLED_APPS` に `articles` を追加しないとテンプレートが見つからない（`TemplateDoesNotExist`）
- `raise Http404(...)` で 404 を返す（Laravel の `abort(404)`、Rails の `head :not_found` に相当）
- `safe` フィルタは信頼できる HTML にだけ使う。ユーザー入力を出すと XSS の原因になる

---

### Spring Boot

#### ファイル構成

```
src/main/resources/templates/
├── layout.html               共通レイアウト
├── fragments/card.html       カードコンポーネント
└── articles/
    ├── index.html            一覧
    └── show.html             詳細
src/main/java/.../controller/ArticleController.java
```

#### 共通レイアウト（`layout.html`）

```html
<!DOCTYPE html>
<html lang="ja" xmlns:th="http://www.thymeleaf.org" th:fragment="layout(title, content)">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title th:text="${title} + ' | Articles'">記事一覧 | Articles</title>
  <style>
    body { font-family: sans-serif; margin: 0; color: #222; }
    header { background: #6db33f; padding: 12px 24px; }
    header a { color: #fff; font-weight: bold; text-decoration: none; }
    main { max-width: 720px; margin: 24px auto; padding: 0 16px; }
    footer { text-align: center; color: #888; padding: 24px; }
    .card { border: 1px solid #ddd; border-radius: 8px; padding: 16px; }
  </style>
</head>
<body>
  <header><a th:href="@{/articles}">Articles</a></header>
  <main>
    <div th:replace="${content}">コンテンツ</div>
  </main>
  <footer>springboot-wsl</footer>
</body>
</html>
```

#### カードコンポーネント（`fragments/card.html`）

```html
<!DOCTYPE html>
<html lang="ja" xmlns:th="http://www.thymeleaf.org">
<body>
  <div th:fragment="card(title, body)" class="card">
    <h2 th:text="${title}">タイトル</h2>
    <div th:utext="${body}">本文</div>
  </div>
</body>
</html>
```

#### 一覧（`articles/index.html`）

```html
<!DOCTYPE html>
<html lang="ja" xmlns:th="http://www.thymeleaf.org">
<head></head>
<body>
  <div th:replace="~{layout :: layout('記事一覧', ~{::content})}">
    <content th:fragment="content">
      <h1>記事一覧</h1>
      <ul th:if="${not #lists.isEmpty(articles)}">
        <li th:each="article : ${articles}">
          <a th:href="@{/articles/{id}(id=${article.id})}" th:text="${article.title}">記事タイトル</a>
        </li>
      </ul>
      <p th:if="${#lists.isEmpty(articles)}">記事なし</p>
    </content>
  </div>
</body>
</html>
```

#### 詳細（`articles/show.html`）

```html
<!DOCTYPE html>
<html lang="ja" xmlns:th="http://www.thymeleaf.org">
<head></head>
<body>
  <div th:replace="~{layout :: layout(${article.title}, ~{::content})}">
    <content th:fragment="content">
      <div th:replace="~{fragments/card :: card(${article.title}, ${article.body})}"></div>
      <p><a th:href="@{/articles}">一覧へ戻る</a></p>
    </content>
  </div>
</body>
</html>
```

#### コントローラ（抜粋）

```java
@GetMapping("/articles")
public String index(Model model) {
    model.addAttribute("articles", ARTICLES);
    return "articles/index";
}

@GetMapping("/articles/{id}")
public String show(@PathVariable Integer id, Model model) {
    Map<String, Object> article = ARTICLES.stream()
        .filter(a -> a.get("id").equals(id))
        .findFirst()
        .orElse(null);
    if (article == null) {
        throw new ResponseStatusException(HttpStatus.NOT_FOUND, "記事が見つかりません");
    }
    model.addAttribute("article", article);
    return "articles/show";
}
```

（`ARTICLES` は記事 3 件の `List<Map<String, Object>>`。全文は springboot-wsl の README を参照）

#### つまずいた点・ポイント

- レイアウトに `th:fragment="layout(title, content)"` を定義し、パラメータとして `title` と `content` を渡す必要がある
- `th:replace` の構文は `~{テンプレート名 :: フラグメント名(パラメータ)}`
- `th:utext` は信頼できる HTML にだけ使う。ユーザー入力を出すと XSS の原因になる
- 404 は `ResponseStatusException(HttpStatus.NOT_FOUND, "...")` を throw する
- 404 ページに `reason` のメッセージを出すには、`application.properties` に `server.error.include-message=always` が必要（既定では出ない）
- `@Controller` を使うと戻り値の文字列がテンプレート名として解釈される（`@ResponseBody` を付けない場合）

---

## モジュール4：バリデーションとフォーム

### このモジュールのゴール

1. 記事投稿フォーム（create / store）にバリデーションを入れる（title は必須・最大100文字、body は必須）
2. エラー時に入力値が残り、エラーメッセージが項目ごとと一覧で表示される
3. エラーメッセージを日本語にする
4. 4パターン（空送信・title 101文字・title 100文字ちょうど・正常値）で確認する

> **ノート：保存処理は未実装**
>
> 記事はまだ DB に保存していないので、検証OKのときは従来どおりのレスポンス（「記事を保存しました」など）を返すだけ。Rails だけは `validates` をモデルに書く都合で `Article` モデルとテーブルを作った。

### 4-1. 仕組みの比較

|項目|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|検証の記述場所|FormRequest の `rules()`|モデルの `validates`|フォームクラスのフィールド定義（`forms.Form`）|フォームクラスのフィールドにアノテーション|
|必須|`'required'`|`presence: true`|`CharField` の既定（`required=True`）|`@NotBlank`|
|最大100文字|`'max:100'`|`length: { maximum: 100 }`|`CharField(max_length=100)`|`@Size(max = 100)`|
|検証の呼び出し|アクション引数の型で自動（`StoreArticleRequest $request`）|`save` / `valid?`|`form.is_valid()`|引数の `@Valid` + `BindingResult`|
|許可する属性の制限|モデルの `$fillable`|Strong Parameters（`permit`）|フォームに定義したフィールドのみ|フォームクラスのフィールド|
|認可|`authorize()`（初期値 `false` → `true` に）|Pundit / CanCanCan（標準なし）|デコレータ（`@login_required` など）|Spring Security（`@PreAuthorize` など）|
|検証失敗時の応答|302 リダイレクト＋セッション|`render :new`（422）|`render(..., status=422)`|`hasErrors()` で同じビューを返す（200）|
|入力値の復元|`old('title')` を明示|`form_with` が自動|`{{ form.title }}` が自動|`th:field` が自動|
|項目ごとのエラー|`@error('title')`|`errors.full_messages_for(:title)`|`form.title.errors`|`th:errors="*{title}"`|
|エラー一覧|`$errors->all()`|`errors.full_messages`|`form.errors.items`|`#fields.allErrors()`|
|日本語化|`lang/ja/validation.php` + `APP_LOCALE=ja`|`config/locales/ja.yml` + `default_locale = :ja`|`LANGUAGE_CODE = 'ja'`（同梱の翻訳）|`messages_ja.properties` + `spring.web.locale=ja`|

### 4-2. 検証失敗時の流れ（2系統）

- **リダイレクト系（Laravel）**: 検証NGなら `store` の中身は走らず、302 でフォームへ戻る。エラーと入力値はセッション経由で渡るので、テンプレートで `old()` / `error()` を呼ぶ
- **再描画系（Rails / Django / Spring Boot）**: 同じテンプレートをその場で描き直す。エラーと入力値はフォームオブジェクト（モデル・`form`・`BindingResult`）が抱えているので、入力値は自動で残る。ステータスは Rails・Django が 422、Spring Boot が 200

### 4-3. 動作確認

|ケース|期待する結果|
|---|---|
|空送信|title・body のエラー2件|
|title 101文字|title のエラー1件。入力した title と body がフォームに残る|
|title 100文字ちょうど|保存成功（上限は含む）|
|正常値|保存成功|

- Spring Boot は、日本語100文字（通る）と101文字（弾かれる）も確認し、バイトではなく文字で数えられていた。
- Django のメッセージだけ文言が違う（同梱の翻訳で「このフィールドは必須です。」）。Laravel は末尾に「。」が付く（「タイトルは必須です。」）

---

### Laravel

#### ルール（`app/Http/Requests/StoreArticleRequest.php`）

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreArticleRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:100'],
            'body' => ['required', 'string'],
        ];
    }
}
```

#### コントローラ（抜粋）

```php
public function create()
{
    return view('articles.create');
}

public function store(StoreArticleRequest $request)
{
    return '記事を保存しました';
}
```

#### 日本語化

```bash
php artisan lang:publish   # lang/en が作られる。これを元に lang/ja を作る
```

`lang/ja/validation.php`（抜粋）

```php
return [
    'max' => [
        'array' => ':attributeは:max個以下でなくてはなりません。',
        'file' => ':attributeは:maxキロバイト以下でなくてはなりません。',
        'numeric' => ':attributeは:max以下でなくてはなりません。',
        'string' => ':attributeは:max文字以下でなくてはなりません。',
    ],
    'required' => ':attributeは必須です。',
    'string' => ':attributeは文字列でなくてはなりません。',
    'attributes' => [
        'title' => 'タイトル',
        'body' => '本文',
    ],
];
```

`.env` と `.env.example`

```dotenv
APP_LOCALE=ja
APP_FALLBACK_LOCALE=ja
```

#### フォーム（`resources/views/articles/create.blade.php`）

```html
@extends('layouts.app')

@section('title', '記事作成')

@section('content')
    <h1>記事作成</h1>

    @if ($errors->any())
        <div class="alert-error">
            <p>入力内容に {{ $errors->count() }} 件のエラーがあります。</p>
            <ul>
                @foreach ($errors->all() as $error)
                    <li>{{ $error }}</li>
                @endforeach
            </ul>
        </div>
    @endif

    <form method="POST" action="{{ route('articles.store') }}">
        @csrf

        <div class="field">
            <label for="title">タイトル</label>
            <input type="text" id="title" name="title" value="{{ old('title') }}" class="@error('title') is-invalid @enderror">
            @error('title')
                <p class="error-message">{{ $message }}</p>
            @enderror
        </div>

        <div class="field">
            <label for="body">本文</label>
            <textarea id="body" name="body" rows="6" class="@error('body') is-invalid @enderror">{{ old('body') }}</textarea>
            @error('body')
                <p class="error-message">{{ $message }}</p>
            @enderror
        </div>

        <button type="submit">保存する</button>
    </form>
@endsection
```

#### つまずいた点・ポイント

- `make:request` が生成する `authorize()` は `return false;`。`true` にしないと、ルール以前に 403 で弾かれる
- `APP_LOCALE=ja` にしても `lang/ja/validation.php` が無ければメッセージは英語のまま。言語ファイルとロケール設定はセットで行う
- `max` は値の型ごとに `max.array` / `max.file` / `max.numeric` / `max.string` から選ばれる。文字列には `max.string` が使われるので、4キーとも訳しておくと安全
- `textarea` の `old()` は属性ではなく、タグの中に書く（`<textarea>{{ old('body') }}</textarea>`）
- 検証失敗時は 302 で戻るだけなので、curl で確認するときは `-L` を付けない（付けると同じ POST を再送して 405）
- `.env` は Git 管理外。`APP_LOCALE` を変えたら `.env.example` も合わせて更新する
- `php artisan view:cache` で Blade の構文エラーを事前に確認できる（確認後は `php artisan view:clear`）

### Rails

#### モデル（`app/models/article.rb`）

```ruby
class Article < ApplicationRecord
  validates :title, presence: true, length: { maximum: 100 }
  validates :body, presence: true
end
```

```bash
bin/rails generate model Article title:string body:string
# マイグレーションの title に limit: 100、body は t.text に書き換えてから
bin/rails db:migrate
```

#### コントローラ（抜粋）

```ruby
def new
  @article = Article.new
end

def create
  @article = Article.new(article_params)

  if @article.save
    render plain: "記事を保存しました"
  else
    render :new, status: :unprocessable_content
  end
end

private

# Strong Parameters。許可する属性だけを通す（検証ではない）
def article_params
  params.require(:article).permit(:title, :body)
end
```

#### 日本語化

`config/application.rb`

```ruby
config.i18n.default_locale = :ja
config.i18n.available_locales = [ :ja, :en ]
```

`config/locales/ja.yml`（抜粋）

```yaml
ja:
  activerecord:
    models:
      article: 記事
    attributes:
      article:
        title: タイトル
        body: 本文
  errors:
    format: "%{attribute}%{message}"
    messages:
      blank: を入力してください
      too_long: は%{count}文字以内で入力してください
```

#### フォーム（`app/views/articles/new.html.erb`）

```erb
<h1>記事作成</h1>

<% if @article.errors.any? %>
  <div class="alert-error">
    <p>入力内容に <%= @article.errors.count %> 件のエラーがあります。</p>
    <ul>
      <% @article.errors.full_messages.each do |message| %>
        <li><%= message %></li>
      <% end %>
    </ul>
  </div>
<% end %>

<%= form_with(model: @article, url: articles_path) do |form| %>
  <div class="field">
    <%= form.label :title %>
    <%= form.text_field :title, class: @article.errors[:title].any? ? "is-invalid" : "" %>
    <% if @article.errors[:title].any? %>
      <p class="error-message"><%= @article.errors.full_messages_for(:title).first %></p>
    <% end %>
  </div>

  <div class="field">
    <%= form.label :body %>
    <%= form.text_area :body, rows: 6, class: @article.errors[:body].any? ? "is-invalid" : "" %>
    <% if @article.errors[:body].any? %>
      <p class="error-message"><%= @article.errors.full_messages_for(:body).first %></p>
    <% end %>
  </div>

  <%= form.submit "保存する" %>
<% end %>
```

#### つまずいた点・ポイント

- Rack 3.2 では `:unprocessable_entity` が非推奨（警告が出る）。現行名の `:unprocessable_content` を使う（422 であることは同じ）
- `new` で `@article = Article.new` を用意し忘れると、ビューで `nil` を触って落ちる
- `params.require(:article)` は、フォームの `name` が `article[title]` の形になっていることが前提。`form_with(model: ...)` なら自動でそうなる
- `ja.yml` の `errors.format` を `"%{attribute}%{message}"` にして日本語の語順にし、`blank` は「を入力してください」と助詞から始める。`full_messages` はこの `format` を通した文字列を返す
- 項目ごとに出すなら `full_messages_for(:title)`（`errors[:title]` は翻訳前のメッセージ）
- `rails-i18n` gem は入れず、必要なメッセージだけ `ja.yml` に直接書いた。日付・時刻・通貨まで日本語にしたくなったら gem を追加する
- `bin/rails db:migrate` を忘れると `no such table: articles` になる
- 検証失敗は 422 でビューをそのまま返すので、curl 確認に `-L` は不要

### Django

#### フォームクラス（`articles/forms.py`）

```python
from django import forms


class ArticleForm(forms.Form):
    # 記事はまだ DB に保存しないので ModelForm ではなく forms.Form
    title = forms.CharField(label="タイトル", max_length=100)
    body = forms.CharField(label="本文", widget=forms.Textarea(attrs={"rows": 6}))
```

#### ビュー（抜粋）

```python
from django.views.decorators.http import require_POST

from .forms import ArticleForm


def create(request):
    form = ArticleForm()
    return render(request, "articles/create.html", {"form": form})


@require_POST
def store(request):
    form = ArticleForm(request.POST)
    if not form.is_valid():
        # 入力値とエラーを抱えた form をそのまま再描画する
        return render(request, "articles/create.html", {"form": form}, status=422)

    return HttpResponse("記事を保存しました")
```

#### 日本語化（`config/settings.py`）

```python
LANGUAGE_CODE = 'ja'
TIME_ZONE = 'Asia/Tokyo'
USE_I18N = True
```

Django 同梱の翻訳（`django/conf/locale/ja/`）が効くので、メッセージを自分で書く必要はない。

#### フォーム（`articles/templates/articles/create.html`）

```html
{% extends "layouts/base.html" %}

{% block title %}記事作成{% endblock %}

{% block content %}
  <h1>記事作成</h1>

  {% if form.errors %}
    <div class="alert-error">
      <p>{{ form.errors|length }} 件の項目にエラーがあります。</p>
      <ul>
        {% for field, errors in form.errors.items %}
          {% for error in errors %}
            <li>{{ error }}</li>
          {% endfor %}
        {% endfor %}
      </ul>
    </div>
  {% endif %}

  <form method="post" action="{% url "articles:store" %}">
    {% csrf_token %}

    <div class="field">
      <label for="{{ form.title.id_for_label }}">{{ form.title.label }}</label>
      {{ form.title }}
      {% for error in form.title.errors %}
        <p class="error-message">{{ error }}</p>
      {% endfor %}
    </div>

    <div class="field">
      <label for="{{ form.body.id_for_label }}">{{ form.body.label }}</label>
      {{ form.body }}
      {% for error in form.body.errors %}
        <p class="error-message">{{ error }}</p>
      {% endfor %}
    </div>

    <button type="submit">保存する</button>
  </form>
{% endblock %}
```

#### つまずいた点・ポイント

- `USE_I18N = False` にすると日本語訳が効かず英語のままになる
- `form.errors` のキーはフィールド名、値はエラーのリスト。`form.errors|length` は「エラーのある項目数」
- `form.is_valid()` を呼ばないと `form.errors` は空のまま。`request.POST` を渡しただけでは検証されない
- `store` に `@require_POST` を付けないと、GET でも「記事を保存しました」が返っていた
- `{% csrf_token %}` を忘れると POST が 403。curl で試すときは、先に `create/` を GET して `csrfmiddlewaretoken` と Cookie を取得して送る
- `CharField` の既定は `required=True`。`body` は長さ制限が無い（上限が要るなら `max_length`）
- フォームに定義したフィールド以外の入力は `form.cleaned_data` に載らない。Strong Parameters / `$fillable` に当たる仕組みは不要

### Spring Boot

#### 依存（`pom.xml`）

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

#### フォームクラス（`form/ArticleForm.java`）

```java
package com.example.springbootwsl.form;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class ArticleForm {

    @NotBlank(message = "{article.title.required}")
    @Size(max = 100, message = "{article.title.max}")
    private String title;

    @NotBlank(message = "{article.body.required}")
    private String body;

    // getter / setter（title・body）は省略
}
```

#### メッセージとロケール

`src/main/resources/messages_ja.properties`（`messages.properties` にも同じ内容を置く）

```properties
article.title.required=タイトルは必須です
article.title.max=タイトルは100文字以内で入力してください
article.body.required=本文は必須です
```

`application.properties`

```properties
spring.messages.basename=messages
spring.messages.encoding=UTF-8
spring.web.locale=ja
spring.web.locale-resolver=fixed
```

#### コントローラ（抜粋）

```java
@GetMapping("/articles/create")
public String create(Model model) {
    model.addAttribute("articleForm", new ArticleForm());
    return "articles/create";
}

@PostMapping("/articles")
public Object store(
        @Valid @ModelAttribute("articleForm") ArticleForm form,
        BindingResult bindingResult) {
    if (bindingResult.hasErrors()) {
        return "articles/create";
    }
    return ResponseEntity.ok()
        .contentType(new MediaType("text", "plain", StandardCharsets.UTF_8))
        .body("記事を保存しました");
}
```

#### フォーム（`templates/articles/create.html`）

```html
<!DOCTYPE html>
<html lang="ja" xmlns:th="http://www.thymeleaf.org">
<head></head>
<body>
  <div th:replace="~{layout :: layout('記事作成', ~{::content})}">
    <content th:fragment="content">
      <h1>記事作成</h1>

      <div th:object="${articleForm}">
        <div th:if="${#fields.hasAnyErrors()}" class="alert-error">
          <p th:text="|入力内容に ${#fields.allErrors().size()} 件のエラーがあります。|">入力内容に 2 件のエラーがあります。</p>
          <ul>
            <li th:each="err : ${#fields.allErrors()}" th:text="${err}">エラーメッセージ</li>
          </ul>
        </div>
      </div>

      <form method="post" th:action="@{/articles}" th:object="${articleForm}">
        <div class="field">
          <label for="title">タイトル</label>
          <input type="text" id="title" th:field="*{title}" th:classappend="${#fields.hasErrors('title')} ? 'is-invalid'">
          <p class="error-message" th:errors="*{title}">タイトルは必須です</p>
        </div>

        <div class="field">
          <label for="body">本文</label>
          <textarea id="body" rows="6" th:field="*{body}" th:classappend="${#fields.hasErrors('body')} ? 'is-invalid'"></textarea>
          <p class="error-message" th:errors="*{body}">本文は必須です</p>
        </div>

        <button type="submit">保存する</button>
      </form>

      <p><a th:href="@{/articles}">一覧へ戻る</a></p>
    </content>
  </div>
</body>
</html>
```

#### つまずいた点・ポイント

- `#fields` は `th:object` の付いた要素の内側でしか使えない。エラー一覧をフォームの外に置くと `Could not bind form errors using expression "all"` で 500 になるので、`th:object` 付きのラッパーで囲む
- `th:if` と `th:object` を同じ要素に書いても効かない。`th:object` は常に評価される外側の要素に置き、`th:if` は内側に置く
- `#fields.errorCount()` は無い。件数は `${#fields.allErrors().size()}`
- `BindingResult` は `@Valid` を付けた引数の直後に置く。順番が違うと 500。省略すると `MethodArgumentNotValidException` で 400 になり、テンプレートを返せない
- 成功時に文字列を返すと `@Controller` はビュー名として解釈する。`ResponseEntity` で `text/plain;charset=UTF-8` を指定して返した
- `spring.web.locale` は Spring Boot 4 系のプロパティ。古い記事の `spring.mvc.locale` は効かない
- テンプレートはビルド時に `target/classes` へコピーされる。`spring-boot:run` 中に HTML を直しても反映されないので、`./mvnw compile` か再起動が必要
- `@Size(max = 100)` だけでは空文字を通す。必須と最大長の両方には `@NotBlank` と併用する
- `@Size` は Java の `String.length()`（UTF-16 のコード単位）で数える。全角日本語は1文字1単位なので日本語100文字はOK・101文字はNG。絵文字などサロゲートペアは2と数える

---

## モジュール5：Eloquent基礎（モデルと公開スコープ）

### このモジュールのゴール

1. Article モデルを作り、CRUD（作成・一覧・詳細・更新・削除）を DB に保存して動かす
2. 「公開済みだけ」を取り出すスコープを書く（`published_at` が null でなく、現在時刻以前。現在時刻ちょうどは含み、1秒後は含まない）
3. マスアサインメント対策（`title` / `body` / `published_at` だけを受け取り、`id` などが混ざっても保存しない）
4. 管理用の全件一覧（公開状態のバッジ付き）、編集画面、一覧画面での `map` / `filter` の例
5. 3グループのテスト（作成・更新・削除 / 公開スコープ / マスアサインメント）と、ブラウザでの確認

> **ノート：前提の違い**
>
> モジュール4までは、記事は配列のハードコードだった（Rails だけ `articles` テーブルがあった）。このモジュールで、Rails 以外は `articles` テーブルを新しく作った。Rails は `published_at` 列を足しただけ。

### 5-1. 仕組みの比較

|項目|Laravel|Rails|Django|Spring Boot|
|---|---|---|---|---|
|モデルとテーブル|`make:model` + マイグレーション|列追加のマイグレーション（テーブルは既存）|`models.Model` + `makemigrations`|`@Entity` + `ddl-auto`（JPA が作る）|
|クエリの書き方|`Article::where(...)`|`Article.where(...)`|`Article.objects.filter(...)`|リポジトリのメソッド（`findBy...`）|
|公開済みスコープ|`scopePublished()`|`scope :published`|`QuerySet.published()` + `as_manager()`|リポジトリの派生クエリ|
|現在時刻の渡し方|スコープ内で `now()`|`Time.current`（テストは `travel_to`）|`timezone.now()`（テストで固定）|引数 `now`（コントローラは `Clock`）|
|許可する属性（マスアサインメント）|モデルの `$fillable`|コントローラの `permit`|フォームの `Meta.fields`|フォームクラス（DTO）のフィールド|
|保護が無い書き方|`Article::create($request->all())`|`Article.new(params)`（例外になる）|`Article.objects.create(**kwargs)`|`@ModelAttribute Article article`（エンティティを直接受ける）|
|更新で `published_at` が送られないとき|`validated()` にキーが無ければ保持|`permit` にキーが無ければ保持|`ModelForm` が `None` で上書きするので、ビューで元の値を戻す|空・未送信は元の値を保持（画面から未公開に戻せない）|
|`created_at` / `updated_at`|自動|自動|この課題のモデルには無い（`auto_now_add` で自動にできる）|**自動ではない**（コントローラで設定）|
|`map` / `filter`|コレクションの `map` / `filter`|`map` / `select`|ビューで内包表記|ビュー側ではなくコントローラで Stream の `map` / `filter`|

### 5-2. 画面から作って初めて分かる不具合（日時まわり）

テストはすべて通っていたのに、ブラウザで試して初めて分かった不具合が、Spring Boot の作業で見つかった。ORM が自動で入れてくれるものは、自分で書く系統（Spring Boot）では抜けやすい。

- **`created_at` / `updated_at` が `NULL` のまま**（Go で見つかった。詳細は [学習メモ（2/2）](part2.html)）：Spring Boot は最初からコントローラで `Clock` から設定し、`nullable = false` にした。
- **`datetime-local` の値にタイムゾーンが無い**：ブラウザは `2026-12-06T09:22` のように、タイムゾーンも秒も無い値を送る。Laravel・Rails は日時の型が自動で解釈する。Django は `DateTimeInput(format="%Y-%m-%dT%H:%M")`、Spring Boot は `@DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm")` を指定する。
- **編集画面の初期値**：サーバーの日時（`...Z` 付き）は、そのままでは `datetime-local` の欄に入らない。Spring Boot は `th:field` が `@DateTimeFormat` と同じ形式で自動で出す。
- **更新で公開日時が消えないか**：編集フォームで公開日時の欄が空のまま送られると、`NULL` に戻る恐れがある。Django は `ModelForm` が上書きするためビューで戻した。Spring Boot は空でも元の値を保持するので、画面から未公開に戻せない。

### 5-3. 動作確認

|ケース|期待する結果|
|---|---|
|作成 → 一覧|公開日時が過去なら `/articles` に出る|
|更新|タイトルなどが反映され、公開日時は消えない|
|削除|一覧から消え、詳細は 404|
|公開スコープ：過去 / 未来 / null|過去だけが `/articles` に出る（未来・null は出ない）|
|境界値：現在時刻ちょうど / 1秒後|ちょうどは含まれ、1秒後は含まれない（`<=` で比較）|
|異常系：`id` や任意の列を混ぜる|例外にならず、無視される（自動採番の `id` のまま）|
|既存のバリデーション（モジュール4）|空送信・101文字のエラーがそのまま出る|

- テスト件数：Laravel 16、Rails 24（既存分7を含む）、Django 23、Spring Boot 20
- Laravel・Rails・Django は、curl とテストで確認した。Spring Boot は、ブラウザで「作成 → 表示 → 編集 → 更新 → 全件一覧のバッジ」まで確認した。
- 現在時刻の固定は、Rails が `travel_to`、Django が `timezone.now()` の固定、Spring Boot が引数 `now`（加えて `Clock` の Bean を差し替え）。
- 確認後は、開発サーバーを止め、確認で作った記事が入った DB を元に戻す。

> **ノート：この章のコードは抜粋**
>
> モデル・スコープ・マスアサインメントの部分だけを載せている。CSS、テンプレート、テストコード、一覧画面の全文は、各リポジトリの README の「5. …」を参照。

---

### Laravel

#### モデルとスコープ（`app/Models/Article.php`）

```php
class Article extends Model
{
    use HasFactory;

    // 一括代入を許可する属性。ここに無い属性は create() / update() に渡しても保存されない
    protected $fillable = ['title', 'body', 'published_at'];

    protected function casts(): array
    {
        return ['published_at' => 'datetime'];
    }

    // 公開済みだけを取り出すスコープ（呼び出したクエリにだけ効く）
    public function scopePublished(Builder $query): Builder
    {
        return $query
            ->whereNotNull('published_at')
            ->where('published_at', '<=', now());
    }
}
```

#### 使い方

```php
// 一覧（公開済みだけ、新しい順）
Article::published()->orderBy('published_at', 'desc')->get();

// 保存（FormRequest の validated() はルールに書いたキーだけを返す）
Article::create($request->validated());
$article->update($request->validated());
```

#### つまずいた点・ポイント

- `articles` テーブルがまだ無かった。モジュール4までは配列のハードコードだったので、`create_articles_table` のマイグレーションから作った
- `$fillable` に無い項目（`id` など）は、例外にならず黙って捨てられる。`$request->all()` ではなく `validated()` を使うと、FormRequest 側でも二重に絞れる
- 時刻の比較は `<=`。ちょうど現在時刻の記事は含み、1秒後は含まない
- `datetime-local` の値（`2026-12-06T13:30`）は、`datetime` の cast が自動で解釈する
- スコープは呼び出し側にしか効かない。`Article::all()` は全件のまま。グローバルスコープにすると、管理画面でも公開済みしか取れなくなる
- `ExampleTest` は、モジュール4の時点から失敗していた（`/` ルートをコメントアウトしたまま）。今回の変更とは無関係
- 検証用の curl は、同じ cookie を使わないと CSRF で 419 になる
- `boost:install` で `CLAUDE.md`、`.claude/`、`boost.json` が生成される。モジュール5の変更ではないので、コミットしない

### Rails

#### モデルとコントローラ（抜粋）

```ruby
# app/models/article.rb
class Article < ApplicationRecord
  validates :title, presence: true, length: { maximum: 100 }
  validates :body, presence: true

  # 公開済みだけを取り出すスコープ
  scope :published, -> { where.not(published_at: nil).where(published_at: ..Time.current) }
end
```

```ruby
# app/controllers/articles_controller.rb（抜粋）
def index
  @articles = Article.published.order(published_at: :desc)
  @titles = @articles.map { |article| article[:title] }
  @long_bodies = @articles.select { |article| article[:body].length >= 30 }
end

def create
  @article = Article.new(article_params)
  if @article.save
    redirect_to article_path(@article), notice: "記事を保存しました"
  else
    render :new, status: :unprocessable_content
  end
end

private

# Strong Parameters。許可する属性だけを通す
def article_params
  params.require(:article).permit(:title, :body, :published_at)
end
```

#### つまずいた点・ポイント

- `articles` テーブルはモジュール4で作ってあるので、`add_published_at_to_articles` で列を足すだけにした（`create_articles_table` ではない）
- `permit` に無い属性（`id`、`created_at` など）は、例外にならず黙って捨てられる。保存後の DB の値で確認する
- `bin/rails db:migrate` を忘れると、`published_at` 列が無く `ActiveRecord::StatementInvalid` になる
- モジュール4から引き継いだ `raw @article[:body]` は、ユーザー入力をそのまま出力するので、Brakeman が XSS を警告した。`sanitize` に変えた
- fixtures で既存の記事が入っているので、`Article.count` は絶対値ではなく、前後の差で確認する
- 動作確認で作った記事は `bin/rails runner "Article.delete_all"` で消す

### Django

#### モデル・スコープ・フォーム

```python
# articles/models.py
class ArticleQuerySet(models.QuerySet):
    def published(self):
        return self.filter(
            published_at__isnull=False,
            published_at__lte=timezone.now(),
        )


class Article(models.Model):
    title = models.CharField("タイトル", max_length=100)
    body = models.TextField("本文")
    published_at = models.DateTimeField("公開日時", null=True, blank=True, db_index=True)

    objects = ArticleQuerySet.as_manager()
```

```python
# articles/forms.py
class ArticleForm(forms.ModelForm):
    class Meta:
        model = Article
        # 許可する属性。$fillable や Strong Parameters に当たるが、フォーム側で宣言する
        fields = ["title", "body", "published_at"]
        widgets = {
            "published_at": forms.DateTimeInput(
                attrs={"type": "datetime-local"},
                format="%Y-%m-%dT%H:%M",
            ),
        }
```

#### つまずいた点・ポイント

- `ModelForm` は「空」と「キーが無い」を区別しない。編集で `published_at` を送らないと `None` で上書きされるので、ビューで元の値を戻してから保存する
- マスアサインメントの保護は `ModelForm` に閉じている。`Article.objects.create(id=9999, ...)` には保護が無く、`id` がそのまま入る
- テンプレートには `map` / `filter` が無い。ビューで内包表記を使って配列にしてから渡す
- `/articles/all/` は `<int:pk>` のパターンより先に書く。逆だと `all` が `pk` として扱われ、404 になる
- 境界値は `<=`。テストでは `timezone.now()` を固定する
- `__pycache__` と `db.sqlite3` は `.gitignore` で追跡対象外にしてある

### Spring Boot

#### リポジトリ・フォーム・`Clock`

```java
// repository/ArticleRepository.java
@Repository
public interface ArticleRepository extends JpaRepository<Article, Long> {

    // 公開済みを新しい順に。現在時刻は引数で渡す
    List<Article> findByPublishedAtIsNotNullAndPublishedAtLessThanEqualOrderByPublishedAtDesc(LocalDateTime now);
}
```

```java
// form/ArticleForm.java（抜粋）。title / body / publishedAt だけを受け取る
public class ArticleForm {

    @NotBlank(message = "{article.title.required}")
    @Size(max = 100, message = "{article.title.max}")
    private String title;

    @NotBlank(message = "{article.body.required}")
    private String body;

    // datetime-local は 2026-12-06T09:22 の形式（タイムゾーン・秒なし）
    @DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm")
    private LocalDateTime publishedAt;

    // getter / setter は省略
}
```

```java
// SpringbootWslApplication.java（抜粋）。テストで差し替えられるように、時計を Bean にする
@Bean
public Clock clock() {
    return Clock.systemDefaultZone();
}
```

エンティティへは、コントローラで必要な項目だけをコピーする。`@ModelAttribute Article article` のようにエンティティを直接受ける書き方は、保護が無い。

#### つまずいた点・ポイント

- `src/test/resources/application.properties` を作ると、`src/main/resources/application.properties` がテストで読まれなくなる。`spring.datasource.url` や `spring.web.locale` が `null` になった。テストは通っても、本番と違う設定で確認していることになる。テスト用の設定は、別名のファイルか `@SpringBootTest(properties = ...)` で足す
- テスト用の `Clock` の Bean 名が、本番の `clock` と同じだと、登録できずに全テストが失敗する。Bean 名を `fixedClock` に変えて `@Primary` を付ける。`spring.main.allow-bean-definition-overriding=true` は使わない
- `@Primary` が無いと、コントローラは本番の `clock` を使う。時刻が固定されず、通っても意味の薄いテストになる
- `datetime-local` は、`@DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm")` が必要（秒付きは受け付けない）。`LocalDateTime` はタイムゾーンを持たず、サーバーのローカル時刻になる
- `created_at` / `updated_at` は、`nullable = false` にして、コントローラで必ず設定する
- 更新で `publishedAt` が空・未送信のときは、元の値を保持する。画面から未公開に戻すことはできない
- `body` の列は `length = 2000` だが、フォームに最大長の検証が無い。超えると保存でエラーになる可能性がある（未検証）
- `all.html` のバッジは、`LocalDateTime.now()`（システム時刻）で比べている。注入した `Clock` ではない
- フォームから PUT / DELETE を送るには、`<input type="hidden" name="_method">` と `spring.mvc.hiddenmethod.filter.enabled=true` が要る
- H2 のインメモリ DB と `ddl-auto=create-drop` なので、起動のたびにテーブルが作り直される。実運用では Flyway などでマイグレーションを管理する

---

## つまずき早見表（症状 → 対処）

|症状|原因|対処|対象|
|---|---|---|---|
|パッケージが 404 Not Found で取得できない|`apt update` を忘れた|`sudo apt update` を先に実行|全部|
|`php -m` に拡張が出ない|ビルド前に依存ライブラリが無かった|依存ライブラリを入れて再ビルド|Laravel|
|`Call to a member function toArray() on null`|削除後に `first()` が `null`|削除成功の証拠なので問題なし|Laravel|
|`ReflectionException`（`route:list`）|コントローラが未作成|先に `make:controller`|Laravel|
|`NameError: uninitialized constant User`|User モデルが無い|`rails generate scaffold User ...` と `rails db:migrate`|Rails|
|`NoMethodError`（削除後）|`User.first` が `nil`|`User.count` で確認する|Rails|
|`TemplateDoesNotExist at /articles/`|Django の `INSTALLED_APPS` に `articles` が入っていない|`settings.py` の `INSTALLED_APPS` に追加|Django|
|パスワードが平文で保存された|Go・Spring Boot・Rails（`password:string` 列）はハッシュ化しない|保存前に自分でハッシュ化する|Go / Spring Boot / Rails|
|Blade の構文エラーを事前に調べたい|—|`php artisan view:cache`（確認後 `php artisan view:clear`）|Laravel|
|サーバーを立てずに ERB の出力を確認したい|—|`bin/rails runner "puts ArticlesController.render(:index, assigns: {...})"`|Rails|
|エスケープなしで出したい|通常出力は自動エスケープ|Blade `{!! !!}` / Rails `raw` / Django `\|safe` / Spring Boot `th:utext`（信頼できる HTML のみ）|Laravel / Rails / Django / Spring Boot|
|H2 で `user` テーブルが作れない / SQL エラー|`user` は H2 の予約語|`@Table(name = "users")` でテーブル名を変更|Spring Boot|
|Spring Boot の import エラー|アノテーションの import 文が不足|`@ResponseBody`、`@PostMapping` 等の import を追加|Spring Boot|
|404 ページに `reason` のメッセージが出ない|Spring Boot は既定でエラーメッセージを出さない|`application.properties` に `server.error.include-message=always`|Spring Boot|
|FormRequest で 403 になる|`make:request` が生成する `authorize()` が `false`|`true` に変更|Laravel|
|検証メッセージが英語のまま|`lang/ja/validation.php` が無い（ロケールだけ ja）|言語ファイルとロケール設定をセットで作る|Laravel|
|`:unprocessable_entity` で警告が出る|Rack 3.2 で非推奨|`:unprocessable_content` を使う|Rails|
|`no such table: articles`|`db:migrate` を忘れた|`bin/rails db:migrate`|Rails|
|フォームの POST が 403|`{% csrf_token %}` が無い|フォームに `{% csrf_token %}` を入れる|Django|
|`form.errors` が空のまま|`is_valid()` を呼んでいない|`form.is_valid()` を呼ぶ|Django|
|`Could not bind form errors using expression "all"`（500）|`#fields` が `th:object` の外にある|`th:object` 付きのラッパーで囲む|Spring Boot|
|`@Valid` を付けたら 400 になる|`BindingResult` が無い|`@Valid` 引数の直後に `BindingResult` を置く|Spring Boot|
|テスト用の設定を足したら、本番の設定がテストで効かない（`spring.datasource.url` が `null`）|`src/test/resources/application.properties` が、`src/main` の同名ファイルを隠す|別名のファイルか `@SpringBootTest(properties = ...)` を使う|Spring Boot|
|`A bean with that name has already been defined`（`clock`）|テストの `Clock` の Bean 名が本番と同じ|Bean 名を `fixedClock` に変え、`@Primary` を付ける|Spring Boot|
|テストで時刻が固定されない|テストの `Clock` に `@Primary` が無く、本番の `clock` が使われる|`@Primary` を付ける|Spring Boot|
|更新すると `published_at` が空になる|`ModelForm` は「空」と「キーが無い」を区別しない|ビューで元の値を戻してから保存する|Django|
|`Article.objects.create(id=9999, ...)` で `id` が入る|マスアサインメントの保護は `ModelForm` に閉じている|画面経由は `ModelForm` を使い、直接保存では引数を自分で絞る|Django|
|`raw @article[:body]` で Brakeman が XSS を警告する|ユーザー入力をそのまま出力している|`sanitize @article[:body]` にする|Rails|
|`$fillable` / `permit` に無い項目を渡しても例外が出ない|黙って捨てられる|保存後の DB の値で確認する|Laravel / Rails / Next.js + Go（`Input` に無いキーは `Decode` で捨てられる）|
