<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🧸 plugins — Registry of official and community plugins</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a>
</p>

<p align="center">
  <b>English</b> ・ <a href="README.ja.md">日本語</a>
</p>

> 🧸 This is the repository for **SuzumeMCP's official and community plugin index — the registry**.
>
> ✨ *MCP, from any device.*

> 🚧 **SuzumeMCP is self-hosted only.** There is NO official cloud, hosted, or SaaS edition. See the "Self-hosted only" section below and [NOTICE](NOTICE) for the trademark terms.

## ✨ About plugins

- 📒 Registry body: [`registry.json`](registry.json) (currently empty, the initial state)
- 🧩 Individual plugins live in `SuzumeMCP/plugin-<name>` repositories; community plugins may live in any public repository

## 📒 registry.json

```json
{
  "schema_version": 1,
  "plugins": []
}
```

- `schema_version`: version of the registry format (currently `1`)
- `plugins`: array of registered plugins (empty in the initial state)

### 📝 Planned entry fields

When registering a plugin, include the following information in each entry (once the schema is finalized, it will be documented in this README):

| Field | Description |
| :--- | :--- |
| `id` | Unique identifier of the plugin (e.g. `discord-bridge`) |
| `name` | Display name |
| `description` | Description |
| `kind` | `official` or `community` |
| `repo` | Repository URL (official: `https://github.com/SuzumeMCP/plugin-<name>`) |
| `language` | Implementation language (e.g. `Go`, `TypeScript`, `Python`) |
| `license` | License (e.g. `Apache-2.0`) |
| `versions` | Supported SuzumeMCP version range |

## 🙋 Plugin requests and registry entries

- For a new plugin request or to register an existing plugin, open an Issue in this repository using the **Plugin Request** template
- Changes are made by updating `registry.json` in a Pull Request; maintainers review and merge it

## 🔗 Related links

- 🏠 Overview & specs: <https://github.com/SuzumeMCP/suzumemcp>
- 📚 Confirmed architecture spec: <https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md>
- 🌐 Official site: <https://suzumemcp.dttjp.com>
- [Contributing guide](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) · [Support](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [Security](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md)

## 🐤 Self-hosted only

SuzumeMCP is **self-hosted software**. There is **no official cloud, hosted, or managed SaaS edition** of SuzumeMCP, and the SuzumeMCP Organization does not operate or endorse any third-party hosted service that uses the SuzumeMCP name.

- ✅ Running SuzumeMCP on your own servers, modifying it, embedding it in your own products, or offering it to your own customers or employees is welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [NOTICE](NOTICE).

## 📜 License

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
