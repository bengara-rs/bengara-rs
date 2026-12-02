# bengara

> **開発を終了しました（2026-12-02）。**
>
> - Laravel 公式が Rust 版の「Laravel Rust」を発表したためです（2026-12-01、ベータ版。[発表の記事](https://laravel.com/blog/introducing-laravel-for-rust)）。
> - 新しい機能・不具合の修正・脆弱性の修正は、もう出しません。
> - 最後の版は 0.1.0-alpha.1（試験版）です。
>
> 下の説明は、終了した時点の記録として残しています。

Laravel と同じディレクトリ構成で、Web アプリを Rust で書けるフレームワークです。

- `routes/web.rs` や `app/Http/Controllers/` に置いたファイルが、そのまま動きます。
- `cargo build --release` で実行ファイルが 1 つできます。PHP のような実行環境は要りません。
- 必要なものは Rust 1.88 以上だけです。

> bengara は Laravel 公式とは無関係の、独立したプロジェクトです。

> **脆弱性の修正も出しません。** くわしくは [SECURITY.md](SECURITY.md) にあります。

## できること

| 分野       | 中身                                                                             |
|------------|----------------------------------------------------------------------------------|
| 入口       | ルーティング、ミドルウェア、入力の検査、リクエストとレスポンス                   |
| 画面の状態 | セッション、Cookie、CSRF（なりすまし送信の防止）、認証、認可、多言語             |
| データ     | SQLite / MySQL / MariaDB / PostgreSQL、マイグレーション、モデル、シーダー        |
| 裏の処理   | キャッシュ、ファイルの置き場所、キュー、定期処理、イベント、メール、外部コマンド |
| 双方向     | WebSocket、チャンネルへの配信（機能フラグ `websocket`）                          |
| 画面       | テンプレート（機能フラグ `view`。Jinja 系の書き方）                              |
| 道具       | `cargo artisan` のコマンド、自分のコマンド、テスト、本番への配置                 |

ページごとの案内は [docs/README.md](docs/README.md) にあります。

## 動かす

[crates.io](https://crates.io/crates/bengara) に公開しています。最後の版は試験版の 0.1.0-alpha.1 です。これより後の版は出ません。

```sh
cargo new myapp && cd myapp
cargo add bengara@0.1.0-alpha.1 --features sqlite
```

`Cargo.toml` に次の行が入ります。手で書いても同じです。

```toml
[dependencies]
bengara = { version = "0.1.0-alpha.1", features = ["sqlite"] }
```

`src/main.rs` の中身を、次の 1 行だけにします。`init` を動かすための仮の入口です。

```rust
fn main() { bengara::run() }
```

```sh
cargo run -- init          # 骨組みを作る
cargo artisan serve        # 起動する → http://127.0.0.1:8000
```

- `init` は入口を直下の `main.rs` と `artisan.rs` に作り、`src/main.rs` を消します。空になった `src/` も消えます。
- `src/main.rs` を書き換えていると消しません。案内が出るので、中身を確かめてから消してください。
- データベースを使わないなら、`features` は要りません。
- くわしい手順は [docs/getting-started.md](docs/getting-started.md) にあります。

## 書き味

```rust
// routes/web.rs
use crate::app::http::controllers::HomeController;
use bengara::prelude::*;

pub fn routes() {
    Route::get("/", HomeController::index).name("home");
}
```

```rust
// app/Http/Controllers/HomeController.rs
use bengara::prelude::*;

pub struct HomeController;

impl HomeController {
    pub async fn index() -> Result<Response> {
        let app = config::<AppConfig>();
        html(format!("<h1>{} が動いています</h1>", app.name))
    }
}
```

`mod` を書き並べる必要はありません。`init` の後は `src/` もありません。
置き場所は [docs/directory-structure.md](docs/directory-structure.md) にあります。

## 本番に置くもの

置くのは、実行ファイル・`.env`・書き込める `storage/` の 3 つです。
`public/`・テンプレート・設定は実行ファイルに入っています。
手順は [docs/deployment.md](docs/deployment.md) にあります。

## 知っておくこと

- テンプレートは Jinja 系です。Blade ではありません（[docs/views.md](docs/views.md)）。
- ファイルを生成する `make:*` コマンドはありません。ファイルは手で作ります。
- Laravel と違う点は [docs/laravel-differences.md](docs/laravel-differences.md) にあります。
- 手で動きを確かめているのは Windows 10 だけです。
- 変更の履歴は [CHANGELOG.md](CHANGELOG.md)、版の付け方と互換性の約束は [docs/releases.md](docs/releases.md) にあります。

## ライセンス

MIT OR Apache-2.0
