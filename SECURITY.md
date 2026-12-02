# セキュリティの方針

English follows the Japanese text.

> **bengara は開発を終了しました（2026-12-02）。脆弱性の修正は出しません。**
>
> - どの版にも修正を出しません。報告をもらっても、直した版は出ません。
> - 下の「返事の目安」と「公表の流れ」は、もう約束しません。終了する前の記録です。
> - 本番で使っている場合は、別のフレームワークへの移行を考えてください。

## 対応する版

修正を出す版はありません。

| 版                 | 修正を出すか |
|--------------------|--------------|
| 0.1.0-alpha.1      | 出さない     |

- 版の付け方は [docs/releases.md](docs/releases.md) にあります。

以下は、終了する前の方針です。

## 報告のしかた

- **GitHub の非公開の脆弱性報告**で送ってください。
    - 入口：<https://github.com/bengara-rs/bengara-rs/security/advisories/new>
- **公開の Issue・Pull Request・Discussions には書かないでください。** 直す前に誰でも読めてしまいます。
- メールでの受け付けはしていません。

## 書いてほしいこと

| 項目         | 例                                               |
|--------------|--------------------------------------------------|
| 版           | 版の番号か、コミットのハッシュ                   |
| 機能フラグ   | `sqlite`・`websocket` など、有効にしていたもの   |
| OS           | Windows 11・Ubuntu 24.04 など                    |
| 再現の手順   | 送ったリクエスト、設定、最小のコード             |
| 影響         | 何ができてしまうか（読める・書ける・止まるなど） |
| 考えた直し方 | あれば                                           |

## 返事の目安

| 段階                 | 目安                                         |
|----------------------|----------------------------------------------|
| 最初の返事           | 報告から 7 日以内                            |
| 影響の見立てを伝える | 報告から 14 日以内                           |
| 公表                 | 修正を出してから。遅くとも報告から 90 日以内 |

## 公表の流れ

1. 非公開で直します。
2. 修正を入れた新しい版を出します。
3. GitHub Security Advisory で公表します。CVE の番号は GitHub に申請します。
4. 報告した人が望めば、名前を載せます。

## 対象

- このリポジトリの 3 つのクレート（`bengara`・`bengara-build`・`bengara-macros`）
- `init` が作る雛形

## 対象外

| 対象外のもの                                                                                      | 理由・報告先                                               |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| 利用者のアプリのコードの誤り                                                                      | アプリの作り手が直すもの                                   |
| `bengara-rs-sandbox`（試すためのサンプルのアプリ）                                                | 公開して使うものではない                                   |
| [前段のプロキシで守るもの](docs/deployment.md#前段のプロキシで守るもの)（ヘッダーの待ち時間など） | 前段で掛ける前提にしている                                 |
| [直さないと決めた制限](docs/backlog.md#直さないと決めた制限)                                      | 理由を書いたうえで受け入れている                           |
| `TRUSTED_PROXIES` などの設定の誤り                                                                | 設定する人が直すもの                                       |
| 依存クレート自体の脆弱性                                                                          | そのクレートへ報告する。bengara に影響があれば、こちらにも |

---

# Security Policy

> **Development of bengara has ended (2026-12-02). No security fixes will be released.**
>
> - No version receives fixes. A report will not lead to a fixed release.
> - The "Response Times" and "Disclosure Process" below are no longer commitments. They are kept as a record.
> - If you run bengara in production, please consider migrating to another framework.

## Supported Versions

No version is supported.

| Version       | Supported |
|---------------|-----------|
| 0.1.0-alpha.1 | No        |

- How versions are numbered: [docs/releases.md](docs/releases.md) (Japanese).

The sections below describe the policy before development ended.

## Reporting a Vulnerability

- Please use **GitHub private vulnerability reporting**.
    - Entry point: <https://github.com/bengara-rs/bengara-rs/security/advisories/new>
- **Do not post it in public Issues, Pull Requests, or Discussions.** Anyone could read it before a fix is out.
- We do not accept reports by email.

## What to Include

| Item               | Example                                                  |
|--------------------|----------------------------------------------------------|
| Version            | Version number or commit hash                            |
| Feature flags      | The ones you enabled, such as `sqlite` or `websocket`    |
| OS                 | Windows 11, Ubuntu 24.04, etc.                           |
| Steps to reproduce | Requests sent, configuration, minimal code               |
| Impact             | What an attacker can do (read, write, stop the service…) |
| Suggested fix      | If you have one                                          |

## Response Times

| Step                     | Target                                                            |
|--------------------------|-------------------------------------------------------------------|
| First response           | Within 7 days of the report                                       |
| Assessment of the impact | Within 14 days of the report                                      |
| Disclosure               | After the fix is released, at the latest 90 days after the report |

## Disclosure Process

1. We fix the issue privately.
2. We release a new version with the fix.
3. We publish a GitHub Security Advisory. CVE IDs are requested through GitHub.
4. We credit the reporter by name if they wish.

## Scope

- The three crates in this repository (`bengara`, `bengara-build`, `bengara-macros`)
- The project skeleton generated by `init`

## Out of Scope

| Out of scope                                                                                             | Reason / where to report                                                 |
|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Mistakes in the user's own application code                                                              | To be fixed by the application author                                    |
| `bengara-rs-sandbox` (a sample application for trying things out)                                        | Not meant to be deployed                                                 |
| [What the front proxy must protect](docs/deployment.md#前段のプロキシで守るもの) (header timeouts, etc.) | Expected to be enforced by the front proxy                               |
| [Limitations we decided not to fix](docs/backlog.md#直さないと決めた制限)                                | Accepted, with the reasons written down                                  |
| Misconfiguration such as `TRUSTED_PROXIES`                                                               | To be fixed by whoever configures it                                     |
| Vulnerabilities in dependency crates themselves                                                          | Please report to that crate. If bengara is affected, report here as well |
