---
title: 学習メモ
---

<style>
table { border-collapse: collapse !important; width: 100% !important; margin: 1.2em 0 !important; }
th, td { border: 1px solid #888 !important; padding: 8px 12px !important; text-align: left !important; }
th { background: #f0f0f0 !important; font-weight: 600 !important; }
pre { background: #f6f8fa !important; border: 1px solid #ccc !important; border-radius: 6px !important; padding: 12px 14px !important; overflow-x: auto !important; }
code { background: #f0f3f6 !important; padding: 0.15em 0.35em !important; border-radius: 4px !important; }
pre code { background: transparent !important; border: none !important; padding: 0 !important; }
</style>
# Laravel・Rails・Django・Next.js・Laravel Rust・Laravel Go・Spring Boot・Next.js + Go 学習メモ（並行学習）

WSL2（Ubuntu）上で、8つのフレームワークを同じ課題で学んだ記録です。**まず「早見表」を見て、細かい点は各モジュールで確認する**使い方を想定しています。

|略称|正式な呼び方|言語|
|---|---|---|
|Laravel|Laravel（PHP 版）|PHP|
|Rails|Ruby on Rails|Ruby|
|Django|Django|Python|
|Next.js|Next.js（App Router）|TypeScript|
|Rust|Laravel for Rust（ベータ）|Rust|
|Go|Laravel for Go（ベータ）|Go|
|Spring Boot|Spring Boot|Java|
|Next.js+Go|Next.js + Go Route Handlers（実験的機能）|TypeScript（画面）+ Go（API）|

> **ノート：表記について**
>
> 「Go」は Laravel for Go（ベータ）を指す。Next.js の API を Go（`route.go`）で書く実験的機能は「Next.js+Go」（リポジトリは `nextjs-go-wsl`）と書く。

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

|モジュール|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|1 環境構築と全体像|✅|✅|✅|✅|✅|✅|✅|✅|
|2 ルーティングとコントローラ|✅|✅|✅|✅|✅|✅|✅|✅|
|3 ビュー・テンプレート|✅|✅|✅|✅|✅|✅|✅|✅|
|4 バリデーションとフォーム|✅|✅|✅|✅|✅|✅|✅|✅|
|5 Eloquent基礎（モデルと公開スコープ）|✅|✅|✅|✅|✅|✅|✅|✅|
|6 （次の課題）|⬜|⬜|⬜|⬜|⬜|⬜|⬜|⬜|

> **ノート：追記のしかた**
>
> 新しいモジュールは、「つまずき早見表」の**手前**に `## モジュールN：…` として追加する。あわせて、この「進捗」の表、目次、早見表（コマンド・テンプレートなど）も更新する。

---

## 0. 早見表（まずここだけ）

### 一言でいうと

|フレームワーク|特徴|
|---|---|
|Laravel|部品が揃った PHP のフルスタック。`artisan` コマンドで何でも生成|
|Rails|「設定より規約」の Ruby フレームワーク。`rails` コマンドで生成|
|Django|「プロジェクト」と「アプリ」の2層構造。Python のフルスタック。`manage.py` が中心|
|Next.js|ファイルの置き場所がそのままURLになる。画面と API を同じプロジェクトで書く|
|Rust|Laravel の使い心地のまま Rust で書く。型が厳しく、コンパイルが必要|
|Go|Laravel の使い心地のまま Go で書く。コンパイルが速く、構文が素直|
|Spring Boot|アノテーションで設定する Java のフルスタック。JPA で ORM、Thymeleaf でテンプレート|
|Next.js+Go|Next.js の API だけを Go（`route.go`）で書く実験的機能。画面は TypeScript のまま|

### コマンド早見表

|やること|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|新規作成|`composer create-project laravel/laravel <名前>`|`rails new <名前>`|`django-admin startproject config .`（事前に `mkdir` / `cd`）|`npx create-next-app@latest <名前>`|`laravel new <名前> --rust`|`laravel new <名前> --go`|`curl https://start.spring.io/starter.tgz -d ... \| tar -xzvf -`（Spring Initializr）|`pnpm dlx create-next-app@16.5.0 <名前> --yes --use-pnpm`|
|アプリ作成|組み込み|組み込み|`python manage.py startapp articles`|なし|組み込み|組み込み|組み込み|なし|
|開発サーバー|`php artisan serve`|`rails server`|`python manage.py runserver`|`npm run dev`|`laravel dev`|`laravel dev`|`./mvnw spring-boot:run`|`pnpm run dev`|
|対話コンソール|`php artisan tinker`|`rails console`|`python manage.py shell`|`node`（REPL）|**なし**（コマンドを自作）|**なし**（コマンドを自作）|`CommandLineRunner`|**なし**（`curl` で API を叩く）|
|マイグレーション|`php artisan migrate`|`rails db:migrate`|`python manage.py migrate`|なし|`laravel migrate`|`laravel migrate`|`ddl-auto=create-drop`|なし（起動時に `CREATE TABLE IF NOT EXISTS`）|
|ルート確認|`php artisan route:list`|`rails routes`|`show_urls`（拡張）|ファイルツリー|`laravel route:list`|`laravel route:list`|Actuator 等が必要|ファイルツリー（`route.go` の置き場所）と `curl`|
|型・コンパイル|なし|なし|なし|ビルドあり（`npm run build`）|**あり**（初回約71秒）|**あり**（初回約24秒）|コンパイルあり（Maven）|ビルドあり（`pnpm run build`）。`route.go` は1つの実行ファイルにまとまる|

### テンプレート早見表（モジュール3）

|やること|Laravel（Blade）|Rails（ERB）|Django（Template）|Next.js（JSX）|Rust（Jinja）|Go（html/template）|Spring Boot（Thymeleaf）|Next.js+Go（JSX）|
|---|---|---|---|---|---|---|---|---|
|出力（自動エスケープ）|`{{ $x }}`|`<%= x %>`|`{{ x }}`|`{x}`|`{{ x }}`|`{{.X}}`|`th:text="${x}"`|`{x}`|
|エスケープ解除|`{!! $x !!}`|`raw x`|`{{ x\|safe }}`|`dangerouslySetInnerHTML`|`{{ x\|safe }}`|`template.HTML` 型で渡す|`th:utext="${x}"`|`dangerouslySetInnerHTML`|
|繰り返し|`@foreach`|`each`|`{% for %}`|`map`|`{% for %}`|`{{range}}`|`th:each`|`map`|
|条件分岐|`@if`|`if`|`{% if %}`|三項演算子 / `&&`|`{% if %}`|`{{if}}`|`th:if`|三項演算子 / `&&`|
|部品化|`<x-card>`|パーシャル|`{% include %}`|コンポーネント|マクロ|`components/card.html`|`th:fragment` + `th:replace`|コンポーネント|

### バリデーション早見表（モジュール4）

|やること|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|検証の置き場所|FormRequest|モデル|フォームクラス|Server Action + zod|`Valid<T>` 構造体|`Rules()` 入力構造体|フォームクラス + アノテーション|`route.go` の検証関数（Go、自作）|
|必須 / 最大100文字|`required` / `max:100`|`presence` / `length`|`CharField(max_length=100)`|`min(1)` / `max(100)`|`required` / `max_length(100)`|`rule.Required` / `rule.Max(100)`|`@NotBlank` / `@Size(max = 100)`|`strings.TrimSpace` で空判定 / `utf8.RuneCountInString` で100文字|
|失敗時|302 リダイレクト|422 で再描画|422 で再描画|状態を返して再描画|302 リダイレクト|302 リダイレクト|200 で再描画|422 と `{"errors":{...}}`（JSON）を返し、画面が表示|
|入力値の復元|`old()`|自動|自動|`defaultValue`|`old()`|`old`|`th:field`（自動）|`useState`|
|日本語化|`lang/ja`|`ja.yml`|`LANGUAGE_CODE = 'ja'`|スキーマに直書き|ルールに直書き|ルールに直書き|`messages_ja.properties`|Go のコードにメッセージを直書き|

### ORM・スコープ早見表（モジュール5）

|やること|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|モデル定義|`class Article extends Model`|`class Article < ApplicationRecord`|`class Article(models.Model)`|`model Article`（`schema.prisma`）|`#[model] struct Article`|素の `struct`|`@Entity class Article`|素の `struct`（`articlestore.Article`）|
|テーブル作成|`make:migration`|`rails generate migration`|`makemigrations`|`prisma migrate dev`|`laravel migrate`|`laravel migrate`|`ddl-auto`|`CREATE TABLE IF NOT EXISTS`（起動時）|
|公開済みスコープ|`scopePublished`|`scope :published`|`QuerySet.published()`|`article.published()`（クライアント拡張）|`Article::published(now)`|`models.Published(now)`|`findBy...LessThanEqual...(now)`|`List` / `Find` の `onlyPublished`（SQL の `WHERE`）|
|許可する属性|`$fillable`|`permit`|`Meta.fields`|zod スキーマ|`#[laravel::input(fills = Article)]`|入力構造体|フォームクラス（DTO）|入力構造体 `Input`|
|作成|`Article::create($request->validated())`|`Article.new(article_params)`|`form.save()`|`createArticle()`（`lib/articles-db.ts`）|`create!(Article { ..form })`|`db.Table("articles").InsertGetID(...)`|`articleRepository.save(article)`|`store.Create(...)`（`database/sql` の `Exec`）|
|テスト実行|`php artisan test`|`bin/rails test`|`python manage.py test`|`npx vitest run`|`cargo test`|`go test ./...`|`./mvnw test`|`go test ./...`|

### 作業ディレクトリと URL

- Laravel / Rails / Django / Next.js / Rust / Go は開発サーバーを立てると、ブラウザで `http://localhost:8000`（Next.js と Rails は `3000`）にウェルカムページが出る
- Next.js + Go は Next.js と同じ `3000`。画面も `route.go` の API も、同じ開発サーバー（`pnpm run dev`）で動く
- Spring Boot は `8080` で起動するが、ウェルカムページは無い。`/` にアクセスすると Whitelabel Error Page（404）になる
- Rust と Go の `laravel` は同じ CLI（`laravel` コマンド 1 つで両方を扱う）

---

## モジュール1：環境構築と全体像

### このモジュールのゴール

1. 開発サーバーを起動する（Spring Boot 以外はウェルカムページが表示される）
2. コンソールで User を「作成 → 取得 → 削除」する（Next.js は node REPL で代用、Spring Boot は `CommandLineRunner` で代用、Next.js + Go は Go の API が User を JSON で返すことで代用）

### 1-1. 環境構築の比較

|項目|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|言語の導入|mise で PHP 8.3 をソースからビルド|mise で Ruby をソースからビルド|mise で Python 3.12|mise で Node.js 26.14.0|mise で Rust（1.100.1）|mise で Go（1.27.4）|mise で Java（Temurin 25）|mise で Node.js 26.14.0 と Go 1.27.4（pnpm 12.5.1）|
|追加ツール|Composer|`gem install rails`|uv（`uv venv` / `uv pip install`）|なし|Node.js、Laravel CLI（0.4.0）|Node.js、Laravel CLI（Rust 版で導入済み）|Maven Wrapper（`./mvnw`）|pnpm、`@tailwindcss/postcss`（`create-next-app` では入らない）|
|作成コマンド|`composer create-project`|`rails new`|`mkdir` / `cd` の後に `django-admin startproject config .` + `python manage.py startapp articles`|`create-next-app`|`laravel new rust-wsl --rust`|`laravel new go-wsl --go`|`curl https://start.spring.io/starter.tgz -d ... \| tar -xzvf -`（Spring Initializr）|`pnpm dlx create-next-app@16.5.0 <名前> --yes --use-pnpm`|
|初期 DB|設定が必要|`rails db:create`|SQLite（デフォルト）|なし|**PostgreSQL**（そのままだと失敗）|**PostgreSQL**（そのままだと失敗）|H2（インメモリ）|なし|
|必要バージョン|PHP 8.3|記載なし|Python 3.12|Node.js|Rust 1.99 以上|Go 1.27 以上|Java 17 以上|Next.js 16.5.0、Go 1.24 以上、Turbopack、`experimental.goRoutes: true`|

### 1-2. 課題: User を作成 → 取得 → 削除

#### 操作の対応表

|操作|Laravel（tinker）|Rails（console）|Django（shell）|Next.js（node REPL）|Rust|Go|Spring Boot（Runner）|Next.js+Go（API）|
|---|---|---|---|---|---|---|---|---|
|作成|`User::create([...])`|`User.create(...)`|`User.objects.create_user(...)`|オブジェクトを作る|`create!(User { ... }).await?`|`model.Create(ctx, &user)`|`userRepository.save(user)`|`User{Name: ..., Email: ...}`（Go の構造体）|
|1件取得|`User::first()`|`User.first`|`User.objects.first()`|`users[0]`|`User::find(id).await?`|`model.Find[models.User](ctx, id)`|`userRepository.findById(id).orElse(null)`|なし（一覧を返すだけ）|
|全件取得|`User::all()`|`User.all`|`User.objects.all()`|`users`|`User::all().await?`|`model.Query[models.User]().Get(ctx)`|`userRepository.findAll()`|`GET /api/users`（`json.NewEncoder(w).Encode(users)`）|
|削除|`$user->delete()`|`user.destroy`|`user.delete()`|なし|`user.delete().await?`|`model.Delete(ctx, &user)`|`userRepository.deleteById(id)`|なし|
|件数|`User::count()`|`User.count`|`User.objects.count()`|`users.length`|`User::query().count().await?`|`model.Query[models.User]().Count(ctx)`|`userRepository.count()`|なし|

> **注意：Rust・Go・Spring Boot には tinker のような対話環境がありません**
>
> Rust・Go は **コンソールコマンド `user:tinker` として書いて実行**。Spring Boot は **`CommandLineRunner` コンポーネントとして実行**しました。Next.js + Go も対話環境は無く、**`curl` で API を叩いて確認**しました。

> **注意：パスワードの扱いが違います**
>
> Laravel は `bcrypt()` を自分で呼ぶ、Rust は `create!` が**自動でハッシュ化**、Go・Spring Boot・Rails・Next.js は**ハッシュ化されない**（今回の使い捨て行は平文のまま）。Next.js + Go の User は、`password` 自体を持たない。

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

### Next.js

#### 環境構築

- WSL2（Ubuntu）上で、導入済みの mise を使って Node.js 26.14.0（LTS）を使用
- `npx create-next-app@latest nextjs-wsl` でプロジェクトを作成（TypeScript・ESLint・Tailwind CSS・App Router をすべて Yes）
- `npm run dev` で開発サーバーを起動し、ウェルカムページを確認

#### 課題: node REPL で簡単な操作を行う

Next.js は DB を持たないため、「User を作る」代わりにオブジェクトと配列を操作します。

```bash
node
```

```javascript
const user = {
  name: 'Test User',
  email: 'test@example.com',
  password: 'password'
};
console.log(user);

const users = [
  { name: 'Test User', email: 'test@example.com', password: 'password' },
  { name: 'Admin User', email: 'admin@example.com', password: 'password' }
];
users.map(u => u.email);
```

```bash
.exit
```

#### つまずいた点

- `create-next-app` で推奨設定（recommended defaults）を選ぶと、TypeScript + ESLint + Tailwind CSS + App Router が一括で有効になる

---

### Rust

#### 環境構築（手順）

```bash
# 1. ビルド用パッケージ
sudo apt update && sudo apt install -y build-essential pkg-config libssl-dev curl git

# 2. Rust（mise 経由。rustup が内部で使われる）
mise use -g rust@latest && mise exec -- rustc --version

# 3. Node.js
mise use -g node@lts && node --version && npm --version

# 4. Laravel CLI
curl -fsSL https://laravel.com/install.sh | sh
source $HOME/.config/laravel-cli/env.sh && which -a laravel && laravel --version

# 5. プロジェクト作成と起動
laravel new rust-wsl --rust
cd rust-wsl
laravel migrate
laravel dev
```

動作確認時のバージョン: Rust 1.100.1、Node.js v26.14.0、Laravel CLI 0.4.0。

#### DB を PostgreSQL から SQLite に切り替える

初期状態では `laravel migrate` が PostgreSQL（`127.0.0.1:5432`）に接続しようとして失敗します。**Rust 版は 3 か所**を変更します。

1. `Cargo.toml` の features に `database-sqlite` を追加

```toml
laravel-rust = { version = "0.1", features = ["database-postgres", "database-sqlite", "redis", "sqs"] }
```

2. `.env` の接続先を変更（`DB_CONNECTION` と `DATABASE_URL` **両方**）

```
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://database/database.sqlite?mode=rwc
```

3. `database` ディレクトリを作成（`mode=rwc` でファイルは自動作成される）

```bash
mkdir -p database
```

#### 課題: `user:tinker` コマンドで User を作成 → 取得 → 削除

`src/console/user_tinker.rs`（新規作成）:

```rust
use laravel::console::{Console, command};
use laravel::model::create;

use crate::models::User;

/// Create, fetch and delete a User (tinker-style exercise).
#[command("user:tinker")]
pub async fn user_tinker(console: &mut Console) -> laravel::Result<()> {
    // Clean up leftovers from a previous run.
    User::query()
        .filter(User::email.eq("test@example.com"))
        .delete()
        .await?;

    // 1. Create one User.
    let user = create!(User {
        name: "Test User",
        email: "test@example.com",
        password: "password",
    })
    .await?;
    console.info(format!(
        "[create] id={} name={} email={}",
        user.id, user.name, user.email
    ));

    // 2. Fetch it back.
    if let Some(found) = User::find(user.id).await? {
        console.info(format!("[find] id={} email={}", found.id, found.email));
    }
    let all = User::all().await?;
    console.info(format!("[all] count={}", all.len()));

    // 3. Delete it.
    user.delete().await?;
    console.info("[delete] done");

    // 4. Confirm it is gone.
    let count = User::query().count().await?;
    console.info(format!("[count] {}", count));

    Ok(())
}
```

`src/console/mod.rs`（`mod user_tinker;` を追加）:

```rust
mod inspire;
mod user_tinker;

use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.command("inspire").hourly();
}
```

実行:

```bash
laravel user:tinker
```

結果:

```
[create] id=1 name=Test User email=test@example.com
[find] id=1 email=test@example.com
[all] count=1
[delete] done
[count] 0
```

#### つまずいた点

- `mise use rust` で「`/usr/bin` に既存の Rust がある」という警告が出た。`which -a rustc` で `~/.cargo/bin` が先に解決されていれば問題なし
- 初回の `laravel migrate` が PostgreSQL に接続できず失敗 → 上記の SQLite 切り替えで解決
- Rust には対話環境がないので、`#[command]` を付けた関数を作れば、`mod` 宣言（`src/console/mod.rs`）だけで自動登録される
- 詳しい API は、プロジェクト同梱の `.agents/skills/` と、フレームワーク同梱ドキュメント（`.agents/skills/writing-laravel-rust-apps/scripts/docs-path.sh` でパスが分かる）に載っている

---

### Go

#### 環境構築（手順）

Node.js と Laravel CLI は Rust 版で導入済みの前提です。

```bash
# 1. Go（mise 経由）
mise use -g go@latest && go version

# 2. プロジェクト作成
laravel new go-wsl --go
cd go-wsl
```

動作確認時のバージョン: Go 1.27.4。

#### DB を PostgreSQL から SQLite に切り替える

Go 版の `.env` には `DB_CONNECTION` が無く、接続先は `DATABASE_URL` だけで決まります。使える DB は `bootstrap/app.go` の `Drivers` で決まるため、**Go 版は 3 か所**を変更します。

1. `bootstrap/app.go` に SQLite ドライバを追加

```go
import (
    // ...
    "go.laravel.com/db/postgres"
    "go.laravel.com/db/sqlite"   // 追加
    // ...
)

// Options() の中
Drivers:    []db.Driver{postgres.Driver, sqlite.Driver},   // sqlite.Driver を追加
```

2. 依存を取り込んでビルドを確認

```bash
gofmt -w bootstrap/app.go && go mod tidy && go build ./...
```

3. `.env` の接続先を変更し、`database` ディレクトリを作成

```bash
mkdir -p database
sed -i 's|^DATABASE_URL=.*|DATABASE_URL=sqlite://database/database.sqlite|' .env
```

その後 `laravel migrate` → `laravel dev` で起動します。

#### 課題: `user:tinker` コマンドで User を作成 → 取得 → 削除

`commands/user_tinker.go`（新規作成）:

```go
package commands

import (
    "context"

    "go.laravel.com/console"
    "go.laravel.com/db"
    "go.laravel.com/model"

    "app/models"
)

// UserTinker creates, fetches and deletes a User (tinker-style exercise).
type UserTinker struct{}

func (*UserTinker) Name() string        { return "user:tinker" }
func (*UserTinker) Description() string { return "Create, fetch and delete a User" }

func (*UserTinker) Run(ctx context.Context, c *console.Console) error {
    // Clean up leftovers from a previous run.
    if _, err := db.Table("users").Where("email", "=", "test@example.com").Delete(ctx); err != nil {
        return err
    }

    // 1. Create one User (password is a plain placeholder for this throwaway row).
    user := models.User{
        Name:     "Test User",
        Email:    "test@example.com",
        Password: "password",
    }
    if err := model.Create(ctx, &user); err != nil {
        return err
    }
    c.Successf("[create] id=%d name=%s email=%s", user.ID, user.Name, user.Email)

    // 2. Fetch it back.
    found, err := model.Find[models.User](ctx, user.ID)
    if err != nil {
        return err
    }
    c.Successf("[find] id=%d email=%s", found.ID, found.Email)

    all, err := model.Query[models.User]().Get(ctx)
    if err != nil {
        return err
    }
    c.Successf("[all] count=%d", len(all))

    // 3. Delete it.
    if err := model.Delete(ctx, &user); err != nil {
        return err
    }
    c.Successf("[delete] done")

    // 4. Confirm it is gone.
    count, err := model.Query[models.User]().Count(ctx)
    if err != nil {
        return err
    }
    c.Successf("[count] %d", count)

    return nil
}
```

`commands/commands.go`（`&UserTinker{}` を追加して登録）:

```go
package commands

import laravel "go.laravel.com"

var All = []laravel.Command{
    &Inspire{},
    &UserTinker{},
}
```

実行:

```bash
laravel user:tinker
```

結果は Rust 版と同じです。

#### つまずいた点

- 初回の `laravel migrate` が PostgreSQL に接続できず失敗 → 上記の SQLite 切り替えで解決
- SQLite ドライバを追加した直後は `go: updates to go.mod needed` というエラーになる → `go mod tidy` で依存を取り込む
- `cat > ... <<'EOF'` でタブ文字を含むコードを貼り付けると、ターミナルがタブを補完として解釈してファイルが壊れる → インデントをスペースで書き、あとから `gofmt -w` でタブに整形する
- Go 版のモデルは素の Go 構造体で、操作は `model` パッケージの関数に渡して行う。どの操作にも `context.Context`（`Run` が受け取る `ctx`）を渡す
- `laravel make:command` でコマンドの雛形を作れる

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

### Next.js + Go

#### 環境構築

- WSL2（Ubuntu）上で、導入済みの mise を使い、Node.js 26.14.0 と Go 1.27.4、pnpm 12.5.1 を使用
- `pnpm dlx create-next-app@16.5.0 nextjs-go-wsl --yes --use-pnpm` でプロジェクトを作成（Go Route Handlers が入った 16.5.0 を指定）。推奨設定で、TypeScript・ESLint・Tailwind CSS・App Router が有効になる
- `gh` コマンドが無いので、GitHub のリポジトリはブラウザで作成
- `pnpm add -D @tailwindcss/postcss@^4.3.5` と `postcss.config.mjs` を足して、起動時の `Unknown at rule: @theme` の警告を解消
- `next.config.ts` に `experimental: { goRoutes: true }` を追加（Turbopack と、PATH に通した Go 1.24 以上が必要）
- `pnpm run dev` で開発サーバーを起動し、`/`（200）と `/api/users`（200、JSON）を確認

#### 課題: Go の API で User を返す

対話環境が無いので、`app/api/users/route.go` で User を作り、JSON で返す。

`next.config.ts`

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: { goRoutes: true },
};

export default nextConfig;
```

`app/api/users/route.go`

```go
package route

import (
	"encoding/json"
	"net/http"
)

type User struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func GET(w http.ResponseWriter, r *http.Request) {
	users := []User{
		{Name: "Test User", Email: "test@example.com"},
		{Name: "Admin User", Email: "admin@example.com"},
	}
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(users)
}
```

```bash
pnpm run dev
curl -s -i http://127.0.0.1:3000/api/users
```

`HTTP/1.1 200 OK`、`content-type: application/json` で、次の本文が返れば成功。

```json
[{"name":"Test User","email":"test@example.com"},{"name":"Admin User","email":"admin@example.com"}]
```

#### つまずいた点

- Go Route Handlers は**実験的機能**で、公式は本番利用を推奨していない
- `route.go` は `package route`（`package main` は不可）で、`main` 関数は書かない。`zz_next_route_*.go` は生成コード用に予約されているので作らない
- **API だけが Go で、画面は Node.js のまま**。`page` や `layout` は Go で書けない
- 同じ URL に、`route.go` と `page` や `route.ts` を並べることはできない
- 外部パッケージは、`go.mod` と、事前の `go get` が必要（ビルド中に自動では取得されない）。Go は CGO 無効でビルドされる
- `go run` や `go test` で `route.go` を直接動かしても、Next.js が生成するラッパーが無いので動かない。動作確認は `pnpm run dev` + `curl`
- `create-next-app@16.5.0` では Tailwind の設定（`@tailwindcss/postcss` と `postcss.config.mjs`）が入らないので、足す
- `pnpm-workspace.yaml` の `allowBuilds` は、`sharp` と `unrs-resolver` が最初から `false`

---

## モジュール2：ルーティングとコントローラ

### このモジュールのゴール

記事（articles）の CRUD 用 **7 ルート**を一括で定義し、ルート一覧で確認する。

### 2-1. 一括定義の比較

|項目|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|一括定義|`Route::resource('articles', ArticleController::class)`|`resources :articles`|手書き（7ルート）|ファイル配置（`app/articles/`）|`resource!(articles)`|`route.Resource("articles", routing.Resource{...})`|アノテーション7つ|ファイル配置（`app/api/articles/route.go` と `[id]/route.go`）|
|書く場所|`routes/web.php`|`config/routes.rb`|`articles/urls.py` + `config/urls.py`|`app/` 以下のフォルダ|`src/routes/web.rs`|`routes/web.go`|`ArticleController.java`|`app/api/articles/` 以下|
|コントローラ|クラス（`ArticleController`）|クラス（`ArticlesController`）|関数ベースビュー|なし（ファイルごと）|モジュール（関数の集まり）|パッケージ（関数の集まり）|クラスメソッド|なし（`GET` / `POST` / `PUT` / `DELETE` の関数名がそのままハンドラ）|
|置き場所|`app/Http/Controllers/ArticleController.php`|`app/controllers/articles_controller.rb`|`articles/views.py`|`app/articles/page.tsx` など|`src/http/handlers/articles.rs`|`handlers/articles/articles.go`|`controller/ArticleController.java`|`app/api/articles/route.go`、`app/api/articles/[id]/route.go`|
|生成コマンド|`php artisan make:controller`|`rails generate controller`|なし（手書き）|なし（手書き）|なし（手書き）|なし（手書き）|なし（手書き）|なし（手書き）|
|ルート確認|`php artisan route:list`|`rails routes`|`show_urls`（拡張）|ファイルツリー|`laravel route:list`|`laravel route:list`|Actuator 等が必要|ファイルツリーと `curl`|
|ルート名|あり（`articles.index`）|あり（`article`）|あり（`articles:index`）|なし|**なし**|あり（`articles.index`）|なし（デフォルト）|なし|
|パラメータ表記|`{article}`|`:id`|`<int:pk>`|`[id]`|`{article}`|`{article}`|`{id}`|`[id]`|
|URL パラメータの受け取り|引数 `show(string $id)`|`params[:id]`|引数 `show(request, pk)`|`params`（Promise）|引数にモデルを書くと自動で取得（`post: Post`）。今回は未使用|`r.PathValue("article")`。今回は未使用|`@PathVariable Long id`|`r.PathValue("id")`|

### 2-2. 記事 CRUD の 7 ルート対応表

|HTTP メソッド|URL|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|---|
|GET|`/articles`|`index`|`index`|`index`|`app/articles/page.tsx`|`articles::index`|`articles.Index`|`index()`|`app/api/articles/route.go`（GET）|
|GET|`/articles/create`（Rails/Next.js は `new`）|`create`|`new`|`create`|`app/articles/new/page.tsx`|`articles::create`|`articles.Create`|`create()`|`app/articles/new/page.tsx`（画面は TSX。モジュール4で作成）|
|POST|`/articles`|`store`|`create`|`store`|`app/api/articles/route.ts`（POST）|`articles::store`|`articles.Store`|`store()`|`app/api/articles/route.go`（POST）|
|GET|`/articles/{id}`|`show`|`show`|`show`|`app/articles/[id]/page.tsx`|`articles::show`|`articles.Show`|`show()`|`app/api/articles/[id]/route.go`（GET）|
|GET|`/articles/{id}/edit`|`edit`|`edit`|`edit`|`app/articles/[id]/edit/page.tsx`|`articles::edit`|`articles.Edit`|`edit()`|`app/articles/[id]/edit/page.tsx`（画面は TSX。モジュール5で作成）|
|PUT / PATCH|`/articles/{id}`|`update`|`update`|`update`|`app/api/articles/[id]/route.ts`（PUT）|`articles::update`|`articles.Update`|`update()`|`app/api/articles/[id]/route.go`（PUT）|
|DELETE|`/articles/{id}`|`destroy`|`destroy`|`destroy`|`app/api/articles/[id]/route.ts`（DELETE）|`articles::destroy`|`articles.Destroy`|`destroy()`|`app/api/articles/[id]/route.go`（DELETE）|

> **ヒント：覚え方**
>
> Laravel・Django の `create`/`store` が、Rails では `new`/`create` に対応する（名前が1つずれる）。

### 2-3. 7 ルートの URL とルート名（Laravel / Rails / Django / Go）

|HTTP メソッド|URL|アクション|Laravel のルート名|Rails のルート名|Django のルート名|Go のルート名|
|---|---|---|---|---|---|---|
|GET|`/articles`|`index`|`articles.index`|`articles`|`articles:index`|`articles.index`|
|GET|`/articles/create`（Rails は `/articles/new`）|`create` / `new`|`articles.create`|`new_article`|`articles:create`|`articles.create`|
|POST|`/articles`|`store` / `create`|`articles.store`|`articles`|`articles:store`|`articles.store`|
|GET|`/articles/{article}`（Rails は `:id`）|`show`|`articles.show`|`article`|`articles:show`|`articles.show`|
|GET|`/articles/{article}/edit`|`edit`|`articles.edit`|`edit_article`|`articles:edit`|`articles.edit`|
|PUT / PATCH|`/articles/{article}`|`update`|`articles.update`|`article`|`articles:update`|`articles.update`|
|DELETE|`/articles/{article}`|`destroy`|`articles.destroy`|`article`|`articles:destroy`|`articles.destroy`|

#### ルート名とは（Next.js・Next.js + Go・Rust・Spring Boot にない理由）

ルート名は、URL に付ける「あだ名」。リンクを作るときに URL を直接書かず、あだ名を使える。URL を変えても、定義の1か所を直せばリンク側は直さずに済む。

**Laravel（あだ名あり）**

```php
Route::get('/articles/{id}', ...)->name('articles.show');  // 定義時にあだ名を付ける
route('articles.show', 1)                                  // リンク作成：あだ名と値を渡す → /articles/1
```

**Rust（あだ名の代わりに関数の名前）**

定義時にあだ名を付ける場所がない。代わりに、そのルートを処理する関数の名前を渡す。

```rust
route("articles::show", article)   // → /articles/1（`articles.rs` の `show` 関数という意味）
```

URL を変えても関数の名前が同じなら、リンク側は直さずに済む。あだ名の役目を関数の名前が果たしている。

**Spring Boot（あだ名なし）**

あだ名も関数の名前も使わず、リンクに URL の形を直接書く。

```html
<a th:href="@{/articles/{id}(id=${article.id})}">
```

URL を変えると、この書き方をしたリンクをすべて探して直す必要がある。

**Next.js（そもそも定義がない）**

URL がファイルの置き場所で決まるので、ルートを定義する場面がない。リンクは `<Link href="/articles/1">` のように URL の文字列を直接書く。Next.js + Go も同じで、`route.go` の置き場所が URL になる。

|フレームワーク|リンクの作り方|URL を変えたとき|
|---|---|---|
|Laravel / Rails / Django / Go|あだ名を渡す|定義の1か所だけ直す|
|Rust|関数の名前を渡す|定義の1か所だけ直す|
|Spring Boot / Next.js / Next.js + Go|URL を直接書く|リンクを全部直す|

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

### Next.js

#### やったこと

- `app/` 以下にフォルダとファイルを作るだけで、URL とページが決まる（**ファイルが 1 つのアクション**）
- 画面は `page.tsx`、API（保存・更新・削除）は `route.ts` に分けて実装
- `curl` で API の動作を確認

#### 作成したファイル

```
app/
├── articles/
│   ├── page.tsx              → GET /articles
│   ├── new/
│   │   └── page.tsx          → GET /articles/new
│   └── [id]/
│       ├── page.tsx          → GET /articles/:id
│       └── edit/
│           └── page.tsx      → GET /articles/:id/edit
└── api/
    └── articles/
        ├── route.ts          → POST /api/articles
        └── [id]/
            └── route.ts      → PUT / DELETE /api/articles/:id
```

#### 記事一覧ページ（`app/articles/page.tsx`）

```tsx
export default function ArticlesIndexPage() {
  return (
    <main className="p-8">
      <h1 className="text-2xl font-bold">記事一覧ページ</h1>
    </main>
  );
}
```

#### 記事作成フォームページ（`app/articles/new/page.tsx`）

```tsx
export default function ArticlesNewPage() {
  return (
    <main className="p-8">
      <h1 className="text-2xl font-bold">記事作成フォーム</h1>
    </main>
  );
}
```

#### 記事詳細ページ（`app/articles/[id]/page.tsx`）

```tsx
export async function generateStaticParams() {
  return [{ id: '1' }];
}

interface ArticlesShowPageProps {
  params: Promise<{
    id: string;
  }>;
}

export default async function ArticlesShowPage({ params }: ArticlesShowPageProps) {
  const { id } = await params;
  return (
    <main className="p-8">
      <h1 className="text-2xl font-bold">記事詳細: ID = {id}</h1>
    </main>
  );
}
```

#### 記事編集フォームページ（`app/articles/[id]/edit/page.tsx`）

```tsx
export async function generateStaticParams() {
  return [{ id: '1' }];
}

interface ArticlesEditPageProps {
  params: Promise<{
    id: string;
  }>;
}

export default async function ArticlesEditPage({ params }: ArticlesEditPageProps) {
  const { id } = await params;
  return (
    <main className="p-8">
      <h1 className="text-2xl font-bold">記事編集フォーム: ID = {id}</h1>
    </main>
  );
}
```

#### API: 保存（`app/api/articles/route.ts`）

```ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const body = await request.json();
  return NextResponse.json({ message: '記事を保存しました', data: body });
}
```

#### API: 更新・削除（`app/api/articles/[id]/route.ts`）

```ts
import { NextRequest, NextResponse } from 'next/server';

interface RouteParams {
  params: Promise<{
    id: string;
  }>;
}

export async function PUT(request: NextRequest, { params }: RouteParams) {
  const { id } = await params;
  const body = await request.json();
  return NextResponse.json({ message: `記事を更新しました: ID = ${id}`, data: body });
}

export async function DELETE(request: NextRequest, { params }: RouteParams) {
  const { id } = await params;
  return NextResponse.json({ message: `記事を削除しました: ID = ${id}` });
}
```

#### curl での動作確認

```bash
# POST
curl -X POST http://localhost:3000/api/articles   -H "Content-Type: application/json"   -d '{"title":"テスト記事","content":"本文です"}'

# PUT
curl -X PUT http://localhost:3000/api/articles/1   -H "Content-Type: application/json"   -d '{"title":"更新された記事"}'

# DELETE
curl -X DELETE http://localhost:3000/api/articles/1
```

#### つまずいた点

- Next.js 16 では `cacheComponents` がデフォルトで有効になり、`dynamic = 'force-dynamic'` と互換性がない
- 動的ルートでは `generateStaticParams` を定義して、プリレンダリング用パラメータを指定する必要がある
- API ルートでは `NextRequest` と `NextResponse` を使う
- `params` は Promise なので `await` してから使う

---

### Rust

#### やったこと

- ハンドラのモジュール `articles` を作り、`resource!(articles)` の **1 行**で 7 ルートを登録
- 各ハンドラは固定文字列を返すだけの最小実装
- `laravel route:list` で 7 ルートを確認

#### 書き方のポイント

- コントローラというクラスは無く、**アクション名の関数を置いたモジュール**を `resource!` に渡す
- 関数を書いたアクションだけルートが作られる（`create` や `edit` を省略した API 向けの構成も可能）
- URI のパラメータ名はモジュール名から自動で単数形になる（`articles` → `{article}`）
- `route:list` に**ルート名の列は出ない**

#### `route:list` の結果

```
Method         URI                       Handler
GET|HEAD       /                         welcome::show
GET|HEAD       /articles                 articles::index
GET|HEAD       /articles/create          articles::create
POST           /articles                 articles::store
GET|HEAD       /articles/{article}       articles::show
GET|HEAD       /articles/{article}/edit  articles::edit
PUT|PATCH      /articles/{article}       articles::update
DELETE         /articles/{article}       articles::destroy
```

（`/api/version` などのフレームワーク標準のルートは省略）

#### `src/http/handlers/articles.rs`

```rust
pub async fn index() -> &'static str {
    "articles.index"
}

pub async fn create() -> &'static str {
    "articles.create"
}

pub async fn store() -> &'static str {
    "articles.store"
}

pub async fn show() -> &'static str {
    "articles.show"
}

pub async fn edit() -> &'static str {
    "articles.edit"
}

pub async fn update() -> &'static str {
    "articles.update"
}

pub async fn destroy() -> &'static str {
    "articles.destroy"
}
```

#### `src/http/handlers/mod.rs`

```rust
pub mod articles;
pub mod welcome;
```

#### `src/routes/web.rs`

```rust
use laravel::http::middleware::PreventRequestForgery;
use laravel::prelude::*;
use laravel::routing::resource;

use crate::http::handlers::{articles, welcome};

pub fn routes(route: &mut Router) {
    route.get("/", welcome::show);

    resource!(articles);

    route
        .fallback(async || laravel::abort(404))
        .without_middleware::<PreventRequestForgery>();
}
```

---

### Go

#### やったこと

- ハンドラのパッケージ `handlers/articles` を作り、`route.Resource("articles", routing.Resource{...})` で 7 ルートを登録
- 各ハンドラは固定文字列を返すだけの最小実装
- `laravel route:list` で 7 ルートを確認

#### 書き方のポイント

- 各アクションの関数を `routing.Resource` の `Index` / `Create` / `Store` / `Show` / `Edit` / `Update` / `Destroy` に **1 つずつ渡す**（Rust 版はモジュールを渡すだけ）
- 指定しなかったフィールドのルートは作られない
- パラメータ名はリソース名から自動で単数形になる（`articles` → `{article}`）。変えたい場合は `Parameter` フィールドを指定する
- `route:list` に**ルート名の列が出る**（`articles.index` など）

#### `route:list` の結果

```
Method     URI                                   Name              Handler
GET|HEAD   /                                                       welcome.Show
GET|HEAD   /articles                             articles.index    articles.Index
GET|HEAD   /articles/create                      articles.create   articles.Create
POST       /articles                             articles.store    articles.Store
GET|HEAD   /articles/{article}                   articles.show     articles.Show
GET|HEAD   /articles/{article}/edit              articles.edit     articles.Edit
PUT|PATCH  /articles/{article}                   articles.update   articles.Update
DELETE     /articles/{article}                   articles.destroy  articles.Destroy
```

（`/up` や `/api/version` などのフレームワーク標準のルートは省略）

#### `handlers/articles/articles.go`

```go
package articles

import "go.laravel.com/web"

func Index(r *web.Request) *web.Response {
    return web.Text("articles.index")
}

func Create(r *web.Request) *web.Response {
    return web.Text("articles.create")
}

func Store(r *web.Request) *web.Response {
    return web.Text("articles.store")
}

func Show(r *web.Request) *web.Response {
    return web.Text("articles.show")
}

func Edit(r *web.Request) *web.Response {
    return web.Text("articles.edit")
}

func Update(r *web.Request) *web.Response {
    return web.Text("articles.update")
}

func Destroy(r *web.Request) *web.Response {
    return web.Text("articles.destroy")
}
```

#### `routes/web.go`

```go
package routes

import (
    "net/http"

    "go.laravel.com/config"
    "go.laravel.com/routing"
    "go.laravel.com/web"

    "app/handlers/articles"
    "app/handlers/welcome"
)

func Web(route *routing.Router, cfg *config.Config) {
    route.Get("/", welcome.Show)

    route.Resource("articles", routing.Resource{
        Index:   articles.Index,
        Create:  articles.Create,
        Store:   articles.Store,
        Show:    articles.Show,
        Edit:    articles.Edit,
        Update:  articles.Update,
        Destroy: articles.Destroy,
    })

    route.Fallback(func(*web.Request) *web.Response {
        return web.Abort(http.StatusNotFound)
    })
}
```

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

### Next.js + Go

#### やったこと

- `app/api/articles/route.go` に `GET`（一覧）と `POST`（作成）、`app/api/articles/[id]/route.go` に `GET`（詳細）、`PUT`（更新）、`DELETE`（削除）を実装
- 7 ルートのうち、**API になるのは 5 つだけ**。`create` と `edit` はフォームの画面なので、`page.tsx` 側で作る（モジュール4・5）
- HTTP メソッドは**関数名**（`GET` / `POST` / `PUT` / `DELETE`）で決まる。ルートの定義ファイルは無く、ファイルの置き場所が URL になる
- 記事は `id`・`title`・`body` を持つ `Article` 構造体で、データはメモリ上のスライスに持ち、`sync.Mutex` で保護
- 動的セグメント `[id]` の値は `r.PathValue("id")` で取得。存在しない id は `404` と `{"error":"article not found"}`
- `pnpm run dev` + `curl` で、一覧 200、作成 201、詳細 200、更新 200、削除 200、存在しない id 404 を確認

#### `app/api/articles/route.go`

```go
package route

import (
	"encoding/json"
	"net/http"
	"strconv"
	"sync"
)

type Article struct {
	ID    string `json:"id"`
	Title string `json:"title"`
	Body  string `json:"body"`
}

type articleInput struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

var (
	articlesMu sync.Mutex
	nextID     = 3
	articles   = []Article{
		{ID: "1", Title: "First Article", Body: "Hello from Go route handler"},
		{ID: "2", Title: "Second Article", Body: "Routing module practice"},
	}
)

func writeJSON(w http.ResponseWriter, status int, payload any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(payload)
}

func GET(w http.ResponseWriter, r *http.Request) {
	articlesMu.Lock()
	snapshot := make([]Article, len(articles))
	copy(snapshot, articles)
	articlesMu.Unlock()

	writeJSON(w, http.StatusOK, snapshot)
}

func POST(w http.ResponseWriter, r *http.Request) {
	var input articleInput
	if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
		writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid JSON body"})
		return
	}

	articlesMu.Lock()
	id := strconv.Itoa(nextID)
	nextID++
	created := Article{ID: id, Title: input.Title, Body: input.Body}
	articles = append(articles, created)
	articlesMu.Unlock()

	writeJSON(w, http.StatusCreated, created)
}
```

#### `app/api/articles/[id]/route.go`

```go
package route

import (
	"encoding/json"
	"net/http"
	"sync"
)

type Article struct {
	ID    string `json:"id"`
	Title string `json:"title"`
	Body  string `json:"body"`
}

type articleInput struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

var (
	itemMu       sync.Mutex
	itemArticles = []Article{
		{ID: "1", Title: "First Article", Body: "Hello from Go route handler"},
		{ID: "2", Title: "Second Article", Body: "Routing module practice"},
	}
)

func writeItemJSON(w http.ResponseWriter, status int, payload any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(payload)
}

func findArticleIndexLocked(id string) int {
	for i, a := range itemArticles {
		if a.ID == id {
			return i
		}
	}
	return -1
}

func GET(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")

	itemMu.Lock()
	idx := findArticleIndexLocked(id)
	if idx == -1 {
		itemMu.Unlock()
		writeItemJSON(w, http.StatusNotFound, map[string]string{"error": "article not found"})
		return
	}
	article := itemArticles[idx]
	itemMu.Unlock()

	writeItemJSON(w, http.StatusOK, article)
}

func PUT(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")

	var input articleInput
	if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
		writeItemJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid JSON body"})
		return
	}

	itemMu.Lock()
	idx := findArticleIndexLocked(id)
	if idx == -1 {
		itemMu.Unlock()
		writeItemJSON(w, http.StatusNotFound, map[string]string{"error": "article not found"})
		return
	}
	itemArticles[idx].Title = input.Title
	itemArticles[idx].Body = input.Body
	updated := itemArticles[idx]
	itemMu.Unlock()

	writeItemJSON(w, http.StatusOK, updated)
}

func DELETE(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")

	itemMu.Lock()
	idx := findArticleIndexLocked(id)
	if idx == -1 {
		itemMu.Unlock()
		writeItemJSON(w, http.StatusNotFound, map[string]string{"error": "article not found"})
		return
	}
	itemArticles = append(itemArticles[:idx], itemArticles[idx+1:]...)
	itemMu.Unlock()

	writeItemJSON(w, http.StatusOK, map[string]string{"deleted": id})
}
```

#### curl での動作確認

```bash
curl -s -w "\nHTTP_STATUS:%{http_code}\n" http://localhost:3000/api/articles
curl -s -w "\nHTTP_STATUS:%{http_code}\n" -X POST http://localhost:3000/api/articles -H 'Content-Type: application/json' -d '{"title":"Third Article","body":"Created via POST"}'
curl -s -w "\nHTTP_STATUS:%{http_code}\n" http://localhost:3000/api/articles/1
curl -s -w "\nHTTP_STATUS:%{http_code}\n" -X PUT http://localhost:3000/api/articles/1 -H 'Content-Type: application/json' -d '{"title":"Updated Article","body":"Updated via PUT"}'
curl -s -w "\nHTTP_STATUS:%{http_code}\n" -X DELETE http://localhost:3000/api/articles/1
curl -s -w "\nHTTP_STATUS:%{http_code}\n" http://localhost:3000/api/articles/999
```

#### つまずいた点

- `route.go` と `[id]/route.go` は別のディレクトリ（別パッケージ）で、記事データの変数もそれぞれ別（`articles` と `itemArticles`）。`POST` で作った記事は `GET /api/articles/:id` では見えず、`PUT` / `DELETE` の結果も一覧に反映されない。モジュール5で、共通の保存先（`internal/articlestore`）に切り出して解消した
- `route:list` に当たるコマンドは無く、`curl` で叩いて確かめる
- エラーの JSON と `404` などのステータスは、自分で組み立てて返す（`w.WriteHeader`）
- 開発サーバーは、確認後に止める（`:3000` が残らないようにする）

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

|項目|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|テンプレートエンジン|Blade|ERB|Django Template|JSX（React）|Jinja|Go 標準 `html/template`|Thymeleaf|JSX（React）。画面は TypeScript のまま（Go では書けない）|
|ビューの場所|`resources/views/*.blade.php`|`app/views/`|`articles/templates/`|`app/` 以下の `page.tsx`|`resources/views/*.html`|`resources/views/*.html`|`src/main/resources/templates/*.html`|`app/` 以下の `page.tsx`|
|共通レイアウトの場所|`layouts/app.blade.php`|`layouts/articles.html.erb`|`articles/templates/layouts/base.html`|`app/articles/layout.tsx`|`layouts/app.html`|`layouts/app.html`|`templates/layout.html`|`app/articles/layout.tsx`|
|レイアウトの適用|`@extends('layouts.app')` と書く|**コントローラ名と同じ名前で自動適用**|子ビューで `{% extends %}` と書く|**フォルダの `layout.tsx` が自動適用**|子ビューで `{% extends %}` と書く|子ビューで `{{template}}` と書く|親レイアウトに `th:fragment` を定義し `th:replace` で呼ぶ|**フォルダの `layout.tsx` が自動適用**|
|差し込み位置（レイアウト側）|`@yield('content')`|`yield`|`{% block content %}`|`{children}`|`{% block content %}{% endblock %}`|`{{block "content" .}}{{end}}`|`th:replace="${content}"`|`{children}`|
|差し込み内容（ページ側）|`@section('content')`|ページ本体がそのまま入る|`{% block content %}`|ページ本体がそのまま入る|`{% block content %}`|`{{define "content"}}`|`th:fragment="content"`|ページ本体がそのまま入る|
|タイトルの差し替え|`@section('title', ...)`|`content_for :title`|`{% block title %}`|`metadata`|`{% block title %}`|`{{define "head"}}`|`th:text="${title}"`|`metadata`|
|描画の呼び出し|`view('articles.index', [...])`|インスタンス変数（`@articles`）|`render(request, "...", {...})`|コンポーネントがデータを import|`view("articles.index", data! {...})`|`web.View("articles.index", IndexPage{...})`|`return "articles/index"` + `model.addAttribute`|コンポーネントがデータを import（モジュール5以降は `lib/articles.ts` が Go の API を `fetch`）|
|ビューのパス表記|`articles.index`（ドット）|`articles/index`|スラッシュ（`articles/index.html`）|フォルダ構成|`articles.index`（ドット）|`articles.index`（ドット）|`articles/index`（スラッシュ）|フォルダ構成|

### 3-2. 出力・エスケープ・制御構文の比較

|項目|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|出力（エスケープあり）|`{{ $x }}`|`<%= x %>`|`{{ x }}`|`{x}`|`{{ x }}`|`{{.X}}`|`th:text="${x}"`|`{x}`|
|エスケープなし|`{!! $x !!}`|`raw x`|`{{ x\|safe }}`|`dangerouslySetInnerHTML`|`{{ x\|safe }}`|値を `template.HTML` 型で渡す|`th:utext="${x}"`|`dangerouslySetInnerHTML`|
|繰り返し|`@foreach` / `@forelse`|`each`|`{% for %}`|`map`|`{% for %}` ... `{% else %}`|`{{range}}` ... `{{else}}`|`th:each`|`map`|
|条件分岐|`@if`|`if`|`{% if %}`|三項演算子 / `&&`|`{% if %}`|`{{if}}`|`th:if`|三項演算子 / `&&`|
|部品化|`<x-card>`|パーシャル|`{% include %}`|コンポーネント|マクロ|`components/card.html`|`th:fragment` + `th:replace`|コンポーネント|
|部分テンプレート|`@include`|`render "partial"`|`{% include %}`|コンポーネントを import|`{% include %}`|`{{template "name" .}}`|`th:replace="~{...}"`|コンポーネントを import|
|リンク（URL 生成）|`route('articles.show', $id)`|`article_path(id)`|`{% url "articles:show" article.id %}`|`<Link href>`|`route("articles::show", article)`|`route "articles.show" "article" .ID`|`th:href="@{/articles/{id}(id=${article.id})}"`|`<Link href>`|

> **ヒント：覚え方**
>
> エスケープなしは名前が**危険を示す**（`raw` / `dangerouslySet...` / `safe` / `{!! !!}` / `template.HTML` / `th:utext`）。普通に出力すれば安全、わざわざ書いたときだけ解除される。

> **注意：自動エスケープが基本**
>
> 8 つとも、**自動エスケープが基本**。信頼できる HTML にだけエスケープ解除を使う。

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

### Next.js

#### ファイル構成

```
app/articles/
├── layout.tsx            共通レイアウト（/articles 配下に自動適用）
├── page.tsx              一覧
└── [id]/page.tsx         詳細
components/Card.tsx       コンポーネント
lib/articles.ts           記事データ
postcss.config.mjs        Tailwind を有効にする設定（後述）
```

#### データ（`lib/articles.ts`）

```ts
export type Article = {
  id: number;
  title: string;
  body: string;
};

export const articles: Article[] = [
  { id: 1, title: "レイアウトの基本", body: "ネストレイアウトは <strong>layout.tsx</strong> を使う" },
  { id: 2, title: "コンポーネント", body: "<em>Card</em> と children で部品化" },
  { id: 3, title: "条件分岐と繰り返し", body: "map と三項演算子で繰り返しと分岐" },
];

export function findArticle(id: number): Article | undefined {
  return articles.find((article) => article.id === id);
}
```

#### コンポーネント（`components/Card.tsx`）

```tsx
import type { ReactNode } from "react";

type CardProps = {
  title: string;
  children: ReactNode;
};

export default function Card({ title, children }: CardProps) {
  return (
    <div className="rounded-lg border border-gray-300 p-4">
      <h2 className="mb-2 text-xl font-bold">{title}</h2>
      <div>{children}</div>
    </div>
  );
}
```

#### レイアウト（`app/articles/layout.tsx`）

```tsx
import Link from "next/link";
import type { ReactNode } from "react";

export default function ArticlesLayout({ children }: { children: ReactNode }) {
  return (
    <div className="flex min-h-screen flex-col">
      <header className="bg-black px-6 py-3">
        <Link href="/articles" className="font-bold text-white">
          Articles
        </Link>
      </header>
      <main className="mx-auto w-full max-w-2xl flex-1 px-4 py-6">{children}</main>
      <footer className="p-6 text-center text-gray-500">nextjs-wsl</footer>
    </div>
  );
}
```

#### 一覧（`app/articles/page.tsx`）

```tsx
import Link from "next/link";

import { articles } from "@/lib/articles";

export const metadata = {
  title: "記事一覧",
};

export default function ArticlesIndexPage() {
  return (
    <>
      <h1 className="mb-4 text-2xl font-bold">記事一覧</h1>
      {articles.length === 0 ? (
        <p>記事なし</p>
      ) : (
        <ul className="list-disc pl-6">
          {articles.map((article) => (
            <li key={article.id}>
              <Link href={`/articles/${article.id}`} className="text-blue-600 underline">
                {article.title}
              </Link>
            </li>
          ))}
        </ul>
      )}
    </>
  );
}
```

#### 詳細（`app/articles/[id]/page.tsx`）

```tsx
import Link from "next/link";
import { notFound } from "next/navigation";

import Card from "@/components/Card";
import { articles, findArticle } from "@/lib/articles";

export async function generateStaticParams() {
  return articles.map((article) => ({ id: String(article.id) }));
}

interface ArticlesShowPageProps {
  params: Promise<{
    id: string;
  }>;
}

export default async function ArticlesShowPage({ params }: ArticlesShowPageProps) {
  const { id } = await params;
  const article = findArticle(Number(id));

  if (!article) {
    notFound();
  }

  return (
    <>
      <Card title={article.title}>
        <p dangerouslySetInnerHTML={{ __html: article.body }} />
        <p>エスケープ表示: {article.body}</p>
      </Card>
      <p className="mt-4">
        <Link href="/articles" className="text-blue-600 underline">
          一覧へ戻る
        </Link>
      </p>
    </>
  );
}
```

#### Tailwind 設定（`postcss.config.mjs`）

```js
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default config;
```

#### つまずいた点・ポイント

- **Tailwind のスタイルが効かなかった**（ヘッダー背景なし・カード枠なし）。原因は `postcss.config.mjs` が無く、`npm run build` で `Unknown at rule: @theme` の警告が出ていたこと
- 対処: `npm install -D @tailwindcss/postcss` と、上記の `postcss.config.mjs` を作成（警告が消え、スタイルが適用された）
- `app/articles/layout.tsx` は `/articles` 以下の**全ページに自動で適用**される（ネストレイアウト）。`@extends` のような宣言は不要
- 部品のスロットは `children`
- 存在しない ID は `notFound()`
- `npm install` 時の `ERESOLVE` 警告は、eslint 10 と `eslint-config-next` 系プラグインの peer 依存の食い違い。インストールは成功しており、今回の件とは無関係

---

### Rust

#### ファイル構成

```
resources/views/
├── layouts/app.html        共通レイアウト
├── components.html         マクロ（部品）
└── articles/
    ├── index.html          一覧
    └── show.html           詳細
src/http/handlers/articles.rs   ハンドラ
```

#### レイアウト（`layouts/app.html`）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}{% endblock %} | {{ app_name }}</title>
    <style>
        body { font-family: sans-serif; margin: 0; color: #222; }
        header { background: #f74c00; padding: 12px 24px; }
        header a { color: #fff; font-weight: bold; text-decoration: none; }
        main { max-width: 720px; margin: 24px auto; padding: 0 16px; }
        footer { text-align: center; color: #888; padding: 24px; }
        .card { border: 1px solid #ddd; border-radius: 8px; padding: 16px; }
    </style>
</head>
<body>
    <header><a href="{{ route("articles::index") }}">Articles</a></header>
    <main>
        {% block content %}{% endblock %}
    </main>
    <footer>rust-wsl</footer>
</body>
</html>
```

#### マクロ（`components.html`）

```html
{% macro card(title) %}
    <section class="card">
        <h2>{{ title }}</h2>
        <div>{{ caller() }}</div>
    </section>
{% endmacro %}
```

#### 一覧（`articles/index.html`）

```html
{% extends "layouts.app" %}

{% block title %}記事一覧{% endblock %}

{% block content %}
    <h1>記事一覧</h1>

    <ul>
        {% for article in articles %}
            <li>
                <a href="{{ route("articles::show", article) }}">{{ article.title }}</a>
            </li>
        {% else %}
            <li>記事なし</li>
        {% endfor %}
    </ul>
{% endblock %}
```

#### 詳細（`articles/show.html`）

```html
{% extends "layouts.app" %}
{% import "components" as ui %}

{% block title %}{{ article.title }}{% endblock %}

{% block content %}
    {% call ui.card(article.title) %}
        <p>{{ article.body|safe }}</p>
        <p>エスケープ表示: {{ article.body }}</p>
    {% endcall %}

    <p><a href="{{ route("articles::index") }}">一覧へ戻る</a></p>
{% endblock %}
```

#### ハンドラ（`src/http/handlers/articles.rs` 抜粋）

```rust
use laravel::prelude::*;
use laravel::view::View;
use serde::Serialize;

#[derive(Clone, Serialize)]
struct Article {
    id: i64,
    title: &'static str,
    body: &'static str,
}

pub async fn index() -> View {
    view("articles.index", data! { articles => articles() })
}

pub async fn show(Params(id): Params<i64>) -> laravel::Result<View> {
    let found = articles().into_iter().find(|article| article.id == id);

    laravel::abort_if(found.is_none(), 404)?;

    Ok(view("articles.show", data! { article => found }))
}
```

（`articles()` は記事 3 件を返す関数。全文は rust-wsl の README を参照）

#### つまずいた点・ポイント

- テンプレート構文は **Jinja**。`{{ }}` は自動エスケープ、エスケープ解除は `|safe` フィルタ
- ビューのパスはドット記法（`layouts/app.html` → `layouts.app`）
- `route()` に渡すのは**ルート名ではなくハンドラパス**（`articles::show`）。`route:list` の Handler 列と同じ
- テンプレートは文字列なので **Rust のコンパイルでは検査されない**。`cargo build` が通っても、起動して確認が必要（ハンドラ名を変えるとテンプレートが壊れる）
- 部品のスロットは、マクロの中の `caller()` と、呼び出し側の `{% call %}`

---

### Go

#### ファイル構成

```
resources/views/
├── layouts/app.html          共通レイアウト
├── components/card.html      部品
└── articles/
    ├── index.html            一覧
    └── show.html             詳細
handlers/articles/articles.go ハンドラ
```

> **ヒント：ビューの登録は不要**
>
> `resources/resources.go` が `//go:embed views` で `views` 以下を丸ごと埋め込むため、ビューは**ファイルを置くだけ**で使える（登録不要）。

#### レイアウト（`layouts/app.html`）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    {{block "head" .}}{{head}}{{end}}
    <style>
        body { font-family: sans-serif; margin: 0; color: #222; }
        header { background: #00add8; padding: 12px 24px; }
        header a { color: #fff; font-weight: bold; text-decoration: none; }
        main { max-width: 720px; margin: 24px auto; padding: 0 16px; }
        footer { text-align: center; color: #888; padding: 24px; }
        .card { border: 1px solid #ddd; border-radius: 8px; padding: 16px; }
    </style>
</head>
<body>
    <header><a href="{{route "articles.index"}}">Articles</a></header>
    <main>
        {{block "content" .}}{{end}}
    </main>
    <footer>go-wsl</footer>
</body>
</html>
```

#### 部品（`components/card.html`）

```html
<section class="card">
    <h2>{{.Title}}</h2>
    <div>{{.Content}}</div>
</section>
```

#### 一覧（`articles/index.html`）

```html
{{template "layouts.app" .}}

{{define "head"}}{{head "記事一覧"}}{{end}}

{{define "content"}}
    <h1>記事一覧</h1>

    <ul>
        {{range .Articles}}
            <li>
                <a href="{{route "articles.show" "article" .ID}}">{{.Title}}</a>
            </li>
        {{else}}
            <li>記事なし</li>
        {{end}}
    </ul>
{{end}}
```

#### 詳細（`articles/show.html`）

```html
{{template "layouts.app" .}}

{{define "head"}}{{head .Article.Title}}{{end}}

{{define "content"}}
    {{template "components.card" (dict "Title" .Article.Title "Content" (render "card_body" .))}}

    <p><a href="{{route "articles.index"}}">一覧へ戻る</a></p>
{{end}}

{{define "card_body"}}
    <p>{{.Article.Body}}</p>
    <p>エスケープ表示: {{printf "%s" .Article.Body}}</p>
{{end}}
```

#### ハンドラ（`handlers/articles/articles.go` 抜粋）

```go
type Article struct {
    ID    int
    Title string
    Body  template.HTML
}

type IndexPage struct {
    Articles []Article
}

type ShowPage struct {
    Article Article
}

func Index(r *web.Request) *web.Response {
    return web.View("articles.index", IndexPage{Articles: articleList()})
}

func Show(r *web.Request) *web.Response {
    id, err := strconv.Atoi(r.PathValue("article"))
    if err != nil {
        return web.Abort(http.StatusNotFound)
    }

    for _, article := range articleList() {
        if article.ID == id {
            return web.View("articles.show", ShowPage{Article: article})
        }
    }

    return web.Abort(http.StatusNotFound)
}
```

（`articleList()` は記事 3 件を返す関数。全文は go-wsl の README を参照）

#### つまずいた点・ポイント

- テンプレートは Go 標準の `html/template`。値は**出力位置（HTML・属性・URL）に応じて自動エスケープ**される
- ビューに渡せる値は 1 つ（`.`）。複数渡すときは構造体にまとめ、ビューから読めるのは**大文字始まり**のフィールドだけ
- エスケープ解除は、`Body` の型を `template.HTML` にして渡す。「エスケープ表示」は `printf "%s"` で通常の文字列に戻して比較した
- 部品に中身を渡すには、中身を `define` でブロックにして `render` で HTML 化し、`dict` で渡す
- `route` は**ルート名**（`articles.show`）で指定し、パラメータは名前と値のペアで渡す（Rust 版はハンドラのパス指定）
- `go build` が通ってもテンプレートは検査されない。起動して確認が必要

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

### Next.js + Go

#### やったこと

- このモジュールでは **Go（`route.go`）は使っていない**。画面は Next.js の節と同じ TypeScript（React）で、ファイル構成もコードも同じ（`lib/articles.ts`、`components/Card.tsx`、`app/articles/layout.tsx`、`app/articles/page.tsx`、`app/articles/[id]/page.tsx`）
- 違いは、フッターの文字列が `nextjs-go-wsl` なことと、Tailwind の設定（`postcss.config.mjs`）がモジュール1で済んでいて、スタイルが最初から効いたこと
- 記事データは `lib/articles.ts` の配列（3件）。モジュール2の Go の API（`/api/articles`）とは**つながっていない**
- 型チェック（`pnpm exec tsc --noEmit`）とビルド（`pnpm run build`）が成功。`curl` で `/articles`（200）、`/articles/1`（200）、`/articles/99`（404）を確認

#### つまずいた点・ポイント

- 特になし。`pnpm run build` で `✓ goRoutes` の実験的機能の警告が出るが、エラーではない
- モジュール2の `app/api/articles/` が未追跡のままだったので、モジュール3のコミットの前に、別コミット（`00c7d92`）に分けて入れた
- 詳細ページの `dangerouslySetInnerHTML` は固定データなので安全。ユーザー入力を保存するようになったモジュール5で、通常の出力（自動エスケープ）に変えた
- モジュール5で、一覧と詳細は Go の API を `fetch` する形に変わり、`connection()` と `Suspense` で動的に取得する。`generateStaticParams` は外した
- バージョン：Next.js 16.5.0 / React 19.3.1 / Tailwind CSS 4.3.3 / `@tailwindcss/postcss` ^4.3.5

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

|項目|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|検証の記述場所|FormRequest の `rules()`|モデルの `validates`|フォームクラスのフィールド定義（`forms.Form`）|Server Action + zod スキーマ（自作）|`#[laravel::input]` 構造体 + `#[validate(...)]`|入力構造体 + `Rules()`（`validation.For`）|フォームクラスのフィールドにアノテーション|`route.go` の `validateArticle` 関数（Go、自作）|
|必須|`'required'`|`presence: true`|`CharField` の既定（`required=True`）|`z.string().trim().min(1, ...)`|`required`|`rule.Required`|`@NotBlank`|`strings.TrimSpace(...) == ""`|
|最大100文字|`'max:100'`|`length: { maximum: 100 }`|`CharField(max_length=100)`|`.max(100, ...)`|`max_length(100)`|`rule.Max(100)`|`@Size(max = 100)`|`utf8.RuneCountInString(title) > 100`|
|検証の呼び出し|アクション引数の型で自動（`StoreArticleRequest $request`）|`save` / `valid?`|`form.is_valid()`|`safeParse`（`formData.get` で取り出して渡す）|引数の型で自動（`Valid<StoreArticle>`）|`r.Validate[StoreArticle]()`|引数の `@Valid` + `BindingResult`|`POST` ハンドラの中で自分で呼ぶ|
|許可する属性の制限|モデルの `$fillable`|Strong Parameters（`permit`）|フォームに定義したフィールドのみ|スキーマに定義（`formData.get` で明示）|入力構造体のフィールド|専用の入力構造体（モデルに直接 `Validate` しない）|フォームクラスのフィールド|入力構造体 `articleInput` のフィールド|
|認可|`authorize()`（初期値 `false` → `true` に）|Pundit / CanCanCan（標準なし）|デコレータ（`@login_required` など）|Server Action 内で自前|`#[validate(anyone)]` など（無いとコンパイルエラー）|フォーム側の宣言なし（ルートのミドルウェア / ポリシー）|Spring Security（`@PreAuthorize` など）|なし（今回は未実装）|
|検証失敗時の応答|302 リダイレクト＋セッション|`render :new`（422）|`render(..., status=422)`|`{ errors, values }` を返して再描画（遷移なし）|302 でフォームへ（ハンドラは呼ばれない）|`web.Fail(err)` が 302|`hasErrors()` で同じビューを返す（200）|422 と `{"errors":{...}}`（JSON）。画面が受け取って再描画|
|入力値の復元|`old('title')` を明示|`form_with` が自動|`{{ form.title }}` が自動|`defaultValue={state.values.title}`|`old("title", "")`|`old "title" ""`|`th:field` が自動|`useState`（Client Component）|
|項目ごとのエラー|`@error('title')`|`errors.full_messages_for(:title)`|`form.title.errors`|`state.errors.title`|`error("title")`|`error "title"`|`th:errors="*{title}"`|`errors.title`（`useState` のエラー）|
|エラー一覧|`$errors->all()`|`errors.full_messages`|`form.errors.items`|`Object.values(state.errors).flat()`|`errors` マップ|`errors`（`.Messages` を range）|`#fields.allErrors()`|`Object.values(errors).flat()`|
|日本語化|`lang/ja/validation.php` + `APP_LOCALE=ja`|`config/locales/ja.yml` + `default_locale = :ja`|`LANGUAGE_CODE = 'ja'`（同梱の翻訳）|スキーマに直接書く|ルールに `.message("...")` を直書き|ルールに `.Message("...")` を直書き|`messages_ja.properties` + `spring.web.locale=ja`|Go のコードにメッセージを直書き|

### 4-2. 検証失敗時の流れ（4系統）

- **リダイレクト系（Laravel / Rust / Go）**: 検証NGなら `store` の中身は走らず、302 でフォームへ戻る。エラーと入力値はセッション経由で渡るので、テンプレートで `old()` / `error()` を呼ぶ
- **再描画系（Rails / Django / Spring Boot）**: 同じテンプレートをその場で描き直す。エラーと入力値はフォームオブジェクト（モデル・`form`・`BindingResult`）が抱えているので、入力値は自動で残る。ステータスは Rails・Django が 422、Spring Boot が 200
- **状態を返す系（Next.js）**: Server Action の戻り値 `{ errors, values }` を `useActionState` が受け取り、コンポーネントが再レンダリングされる。ページ遷移はない
- **JSON を返す系（Next.js + Go）**: 検証は Go の `POST` ハンドラが行い、失敗すると 422 と `{"errors":{...}}` の JSON を返す。画面（Client Component）が `fetch` で受け取り、`useState` に入れて再描画する。ページ遷移はなく、検証ルールは画面側に持たない

### 4-3. 動作確認

|ケース|期待する結果|
|---|---|
|空送信|title・body のエラー2件|
|title 101文字|title のエラー1件。入力した title と body がフォームに残る|
|title 100文字ちょうど|保存成功（上限は含む）|
|正常値|保存成功|

- Rust・Go・Spring Boot は、日本語100文字（通る）と101文字（弾かれる）も確認し、バイトではなく文字で数えられていた。Rust・Go はこの4パターンを feature test として残した
- Next.js + Go は、`curl` で6ケース（空送信 422、101文字 422、100文字 201、通常値 201、日本語100文字 201、日本語101文字 422）を確認し、バイトではなく文字で数えられていた。テストコードは書いていない。ブラウザでは、通常の入力で「記事を保存しました」まで確認した（空送信と101文字の表示は `curl` と実装で確認）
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

### Next.js

#### スキーマと Server Action（`app/articles/new/actions.ts`）

```ts
"use server";

import { z } from "zod";

export interface ArticleFormState {
  errors: {
    title?: string[];
    body?: string[];
  };
  // エラー時にフォームへ戻す入力値
  values: {
    title: string;
    body: string;
  };
  saved: boolean;
}

const articleSchema = z.object({
  title: z
    .string({ error: "タイトルは必須です" })
    .trim()
    .min(1, { error: "タイトルは必須です" })
    .max(100, { error: "タイトルは100文字以内で入力してください" }),
  body: z
    .string({ error: "本文は必須です" })
    .trim()
    .min(1, { error: "本文は必須です" }),
});

export async function createArticle(
  _prevState: ArticleFormState,
  formData: FormData,
): Promise<ArticleFormState> {
  const values = {
    title: String(formData.get("title") ?? ""),
    body: String(formData.get("body") ?? ""),
  };

  const result = articleSchema.safeParse(values);

  if (!result.success) {
    return {
      errors: result.error.flatten().fieldErrors,
      values,
      saved: false,
    };
  }

  // 保存処理はまだ無いので、これまでどおりのレスポンスを返す
  return { errors: {}, values: result.data, saved: true };
}
```

#### フォーム（`app/articles/new/ArticleForm.tsx`、Client Component）

```tsx
"use client";

import { useActionState } from "react";

import { createArticle, type ArticleFormState } from "./actions";

const initialState: ArticleFormState = {
  errors: {},
  values: { title: "", body: "" },
  saved: false,
};

export default function ArticleForm() {
  const [state, formAction, pending] = useActionState(createArticle, initialState);

  const errors = Object.values(state.errors).flat();

  if (state.saved) {
    return <p>記事を保存しました</p>;
  }

  return (
    <>
      {errors.length > 0 && (
        <div className="mb-4 rounded-lg border border-red-600 bg-red-50 p-4 text-red-700">
          <p>{errors.length} 件のエラーがあります。</p>
          <ul className="mt-2 list-disc pl-5">
            {errors.map((error) => (
              <li key={error}>{error}</li>
            ))}
          </ul>
        </div>
      )}

      {/* noValidate: ブラウザの検証を止めて、Server Action の検証結果を表示する */}
      <form action={formAction} noValidate>
        <div className="mb-4">
          <label htmlFor="title" className="mb-1 block font-bold">タイトル</label>
          <input
            type="text"
            id="title"
            name="title"
            defaultValue={state.values.title}
            aria-invalid={state.errors.title ? true : undefined}
            className="w-full rounded border px-2 py-1"
          />
          {state.errors.title?.map((error) => (
            <p key={error} className="mt-1 text-sm text-red-700">{error}</p>
          ))}
        </div>

        <div className="mb-4">
          <label htmlFor="body" className="mb-1 block font-bold">本文</label>
          <textarea
            id="body"
            name="body"
            rows={6}
            defaultValue={state.values.body}
            aria-invalid={state.errors.body ? true : undefined}
            className="w-full rounded border px-2 py-1"
          />
          {state.errors.body?.map((error) => (
            <p key={error} className="mt-1 text-sm text-red-700">{error}</p>
          ))}
        </div>

        <button type="submit" disabled={pending} className="rounded bg-black px-4 py-2 text-white disabled:opacity-50">
          {pending ? "保存中..." : "保存する"}
        </button>
      </form>
    </>
  );
}
```

`page.tsx` はこのフォームを置くだけの Server Component。

#### つまずいた点・ポイント

- Next.js にはフレームワーク標準のバリデーションが無い。zod を足し、`formData.get` → `safeParse` の橋渡しも、値の復元（`defaultValue`）も自分で書く
- `'use server'` のファイルからは非同期関数しかエクスポートできない。スキーマや初期状態の値は同じファイルに置けず、クライアント側（`ArticleForm.tsx`）か別ファイルに置く。違反するとビルドが落ちる
- zod v4 ではメッセージの指定が `{ message: "..." }` から `{ error: "..." }` に変わった。v3 の記事をそのまま写すと型エラーになる
- `required` 属性を付けるとブラウザが送信を止めて Server Action が呼ばれない。`noValidate` を付けて、サーバー側の結果だけを見る
- `useActionState` を使うと Server Action の第1引数に `prevState` が増える。`(prevState, formData)` の順にする
- 入力値の保持は `defaultValue`。制御コンポーネント（`value` + `onChange`）にすると、結果を受け取るたびに state の同期が必要になって複雑になる
- `z.string().trim()` を `min(1)` より前に置くと、空白だけの入力も必須エラーにできる
- Server Action は誰でも POST できるエンドポイント。認証・認可・入力検証をアクションの中で必ず行う
- `next dev` は npm 経由のラッパーと `next-server` の2プロセス構成なので、停止は `ss -ltnp` で実際のリスナー PID を確認して `kill` する

### Rust

#### ルール（`src/http/handlers/articles.rs`）

```rust
#[laravel::input]
#[validate(anyone)]
pub struct StoreArticle {
    #[validate(
        required.message("タイトルは必須です"),
        max_length(100).message("タイトルは100文字以内で入力してください"),
        label = "タイトル",
    )]
    pub title: String,
    #[validate(
        required.message("本文は必須です"),
        label = "本文",
    )]
    pub body: String,
}

pub async fn create() -> View {
    view("articles.create", data!())
}

pub async fn store(Valid(_form): Valid<StoreArticle>) -> &'static str {
    "記事を保存しました"
}
```

#### フォーム（`resources/views/articles/create.html`）

```html
{% extends "layouts.app" %}

{% block title %}記事作成{% endblock %}

{% block content %}
    <h1>記事作成</h1>

    {% if errors %}
        <div class="alert-error">
            <p>入力内容に {{ errors|length }} 件のエラーがあります。</p>
            <ul>
                {% for field, messages in errors|items %}
                    {% for message in messages %}
                        <li>{{ message }}</li>
                    {% endfor %}
                {% endfor %}
            </ul>
        </div>
    {% endif %}

    <form method="POST" action="{{ route("articles::store") }}">
        {{ csrf_field() }}

        <div class="field">
            <label for="title">タイトル</label>
            <input type="text" id="title" name="title" value="{{ old("title", "") }}" class="{{ "is-invalid" if error("title") }}">
            {% if error("title") %}
                <p class="error-message">{{ error("title") }}</p>
            {% endif %}
        </div>

        <div class="field">
            <label for="body">本文</label>
            <textarea id="body" name="body" rows="6" class="{{ "is-invalid" if error("body") }}">{{ old("body", "") }}</textarea>
            {% if error("body") %}
                <p class="error-message">{{ error("body") }}</p>
            {% endif %}
        </div>

        <button type="submit">保存する</button>
    </form>
{% endblock %}
```

#### つまずいた点・ポイント

- フレームワークに FormRequest 相当（`Valid<T>` + `#[validate(...)]`）があるので、自作せずそれを使った
- `#[validate(...)]` を付けた構造体には、誰が送れるかの指定（`anyone` / `authenticated` / `authorize` 関数）が必須。無いとコンパイルエラー。PHP 版の `authorize()` に当たる
- ルール引数は `max:100` ではなく `max_length(100)`。型ルール（`string` など）は Rust のフィールド型が担うので書かない
- `max_length` は文字数で数え、上限を含む。日本語100文字はOK、101文字はNG
- 検証NGのときはハンドラが一切呼ばれない。エラーと入力値はセッション経由でフォームページに渡る
- 言語ファイルによる一括翻訳の仕組みはドキュメントに見当たらない。日本語化はルールの `.message("...")` に直接書く
- feature test では `.from("/articles/create")` で Referer を渡すと、`assert_redirect_back_with_errors` と `assert_session_has_input` で挙動を確認できる。`.form([...])` に渡す値は `&str` と `String` を混ぜると型エラーになる
- `cargo run -- serve` はフォアグラウンドで動く。検証用にはビルド済みバイナリをバックグラウンドで動かすと楽

### Go

#### ルールとハンドラ（`handlers/articles/articles.go`）

```go
type StoreArticle struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StoreArticle) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title,
			rule.Required.Message("タイトルは必須です"),
			rule.Max(100).Message("タイトルは100文字以内で入力してください"),
		).Label("タイトル"),
		rule.Field(&f.Body,
			rule.Required.Message("本文は必須です"),
		).Label("本文"),
	)
}

type CreatePage struct{}

func Create(r *web.Request) *web.Response {
	return web.View("articles.create", CreatePage{})
}

func Store(r *web.Request) *web.Response {
	if _, err := r.Validate[StoreArticle](); err != nil {
		return web.Fail(err)
	}

	return web.Text("articles.store")
}
```

#### フォーム（`resources/views/articles/create.html`）

```html
{{template "layouts.app" .}}

{{define "head"}}{{head "記事作成"}}{{end}}

{{define "content"}}
    <h1>記事作成</h1>

    {{with errors}}
        <div class="alert-error">
            <p>入力内容に {{len .}} 件のエラーがあります。</p>
            <ul>
                {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
            </ul>
        </div>
    {{end}}

    <form method="POST" action="{{route "articles.store"}}">
        {{csrfField}}

        <div class="field">
            <label for="title">タイトル</label>
            <input type="text" id="title" name="title" value="{{old "title" ""}}" class="{{if error "title"}}is-invalid{{end}}">
            {{with error "title"}}<p class="error-message">{{.}}</p>{{end}}
        </div>

        <div class="field">
            <label for="body">本文</label>
            <textarea id="body" name="body" rows="6" class="{{if error "body"}}is-invalid{{end}}">{{old "body" ""}}</textarea>
            {{with error "body"}}<p class="error-message">{{.}}</p>{{end}}
        </div>

        <button type="submit">保存する</button>
    </form>

    <p><a href="{{route "articles.index"}}">一覧へ戻る</a></p>
{{end}}
```

#### つまずいた点・ポイント

- フレームワークに FormRequest 相当（`r.Validate[T]()` + `validation.For` + `rule`）があるので、自作せずそれを使った
- ルールはポインタレシーバの `Rules()` で宣言する。`rule.Field(&f.Title, ...)` と書くので、フィールド名のタイポはコンパイルエラーになる
- `rule.Max` は `utf8.RuneCountInString` で数える。バイトではなく文字で、日本語100文字はOK、101文字はNG。上限は含む
- モデル構造体に直接 `r.Validate` せず、専用の入力構造体を定義して、許可したフィールドだけをモデルへコピーする（マスアサインメント対策）
- メッセージも項目名も既定は英語。ルールごとに `.Message(...)` を付ける。言語ファイルによる一括翻訳の仕組みはドキュメントに見当たらない
- `.Label("タイトル")` を付けないと `:attribute` が英語の項目名のままになる
- テンプレートの `error` は「その項目の最初のエラー」を文字列で返し、無ければ空。`errors` はフォーム構造体の宣言順に並ぶ
- 検証NGのときは 302、成功時は 200（`web.Text`）。テストで成功時に `AssertRedirectBackWithoutErrors` を使うと失敗する。成功時は `AssertOK()` で確認する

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

### Next.js + Go

#### やったこと

- 検証は **Go（`route.go`）**、画面は **TypeScript の Client Component**。画面側には検証ルールを持たない
- `app/api/articles/route.go` の `POST` に `validateArticle` 関数を追加（`title` は必須・空白だけも不可・最大100文字、`body` は必須・空白だけも不可）。失敗時は `422` と `{"errors":{"title":[...],"body":[...]}}`（日本語メッセージ）。通ったら前後の空白を削って保存し、`201`
- `app/articles/new/ArticleForm.tsx`（`useState` で入力値とエラー、`fetch` で送信、`noValidate`）と `page.tsx` を作成。`app/articles/page.tsx` に「記事を作成する」リンクを追加
- 保存は、メモリ上のスライスへの追加のまま

#### Go の検証と `POST`（`app/api/articles/route.go`）

```go
package route

import (
	"encoding/json"
	"net/http"
	"strconv"
	"strings"
	"sync"
	"unicode/utf8"
)

type Article struct {
	ID    string `json:"id"`
	Title string `json:"title"`
	Body  string `json:"body"`
}

type articleInput struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

type validationErrors map[string][]string

var (
	articlesMu sync.Mutex
	nextID     = 3
	articles   = []Article{
		{ID: "1", Title: "First Article", Body: "Hello from Go route handler"},
		{ID: "2", Title: "Second Article", Body: "Routing module practice"},
	}
)

func writeJSON(w http.ResponseWriter, status int, payload any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	_ = json.NewEncoder(w).Encode(payload)
}

// validateArticle checks the input and returns messages per field.
// Length is counted in characters (runes), not bytes.
func validateArticle(input articleInput) validationErrors {
	errs := validationErrors{}

	title := strings.TrimSpace(input.Title)
	if title == "" {
		errs["title"] = append(errs["title"], "タイトルは必須です")
	} else if utf8.RuneCountInString(title) > 100 {
		errs["title"] = append(errs["title"], "タイトルは100文字以内で入力してください")
	}

	if strings.TrimSpace(input.Body) == "" {
		errs["body"] = append(errs["body"], "本文は必須です")
	}

	return errs
}

func GET(w http.ResponseWriter, r *http.Request) {
	articlesMu.Lock()
	snapshot := make([]Article, len(articles))
	copy(snapshot, articles)
	articlesMu.Unlock()

	writeJSON(w, http.StatusOK, snapshot)
}

func POST(w http.ResponseWriter, r *http.Request) {
	var input articleInput
	if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
		writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid JSON body"})
		return
	}

	if errs := validateArticle(input); len(errs) > 0 {
		writeJSON(w, http.StatusUnprocessableEntity, map[string]any{"errors": errs})
		return
	}

	articlesMu.Lock()
	id := strconv.Itoa(nextID)
	nextID++
	created := Article{
		ID:    id,
		Title: strings.TrimSpace(input.Title),
		Body:  strings.TrimSpace(input.Body),
	}
	articles = append(articles, created)
	articlesMu.Unlock()

	writeJSON(w, http.StatusCreated, created)
}
```

#### フォーム（`app/articles/new/ArticleForm.tsx`）

```tsx
"use client";

import { useState, type FormEvent } from "react";

type FieldErrors = {
  title?: string[];
  body?: string[];
};

export default function ArticleForm() {
  const [values, setValues] = useState({ title: "", body: "" });
  const [errors, setErrors] = useState<FieldErrors>({});
  const [pending, setPending] = useState(false);
  const [saved, setSaved] = useState(false);
  const [failure, setFailure] = useState("");

  const errorList = Object.values(errors).flat();

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setPending(true);
    setFailure("");

    try {
      const response = await fetch("/api/articles", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(values),
      });

      if (response.status === 422) {
        const data = (await response.json()) as { errors: FieldErrors };
        setErrors(data.errors);
        return;
      }

      if (!response.ok) {
        setFailure("保存に失敗しました");
        return;
      }

      setErrors({});
      setSaved(true);
    } catch {
      setFailure("通信に失敗しました");
    } finally {
      setPending(false);
    }
  }

  if (saved) {
    return <p>記事を保存しました</p>;
  }

  return (
    <>
      {errorList.length > 0 && (
        <div className="mb-4 rounded-lg border border-red-600 bg-red-50 p-4 text-red-700">
          <p>入力内容に {errorList.length} 件のエラーがあります。</p>
          <ul className="mt-2 list-disc pl-5">
            {errorList.map((error) => (
              <li key={error}>{error}</li>
            ))}
          </ul>
        </div>
      )}

      {failure && <p className="mb-4 text-red-700">{failure}</p>}

      {/* noValidate: ブラウザの検証を止めて、Go 側の検証結果を表示する */}
      <form onSubmit={handleSubmit} noValidate>
        <div className="mb-4">
          <label htmlFor="title" className="mb-1 block font-bold">
            タイトル
          </label>
          <input
            type="text"
            id="title"
            name="title"
            value={values.title}
            onChange={(event) => setValues({ ...values, title: event.target.value })}
            aria-invalid={errors.title ? true : undefined}
            className="w-full rounded border px-2 py-1"
          />
          {errors.title?.map((error) => (
            <p key={error} className="mt-1 text-sm text-red-700">
              {error}
            </p>
          ))}
        </div>

        <div className="mb-4">
          <label htmlFor="body" className="mb-1 block font-bold">
            本文
          </label>
          <textarea
            id="body"
            name="body"
            rows={6}
            value={values.body}
            onChange={(event) => setValues({ ...values, body: event.target.value })}
            aria-invalid={errors.body ? true : undefined}
            className="w-full rounded border px-2 py-1"
          />
          {errors.body?.map((error) => (
            <p key={error} className="mt-1 text-sm text-red-700">
              {error}
            </p>
          ))}
        </div>

        <button
          type="submit"
          disabled={pending}
          className="rounded bg-black px-4 py-2 text-white disabled:opacity-50"
        >
          {pending ? "保存中..." : "保存する"}
        </button>
      </form>
    </>
  );
}
```

#### つまずいた点・ポイント

- 文字数は `utf8.RuneCountInString` で数える。Go の `len()` はバイト数なので、日本語100文字が300と数えられてしまう
- Go の `map` を JSON にすると、キーは名前順に並ぶ（`422` では `body` が `title` より先に出る）。画面は項目名で引くので影響しない
- 「入力値を残したまま、エラーを表示する」仕組みは自前（`useState`）。`required` 属性を使うと、ブラウザの検証が先に動くので、`noValidate` を付ける
- 不正な JSON は、`422` ではなく `400` と `{"error":"invalid JSON body"}`
- 保存はメモリ上なので、開発サーバーを再起動すると消える。この時点では、画面の一覧（`lib/articles.ts`）とも、`[id]/route.go` の記事データともつながっていない（モジュール5で解消）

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

|項目|Laravel|Rails|Django|Next.js|Rust|Go|Spring Boot|Next.js+Go|
|---|---|---|---|---|---|---|---|---|
|モデルとテーブル|`make:model` + マイグレーション|列追加のマイグレーション（テーブルは既存）|`models.Model` + `makemigrations`|`schema.prisma` + `prisma migrate dev`（Prisma を別途導入）|`#[model]` + マイグレーション|素の構造体 + マイグレーション|`@Entity` + `ddl-auto`（JPA が作る）|素の構造体（`articlestore.Article`）+ 起動時の `CREATE TABLE IF NOT EXISTS`（SQLite、`modernc.org/sqlite`）|
|クエリの書き方|`Article::where(...)`|`Article.where(...)`|`Article.objects.filter(...)`|`prisma.article.findMany({ where })`|`Article::query().filter(...)`|`db.Table("articles").Where(...)`|リポジトリのメソッド（`findBy...`）|`database/sql` に SQL を直接書く（`Query` / `QueryRow` / `Exec`）|
|公開済みスコープ|`scopePublished()`|`scope :published`|`QuerySet.published()` + `as_manager()`|Prisma クライアント拡張の `article.published()`|`Article::published(now)`（関数）|`models.Published(now)`（関数）|リポジトリの派生クエリ|`List(now, onlyPublished)` / `Find(id, now, onlyPublished)`（`WHERE published_at IS NOT NULL AND published_at <= ?`）|
|現在時刻の渡し方|スコープ内で `now()`|`Time.current`（テストは `travel_to`）|`timezone.now()`（テストで固定）|`new Date()`|引数 `now`|引数 `now`|引数 `now`（コントローラは `Clock`）|引数 `now`（ハンドラは `time.Now().UTC()`）|
|許可する属性（マスアサインメント）|モデルの `$fillable`|コントローラの `permit`|フォームの `Meta.fields`|zod スキーマ|`#[laravel::input(fills = Article)]`|入力構造体 + 値を自分で組み立てる|フォームクラス（DTO）のフィールド|入力構造体 `Input`（`title` / `body` / `published_at`）。他のキーは無視される|
|保護が無い書き方|`Article::create($request->all())`|`Article.new(params)`（例外になる）|`Article.objects.create(**kwargs)`|`prisma.article.create({ data: リクエスト全体 })`|リクエストを DB 用の構造体へそのまま渡す|`db.Values` にリクエストの値をそのまま渡す|`@ModelAttribute Article article`（エンティティを直接受ける）|リクエストの JSON を `Article` 構造体にそのまま `Decode` する（`id` や `created_at` が入る）|
|更新で `published_at` が送られないとき|`validated()` にキーが無ければ保持|`permit` にキーが無ければ保持|`ModelForm` が `None` で上書きするので、ビューで元の値を戻す|`formData.get` が `null` なら保持|`Sometimes<T>` で保持|`validation.Sometimes[T]` で保持|空・未送信は元の値を保持（画面から未公開に戻せない）|`json.RawMessage` で「省略」と `null` を区別。省略なら保持、`null` なら未公開に戻す|
|`created_at` / `updated_at`|自動|自動|この課題のモデルには無い（`auto_now_add` で自動にできる）|`@default(now())` / `@updatedAt`|`timestamps()`|**自動ではない**（`Store` / `Update` で設定）|**自動ではない**（コントローラで設定）|**自動ではない**（`Create` / `Update` で設定。JSON では Unix 秒の整数）|
|`map` / `filter`|コレクションの `map` / `filter`|`map` / `select`|ビューで内包表記|JSX 内で `map` / `filter`|README 参照|React（`Index.tsx`）で `map` / `filter`|ビュー側ではなくコントローラで Stream の `map` / `filter`|React（`app/articles/page.tsx`）で `map` / `filter`|

### 5-2. 画面から作って初めて分かる不具合（日時まわり）

テストはすべて通っていたのに、ブラウザで試して初めて分かった不具合が、Go と Spring Boot の作業で見つかった。ORM が自動で入れてくれるものは、自分で書く系統（Go・Spring Boot）では抜けやすい。Next.js + Go は、`Create` / `Update` の中で日時を設定する作りにし、テストでも確認したので、この不具合は出なかった。

- **`created_at` / `updated_at` が `NULL` のまま**（Go）：`Store` が設定しておらず、画面から作った記事の詳細が 404 になった。テストは、データを作るときに日時を手で入れていたので気づけなかった。Spring Boot は最初からコントローラで `Clock` から設定し、`nullable = false` にした。Next.js + Go は、最初から `Create` / `Update` の中で設定し、テストで `NULL` でないことを確認した
- **`datetime-local` の値にタイムゾーンが無い**：ブラウザは `2026-12-06T09:22` のように、タイムゾーンも秒も無い値を送る。Laravel・Rails は日時の型が自動で解釈する。Django は `DateTimeInput(format="%Y-%m-%dT%H:%M")`、Spring Boot は `@DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm")` を指定する。Go は検証で「must be a valid date」になったため、`Create.tsx` / `Edit.tsx` で送る前に `toISOString()` で変換し、空なら項目ごと送らない形にした。Next.js + Go は、Go と同じく送る前に `toISOString()` で変換するが、空なら `null` を送る（未公開に戻せる）
- **編集画面の初期値**：サーバーの日時（`...Z` 付き）は、そのままでは `datetime-local` の欄に入らない。Go は `Edit.tsx` で、ブラウザのローカル時刻の `YYYY-MM-DDTHH:mm` に変換して欄に入れる。Spring Boot は `th:field` が `@DateTimeFormat` と同じ形式で自動で出す。Next.js + Go も `EditForm.tsx` の `toLocalInput` で、同じ形（`YYYY-MM-DDTHH:mm`）に変換して欄に入れる
- **更新で公開日時が消えないか**：編集フォームで公開日時の欄が空のまま送られると、`NULL` に戻る恐れがある。Django は `ModelForm` が上書きするためビューで戻し、Next.js・Rust・Go は「送られなかったら保持」にした。Spring Boot は空でも元の値を保持するので、画面から未公開に戻せない。Next.js + Go は、`json.RawMessage` で「省略」と `null` を区別し、省略なら保持、`null` なら未公開に戻す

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

- テスト件数：Laravel 16、Rails 24（既存分7を含む）、Django 23、Next.js 10（Vitest）、Rust 14（うち `tests/articles.rs` が12）、Go 16、Spring Boot 20、Next.js + Go 3（`go test`。`internal/articlestore` のテスト関数の数）
- Laravel・Rails・Django は、curl とテストで確認した。Next.js・Rust・Go・Spring Boot は、ブラウザで「作成 → 表示 → 編集 → 更新 → 全件一覧のバッジ」まで確認した。Next.js + Go は、`curl` でも作成・一覧・`?all=1`・更新・削除を確認し、ブラウザで下書き・公開・公開予定の作成、公開一覧、管理一覧のバッジ、編集・更新・削除まで確認した
- 現在時刻の固定は、Rails が `travel_to`、Django が `timezone.now()` の固定、Rust・Go・Spring Boot が引数 `now`（Spring Boot は加えて `Clock` の Bean を差し替え）。Next.js + Go も引数 `now`
- 確認後は、開発サーバーを止め、確認で作った記事が入った DB を元に戻す。Rust・Go は `database/database.sqlite` が追跡対象なので `git restore` で戻す。Next.js + Go は `data/app.db` が `.gitignore` の対象なので、削除して戻す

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

### Next.js

#### Prisma のスキーマとスコープ

```prisma
model Article {
  id           Int       @id @default(autoincrement())
  title        String
  body         String
  publishedAt  DateTime?  @map("published_at")
  createdAt    DateTime   @default(now()) @map("created_at")
  updatedAt    DateTime   @updatedAt @map("updated_at")

  @@index([publishedAt])
  @@map("articles")
}
```

```ts
// lib/prisma.ts（抜粋）：クライアント拡張で article.published() を作る
const prisma = basePrisma.$extends({
  model: {
    article: {
      async published() {
        return basePrisma.article.findMany({
          where: { publishedAt: { not: null, lte: new Date() } },
          orderBy: { publishedAt: "desc" },
        });
      },
    },
  },
});
```

#### マスアサインメント対策（zod スキーマ）

```ts
const articleSchema = z.object({
  title: z.string({ error: "タイトルは必須です" }).trim()
    .min(1, { error: "タイトルは必須です" })
    .max(100, { error: "タイトルは100文字以内で入力してください" }),
  body: z.string({ error: "本文は必須です" }).trim()
    .min(1, { error: "本文は必須です" }),
  publishedAt: z.string()
    .transform((val) => (val === "" ? null : new Date(val)))
    .optional(),
});
```

スキーマに無いキーは、`safeParse` の結果から消える。拒否されるのではなく、捨てられる。

#### つまずいた点・ポイント

- `prisma@latest` は v8 RC で、`@prisma/client@latest` は 7.10.1 だった。そろえないと `init` / `migrate` / `generate` が動かないので、`prisma@7.10.1` を指定した
- Prisma 7 では、`schema.prisma` の `datasource` に `url` を書けない。`prisma7.config.ts` で指定する
- `$extends` の拡張後の型は、Prisma が自動で作る。この `published()` は引数を取らず、内部で `new Date()` を使う
- 更新で `publishedAt` が送られなかったときは、`formData.get` が `null` かどうかで判定して、元の値を保持する。zod の `optional()` と `transform` で、空文字を `null` に変える
- テスト用の DB は、開発用と別の SQLite ファイル（`test.db`）にする
- `vitest.setup.ts` で `beforeAll` を import していないと、`npm run build` の型チェックで失敗する。`NODE_ENV` は読み取り専用で、Vitest が自動で `test` にするので、代入しない
- Vitest で `@/` を使うには、`vitest.config.ts` の `resolve.alias` に `"@": path.resolve(__dirname, ".")` が要る
- `next dev` は、`kill` だけでは `next-server` が残ることがある。`ss -ltnp` で確認して止める
- `npm run build` の結果で、`/articles` と `/articles/all` が `○ Static` になっていた。`npm start` では、記事を作っても一覧が古いままになる恐れがある（未検証。確認は `npm run dev`）

### Rust

#### マイグレーション・モデル・入力構造体

```rust
// database/migrations/2026_12_06_000000_create_articles_table.rs
tx.schema()
    .create("articles", |table| {
        table.id();
        table.string("title");
        table.text("body");
        table.timestamp("published_at").nullable().index();
        table.timestamps();
    })
    .await
```

```rust
// src/models/article.rs
#[model]
pub struct Article {
    pub id: i64,
    pub title: String,
    pub body: String,
    pub published_at: Option<Timestamp>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

impl Article {
    /// 公開済みスコープ。現在時刻を引数で受け取る
    pub fn published(now: Timestamp) -> laravel::db::Builder<Article> {
        Article::query()
            .filter(Article::published_at.is_not_null() & Article::published_at.le(now))
    }
}
```

```rust
// src/http/handlers/articles.rs（抜粋）
// fills = Article で、宣言した項目だけがモデルに渡る
#[laravel::input(fills = Article)]
#[validate(anyone)]
pub struct StoreArticle {
    #[validate(
        required.message("タイトルは必須です"),
        max_length(100).message("タイトルは100文字以内で入力してください"),
        label = "タイトル",
    )]
    pub title: String,
    #[validate(required.message("本文は必須です"), label = "本文")]
    pub body: String,
    pub published_at: Option<Timestamp>,
}
```

#### つまずいた点・ポイント

- `Article::query()` は `laravel::db::Builder<Article>` を返す。戻り値の型を `Query` と書くとコンパイルエラーになる
- `published_at` の比較は `le`（`<=`）。ちょうど現在時刻は含む
- `Timestamp` に `.timestamp()` は無い。現在時刻は `laravel::now().timestamp()` で得る
- DB に保存される日時の文字列は RFC 3339（`2026-12-06T12:00:00+00:00`）。テストの `assert_database_has` は、この形式で比べる
- `cargo fmt` は、`Builder` のメソッドチェーンの改行を元に戻すことがある
- `Sometimes<T>` は「送られた項目だけを更新し、送られなかった項目は保持する」ための型。`Option<T>` とは役割が違う
- 動作確認のあと、`database/database.sqlite` が変更扱いになる。`git restore` で戻す

### Go

#### モデル・スコープ・入力構造体

```go
// models/article.go
type Article struct {
	ID          int        `json:"id"`
	Title       string     `json:"title"`
	Body        string     `json:"body"`
	PublishedAt *time.Time `json:"published_at"`
	CreatedAt   time.Time  `json:"created_at"`
	UpdatedAt   time.Time  `json:"updated_at"`
}

// Published は公開済みスコープ。現在時刻を引数で受け取る
func Published(now time.Time) *db.Query {
	return db.Table("articles").
		WhereNotNull("published_at").
		Where("published_at", "<=", now)
}
```

```go
// handlers/articles/articles.go（抜粋）
// 入力構造体に持たせた項目だけを受け取る（$fillable などに当たる）
type StoreArticle struct {
	Title       string     `json:"title"`
	Body        string     `json:"body"`
	PublishedAt *time.Time `json:"published_at"`
}

// 更新では published_at が送られなかったとき、元の値を保持する
type UpdateArticle struct {
	Title       string                           `json:"title"`
	Body        string                           `json:"body"`
	PublishedAt validation.Sometimes[*time.Time] `json:"published_at"`
}

// 保存する値は自分で組み立てる。created_at / updated_at も忘れずに入れる
func articleValues(form *StoreArticle) db.Values {
	now := time.Now().UTC()
	return db.Values{
		"title":        form.Title,
		"body":         form.Body,
		"published_at": form.PublishedAt,
		"created_at":   now,
		"updated_at":   now,
	}
}
```

#### つまずいた点・ポイント

- `Published` はモデルのメソッドではなく、`*db.Query` を返す関数。`models.Published(now).OrderByDesc(...).GetInto(...)` のようにつなぐ
- 保護はフレームワークの機能ではなく、入力構造体と、値を自分で組み立てることで成り立つ。`db.Values` はただのマップなので、リクエストの値をそのまま渡すと保護が無くなる
- `Store` で `created_at` / `updated_at` を設定していなかったため、画面から作った記事が `NULL` になり、詳細が 404 になった。テストは日時を手で入れていたので、ブラウザで初めて分かった
- ブラウザの `datetime-local` の値（タイムゾーンなし）が、検証で「must be a valid date」になった。`Create.tsx` / `Edit.tsx` で、送る前に `toISOString()` へ変換し、空なら項目ごと送らない形にした
- 更新の `published_at` は3通り。送られなければ保持、日時なら更新、空なら `NULL`
- テストで `created_at` の混入を確認するときは、文字列ではなく `time.Time` の値で比べる。文字列だと形式が合わず、保存されていても通ってしまう
- モジュール4のハンドラを `web.Text` から `inertia.Render` に変えたので、モジュール4のテストも直した。成功時は `AssertRedirectToRoute` で確認する
- 長いコードを端末に貼ると崩れることがある。ファイルとして作って置くほうが確実
- `vp` はそのままではコマンドとして見つからない。`npm run check` で実行する
- `database/database.sqlite` は追跡対象。動作確認のあとは `git restore` で戻す。`*.sqlite-shm` / `*.sqlite-wal` / `nohup.out` は `.gitignore` に追加した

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

### Next.js + Go

#### Go のモデルとスコープ（`internal/articlestore/store.go`）

SQLite（`modernc.org/sqlite`）に保存し、共通の保存処理を `internal/articlestore` に切り出した。`app/api/articles/route.go` と `[id]/route.go` の両方が、これを import して使う。

```go
type Article struct {
	ID          int64      `json:"id"`
	Title       string     `json:"title"`
	Body        string     `json:"body"`
	PublishedAt *time.Time `json:"published_at"`
	CreatedAt   int64      `json:"created_at"`
	UpdatedAt   int64      `json:"updated_at"`
}

type Input struct {
	Title       string          `json:"title"`
	Body        string          `json:"body"`
	PublishedAt json.RawMessage `json:"published_at"`
}
```

公開済みだけを取り出すスコープは、SQL の条件で書く（`now` は引数。`<=` なので、現在時刻ちょうどは含み、1秒後は含まない）。

```go
const q = `
SELECT id, title, body, published_at, created_at, updated_at
FROM articles
WHERE published_at IS NOT NULL AND published_at <= ?
ORDER BY published_at DESC, id DESC`
rows, err = s.db.Query(q, now.UTC().Unix())
```

#### マスアサインメント対策と `published_at` の扱い

受け取るのは `Input`（`title` / `body` / `published_at`）だけ。JSON に `id` や `created_at` が混ざっても、`json.Decoder` が構造体に無いキーを捨てるので、保存されない。`published_at` は `json.RawMessage` で受け、「省略」と `null` を区別する。

```go
// ParsePublishedAtForUpdate returns:
// - changed=false: published_at omitted in JSON -> keep existing value
// - changed=true, val=nil: published_at explicitly null -> unpublish
// - changed=true, val!=nil: published_at set to parsed RFC3339 time
func ParsePublishedAtForUpdate(raw json.RawMessage) (val *time.Time, changed bool, err error) {
	trimmed := strings.TrimSpace(string(raw))
	if trimmed == "" {
		return nil, false, nil
	}
	if trimmed == "null" {
		return nil, true, nil
	}
	var str string
	if err := json.Unmarshal(raw, &str); err != nil {
		return nil, false, ErrInvalidPublished
	}
	t, err := parseRFC3339(str)
	if err != nil {
		return nil, false, ErrInvalidPublished
	}
	return &t, true, nil
}
```

更新で、省略なら現在値を保持し、`updated_at` が進むようにしている部分。

```go
	var pubUnix sql.NullInt64
	if hasPublished {
		if publishedAt != nil {
			pubUnix = sql.NullInt64{Int64: publishedAt.UTC().Unix(), Valid: true}
		}
	} else if current.PublishedAt != nil {
		pubUnix = sql.NullInt64{Int64: current.PublishedAt.UTC().Unix(), Valid: true}
	}

	updatedUnix := now.UTC().Unix()
	if updatedUnix <= current.UpdatedAt {
		updatedUnix = current.UpdatedAt + 1
	}
```

#### 画面（日時の変換）

```tsx
function toLocalInput(iso: string | null): string {
  if (!iso) return "";
  const d = new Date(iso);
  if (Number.isNaN(d.getTime())) return "";
  const p = (n: number) => String(n).padStart(2, "0");
  return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())}T${p(d.getHours())}:${p(d.getMinutes())}`;
}
function toIsoOrNull(v: string): string | null {
  const t = v.trim();
  if (!t) return null;
  const d = new Date(t);
  return Number.isNaN(d.getTime()) ? t : d.toISOString();
}
```

#### つまずいた点・ポイント

- 保存は SQLite。ORM は無く、`database/sql` に SQL を直接書く。`created_at` / `updated_at` は自動ではなく、`Create` / `Update` の中で設定する（JSON では Unix 秒の整数で返る）
- `route.go` のパッケージ（`package route`）はディレクトリごとに別なので、データを共有するには、別パッケージ（`nextjs-go-wsl/internal/articlestore`）に切り出して import する。これで、モジュール2・4の「記事データが別変数で共有されない」が解消した
- 画面の `lib/articles.ts` は、Go の API を `fetch` する関数に変わった。ベース URL は `API_BASE_URL`（未設定なら `http://localhost:3000`）。リクエストごとに取得するページは、`connection()` と `Suspense` で動的にする
- 公開前の記事は、`/articles/[id]` では 404。管理一覧と編集画面は、`?all=1` で取得する
- 本文は、ユーザー入力を保存するようになったので、通常の出力（自動エスケープ）にした
- ESLint の `react-hooks/purity` が、`app/articles/admin/page.tsx` のレンダー中の `Date.now()` に出た。データ取得の関数（`loadAdminData()`）の中へ移して解消した
- WSL の端末に複数行を貼ると、`cat <<'EOF'` が途中で途切れた。`printf '%s\n'` による1行コマンドに切り替えた
- `pnpm run dev` を止めても、`next-server` の子プロセスがポート 3000 を握ったままだった。`ss -ltnp` で子の PID を確認して `kill` した
- テストは `internal/articlestore/store_test.go` の3つのテスト関数（CRUD と日時 / 公開スコープと並び順 / マスアサインメントと `published_at` の遷移）。`route.go` は単体では動かないので、保存処理に集中して書いた
- `go.mod` では、`modernc.org/sqlite` が `// indirect` の表記になっているが、ビルドとテストは通っている
- 確認用の `curl` では、タイトル101文字の `422` と、存在しない id の `404` は記録していない（マスアサインメントはユニットテストで確認）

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
|`dynamic = 'force-dynamic'` が使えない|Next.js 16 の `cacheComponents`|`generateStaticParams` を定義する|Next.js|
|`params` の値が取れない|`params` が Promise|`await params` してから使う|Next.js|
|`mise use rust` で「既存の Rust がある」警告|`/usr/bin` に別の Rust|`which -a rustc` で `~/.cargo/bin` が先ならOK|Rust|
|`laravel migrate` が `127.0.0.1:5432` に接続できない|初期 DB が PostgreSQL|SQLite に切り替える（モジュール1 参照）|Rust / Go|
|`go: updates to go.mod needed`|SQLite ドライバ追加後に依存が未取得|`go mod tidy`|Go|
|貼り付けたコードのインデントでファイルが壊れた|ターミナルがタブを補完として解釈|スペースで書いて `gofmt -w` で整形|Go（シェル全般）|
|`route:list` にルート名が出ない|Rust 版の仕様|そのまま（Go 版は出る）|Rust|
|パスワードが平文で保存された|Go・Spring Boot・Rails（`password:string` 列）はハッシュ化しない|保存前に自分でハッシュ化する|Go / Spring Boot / Rails|
|Tailwind のスタイルが効かない。build で `Unknown at rule: @theme`|`postcss.config.mjs` が無い|`npm install -D @tailwindcss/postcss` と `postcss.config.mjs` を作成|Next.js / Next.js + Go|
|Blade の構文エラーを事前に調べたい|—|`php artisan view:cache`（確認後 `php artisan view:clear`）|Laravel|
|サーバーを立てずに ERB の出力を確認したい|—|`bin/rails runner "puts ArticlesController.render(:index, assigns: {...})"`|Rails|
|`cargo build` / `go build` が通るのにビューでエラー|テンプレートは文字列でコンパイル対象外|起動してブラウザで確認（デバッグモードで原因ファイル・行が出る）|Rust / Go|
|`route()` でエラー|Rust はハンドラのパス（`articles::show`）、Go はルート名（`articles.show`）を渡す|名前の指定方法を合わせる|Rust / Go|
|ビューでフィールドが読めない|小文字始まりのフィールドは読めない|構造体のフィールドを大文字始まりにする|Go|
|エスケープなしで出したい|通常出力は自動エスケープ|Blade `{!! !!}` / Rails `raw` / Django `\|safe` / Next.js / Next.js + Go `dangerouslySetInnerHTML` / Rust `\|safe` / Go `template.HTML` / Spring Boot `th:utext`（信頼できる HTML のみ）|全部|
|H2 で `user` テーブルが作れない / SQL エラー|`user` は H2 の予約語|`@Table(name = "users")` でテーブル名を変更|Spring Boot|
|Spring Boot の import エラー|アノテーションの import 文が不足|`@ResponseBody`、`@PostMapping` 等の import を追加|Spring Boot|
|404 ページに `reason` のメッセージが出ない|Spring Boot は既定でエラーメッセージを出さない|`application.properties` に `server.error.include-message=always`|Spring Boot|
|FormRequest で 403 になる|`make:request` が生成する `authorize()` が `false`|`true` に変更|Laravel|
|検証メッセージが英語のまま|`lang/ja/validation.php` が無い（ロケールだけ ja）|言語ファイルとロケール設定をセットで作る|Laravel|
|`:unprocessable_entity` で警告が出る|Rack 3.2 で非推奨|`:unprocessable_content` を使う|Rails|
|`no such table: articles`|`db:migrate` を忘れた|`bin/rails db:migrate`|Rails|
|フォームの POST が 403|`{% csrf_token %}` が無い|フォームに `{% csrf_token %}` を入れる|Django|
|`form.errors` が空のまま|`is_valid()` を呼んでいない|`form.is_valid()` を呼ぶ|Django|
|ビルドで `Only async functions are allowed to be exported in a "use server" file`|`'use server'` のファイルから関数以外をエクスポートした|スキーマ・初期状態は別ファイルかクライアント側に置く|Next.js|
|空送信しても Server Action が呼ばれない|`required` 属性でブラウザが送信を止める|フォームに `noValidate` を付ける|Next.js|
|zod のメッセージ指定が型エラーになる|zod v4 は `{ message }` ではなく `{ error }`|`{ error: "..." }` に直す|Next.js|
|`#[validate]` を付けた構造体がコンパイルエラー|誰が送れるかの指定が無い|`#[validate(anyone)]` などを付ける|Rust|
|Go の feature test で成功時のアサーションが失敗する|成功時は 200（リダイレクトではない）|`AssertOK()` で確認する|Go|
|`Could not bind form errors using expression "all"`（500）|`#fields` が `th:object` の外にある|`th:object` 付きのラッパーで囲む|Spring Boot|
|`@Valid` を付けたら 400 になる|`BindingResult` が無い|`@Valid` 引数の直後に `BindingResult` を置く|Spring Boot|
|画面から作った記事の詳細が 404 になる（テストは通る）|作成時に `created_at` / `updated_at` を設定しておらず、`NULL` になった|作成時に両方、更新時に `updated_at` を設定する|Go|
|「The published at field must be a valid date.」|`datetime-local` の値にタイムゾーンが無い|送る前に `toISOString()` で変換し、空なら項目ごと送らない|Go|
|テスト用の設定を足したら、本番の設定がテストで効かない（`spring.datasource.url` が `null`）|`src/test/resources/application.properties` が、`src/main` の同名ファイルを隠す|別名のファイルか `@SpringBootTest(properties = ...)` を使う|Spring Boot|
|`A bean with that name has already been defined`（`clock`）|テストの `Clock` の Bean 名が本番と同じ|Bean 名を `fixedClock` に変え、`@Primary` を付ける|Spring Boot|
|テストで時刻が固定されない|テストの `Clock` に `@Primary` が無く、本番の `clock` が使われる|`@Primary` を付ける|Spring Boot|
|更新すると `published_at` が空になる|`ModelForm` は「空」と「キーが無い」を区別しない|ビューで元の値を戻してから保存する|Django|
|`Article.objects.create(id=9999, ...)` で `id` が入る|マスアサインメントの保護は `ModelForm` に閉じている|画面経由は `ModelForm` を使い、直接保存では引数を自分で絞る|Django|
|`prisma init` / `migrate` が動かない|`prisma@latest` が v8 RC で、`@prisma/client`（7.10.1）と合わない|`prisma@7.10.1` と `@prisma/client@7.10.1` をそろえる|Next.js|
|`npm run build` が `vitest.setup.ts` の型エラーで失敗する|`beforeAll` を import していない。`NODE_ENV` は読み取り専用|`import { beforeAll } from "vitest"` にし、`NODE_ENV` は代入しない|Next.js|
|`raw @article[:body]` で Brakeman が XSS を警告する|ユーザー入力をそのまま出力している|`sanitize @article[:body]` にする|Rails|
|`Article::query()` の戻り値の型でコンパイルエラー|戻り値は `laravel::db::Builder<Article>`|`Query` ではなく `Builder<Article>` と書く|Rust|
|動作確認のあと、`database/database.sqlite` が変更扱いになる|DB ファイルが追跡対象で、確認用の記事が入った|`git restore database/database.sqlite` で戻す（コミットしない）|Rust / Go|
|`$fillable` / `permit` に無い項目を渡しても例外が出ない|黙って捨てられる|保存後の DB の値で確認する|Laravel / Rails / Next.js + Go（`Input` に無いキーは `Decode` で捨てられる）|
|`route.go` がビルドできない・生成コードと衝突する|`package main` にした、または予約名の `zz_next_route_*.go` を作った|`package route` にし、`main` 関数を書かず、予約名のファイルを作らない|Next.js + Go|
|外部パッケージ（`modernc.org/sqlite` など）が解決できない|ビルド中に自動では取得されない|事前に `go get`（`go.mod` に入る）|Next.js + Go|
|`go run` / `go test` で `route.go` を直接動かせない|Next.js が生成するラッパーが無い|動作確認は `pnpm run dev` + `curl`。共通コードは `internal/` に切り出して `go test` する|Next.js + Go|
|`route.go` どうしでデータを共有できない|`app/api/articles/` と `[id]/` は別パッケージ（別変数）|別パッケージ（`internal/articlestore`）に切り出して import する|Next.js + Go|
|Server Component から Go の API を `fetch` する|相対 URL は使えず、ビルド時の事前レンダリングでも実行される|`API_BASE_URL` の絶対 URL を使い、`connection()` と `Suspense` で動的にする|Next.js + Go|
|ESLint `react-hooks/purity` のエラー|レンダー中に `Date.now()` を呼んだ|データ取得の関数（`loadAdminData()`）の中へ移す|Next.js + Go|
|`pnpm run dev` を止めてもポート 3000 が空かない|`next-server` の子プロセスが残る|`ss -ltnp` で PID を確認して `kill`|Next.js / Next.js + Go|
|WSL の端末に複数行を貼ると `cat <<'EOF'` が途中で切れる|端末への複数行の貼り付けが途中で途切れる|`printf '%s\n'` による1行コマンドに切り替える|Next.js + Go（シェル全般）|
