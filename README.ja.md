<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# nodes

<p align="center"><b>🧩 nodes — 公式＆コミュニティ Nodes のカタログレジストリ</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/consoles">🖥️ Consoles</a>
</p>

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🧩 **nodes** は **SuzumeMCP Nodes のカタログレジストリ** のリポジトリです。Node は、外向き接続だけで動く Suzume Node Protocol（`v0.2.0`）で端末やサービスを SuzumeMCP Server へ接続し、実行できる `operations[]` を自己申告するプログラムです。
>
> 稼働中の Server が管理する接続済み Node インスタンスはこのレジストリとは別物で、ここには配布可能な Node のカタログのみを置きます。

## ✨ nodes について

- 📒 レジストリ本体: [`registry.json`](registry.json)
- 🧩 公式 Node は `SuzumeMCP/node-<name>` リポジトリ、コミュニティ Node は任意の公開リポジトリで管理します
- 🔀 各 Node は `headless`（GUI 依存ゼロ）と `gui`（任意）をビルド・パッケージ完全分離します

## 📒 registry.json

```json
{
  "schema_version": 1,
  "nodes": []
}
```

- `schema_version`: レジストリ形式のバージョン（現在 `1`）
- `nodes`: 登録 Node の配列

### 📝 エントリのフィールド

`nodes` の各エントリは次の情報を持ちます:

| フィールド | 説明 |
| :--- | :--- |
| `id` | Node の一意な識別子（例: `windows`） |
| `name` | 表示名 |
| `description` | 説明 |
| `kind` | `official` または `community` |
| `repo` | リポジトリ URL（公式は `https://github.com/SuzumeMCP/node-<name>`） |
| `language` | 実装言語（例: `Go`, `TypeScript`, `Python`） |
| `license` | ライセンス（例: `Apache-2.0`） |
| `versions` | 対応する SuzumeMCP のバージョン範囲 |

## 🙋 Node の要望・登録リクエスト

- 新規 Node の要望、既存 Node の登録は、このリポジトリの Issue で **Node Request** テンプレートから作成してください
- 変更は Pull Request で `registry.json` を更新する形で行い、メンテナーがレビュー・マージします

## 🔗 関連リポジトリ

- 🏠 総合案内・仕様: [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp)
- 🖥️ Server: [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server)
- 📡 プロトコル: [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol)
- 🎛️ コンソール: [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles)
---

## 🐦 SuzumeMCP について

**SuzumeMCP** は、*MCP を、どの端末からでも。* を掲げるオープンソース・セルフホストの MCP（Model Context Protocol）エコシステムです。1 つの **Server**、外向き接続だけで動く **Suzume Node Protocol**（`v0.2.0`）、管理用の **コンソール**、あらゆる端末やサービスを安全に Server へつなぐ **Nodes** で構成されます。

### 🏠 リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィールと全リポジトリ共通のコミュニティファイル（Issue / PR テンプレート・セキュリティポリシー・コントリビューションガイド） |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli` をまとめて紹介 |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 総合案内・リリース／配布アーキテクチャ・統合 Stable / PreRelease リリースの umbrella リポジトリ |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | ランディングページ・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

### 🌐 配信・ドキュメント

- 公式サイト: <https://suzumemcp.dttjp.com> ・ Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- 共通規約: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) ・ [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 コントリビューション

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) ・ [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) ・ [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) と [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。
