<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🧸 plugins — 公式＆コミュニティプラグインのレジストリ</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a>
</p>

> 🧸 **SuzumeMCP の公式＆コミュニティプラグインの目次・レジストリ** リポジトリです。
>
> ✨ *MCP を、どの端末からでも。*

## ✨ plugins について

- 📒 レジストリ本体: [`registry.json`](registry.json)（現在は空の初期状態）
- 🧩 個別プラグインは `SuzumeMCP/plugin-<name>` リポジトリ、コミュニティプラグインは任意の公開リポジトリで管理します

## 📒 registry.json

```json
{
  "schema_version": 1,
  "plugins": []
}
```

- `schema_version`: レジストリ形式のバージョン（現在 `1`）
- `plugins`: 登録プラグインの配列（初期状態は空）

### 📝 エントリの想定フィールド

プラグインを登録するときは、各エントリに次の情報を含めます（確定時にスキーマを README に追記します）:

| フィールド | 説明 |
| :--- | :--- |
| `id` | プラグインの一意な識別子（例: `discord-bridge`） |
| `name` | 表示名 |
| `description` | 説明 |
| `kind` | `official` または `community` |
| `repo` | リポジトリ URL（公式は `https://github.com/SuzumeMCP/plugin-<name>`） |
| `language` | 実装言語（例: `Go`, `TypeScript`, `Python`） |
| `license` | ライセンス（例: `MIT`） |
| `versions` | 対応する SuzumeMCP のバージョン範囲 |

## 🙋 プラグインの要望・登録リクエスト

- 新規プラグインの要望、既存プラグインの登録は、このリポジトリの Issue で **Plugin Request** テンプレートから作成してください
- 変更は Pull Request で `registry.json` を更新する形で行い、メンテナーがレビュー・マージします

## 🔗 関連リンク

- 🏠 総括・仕様: <https://github.com/SuzumeMCP/suzumemcp>
- 📚 アーキテクチャ確定仕様: <https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md>
- 🌐 公式サイト: <https://suzumemcp.dttjp.com>
- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) · [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [セキュリティ](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md)

## 📜 ライセンス

MIT — Copyright (c) 2026 SuzumeMCP Contributors
