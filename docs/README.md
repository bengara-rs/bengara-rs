# bengara ドキュメント

> **bengara は開発を終了しました（2026-12-02）。**
> 新しい機能も修正も出しません。理由は [decisions.md](decisions.md) の判断 291 にあります。
> このフォルダは、最後の版（0.1.0-alpha.1）の時点の記録です。

bengara を使う人のための資料です。読むページをここで探してください。
初めてなら、表の上から 3 つ（動かす → 置き場所 → URL）を順に読んでください。

## やりたいこと → 読むページ

| やりたいこと               | ページ                                                 |
|----------------------------|--------------------------------------------------------|
| まず動かす                 | [getting-started.md](getting-started.md)               |
| どこに何を置くか知る       | [directory-structure.md](directory-structure.md)       |
| URL を足す                 | [routing.md](routing.md)                               |
| コマンドを知る             | [artisan.md](artisan.md)                               |
| 入力を読む・応答を返す     | [requests-and-responses.md](requests-and-responses.md) |
| リクエストの前後に挟む     | [middleware.md](middleware.md)                         |
| 入力を確かめる             | [validation.md](validation.md)                         |
| 値を覚える・CSRF を防ぐ    | [session.md](session.md)                               |
| 画面を作る（テンプレート） | [views.md](views.md)                                   |
| ログインを作る             | [authentication.md](authentication.md)                 |
| 誰に何を許すか決める       | [authorization.md](authorization.md)                   |
| 表を作る                   | [migrations.md](migrations.md)                         |
| データを読み書きする       | [database.md](database.md) → [models.md](models.md)    |
| `.env` と設定を知る        | [configuration.md](configuration.md)                   |
| テストを書く               | [testing.md](testing.md)                               |
| 本番に置く                 | [deployment.md](deployment.md)                         |
| ログを読む                 | [logging.md](logging.md)                               |

## 周辺の機能

| ページ                                     | 内容                                      |
|--------------------------------------------|-------------------------------------------|
| [cache.md](cache.md)                       | 結果を取っておく                          |
| [storage.md](storage.md)                   | ファイルの置き場所                        |
| [queue.md](queue.md)                       | キューとジョブ（データベースが必要）      |
| [scheduling.md](scheduling.md)             | 定期処理                                  |
| [events.md](events.md)                     | イベントと、聞く側                        |
| [mail.md](mail.md)                         | メール（`log` / `array` / SMTP）          |
| [websocket.md](websocket.md)               | WebSocket と配信（`Broadcast`）           |
| [processes.md](processes.md)               | 外部コマンドの起動（`Process`）と重い処理 |
| [localization.md](localization.md)         | 多言語                                    |
| [console-commands.md](console-commands.md) | 自分のコマンド                            |

## 知っておく

| ページ                                           | 内容                                                               |
|--------------------------------------------------|--------------------------------------------------------------------|
| [laravel-differences.md](laravel-differences.md) | Laravel と違う点                                                   |
| [releases.md](releases.md)                       | 版の付け方・壊さない約束の範囲・動く Rust の版                     |
| [backlog.md](backlog.md)                         | まだ無い機能・知っておくべき制限・作らないもの・確かめていない環境 |
| [decisions.md](decisions.md)                     | 設計判断の記録                                                     |
