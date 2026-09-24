<div align="center">

![ManifestHub — the data backbone of steamtoolsapp.com](og-home.png)

# ⚡ ManifestHub

**Official community-maintained Steam manifest repository powering [SteamToolsApp.com](https://steamtoolsapp.com).**

[![Official Website](https://img.shields.io/badge/Website-steamtoolsapp.com-00d2ff?style=for-the-badge&logo=google-chrome&logoColor=white)](https://steamtoolsapp.com)
[![Games Catalog](https://img.shields.io/badge/Catalog-99%2B%20Curated%20Games-10b981?style=for-the-badge&logo=steam)](https://steamtoolsapp.com/games)
[![Desktop Client](https://img.shields.io/badge/Client-Win%20%7C%20Mac%20%7C%20Linux-8b5cf6?style=for-the-badge&logo=windows)](https://steamtoolsapp.com/download)
[![Booster](https://img.shields.io/badge/Game_Booster-GearUP_5x_Speed-ff4655?style=for-the-badge&logo=fastlane&logoColor=white)](https://gearup.gg/aff?p=KTeQ719IlU3u)
[![License](https://img.shields.io/badge/License-MIT-amber?style=for-the-badge)](LICENSE)

<p align="center">
  <a href="https://steamtoolsapp.com">🌐 Web Generator</a> •
  <a href="https://steamtoolsapp.com/games">🎮 99+ Games Catalog</a> •
  <a href="https://steamtoolsapp.com/download">💻 Desktop Client</a> •
  <a href="https://steamtoolsapp.com/how-to-use">📖 Tutorial</a> •
  <a href="https://steamtoolsapp.com/faq">❓ FAQ</a>
</p>

<p align="center">
  <b>English</b> • <a href="README_zh.md">简体中文 (含雷神加速器免费福利)</a>
</p>

</div>

---

> [!IMPORTANT]
> **You almost certainly don't need to clone this repo.**
> [**SteamToolsApp.com**](https://steamtoolsapp.com) is a free, zero-configuration web
> platform that returns verified `.lua` scripts and `key.vdf` depot keys for any Steam App ID in under 2 seconds.
>
> 👉 **[Try it at steamtoolsapp.com](https://steamtoolsapp.com)** — type a game
> name or paste an App ID, then click **Generate Now**.

---

## 📖 What is ManifestHub?

**ManifestHub** is the central manifest storage repository for **SteamTools (Watt Toolkit)**.

- **This GitHub repository** stores dedicated Git branches per Steam App ID, each containing verified `<AppID>.lua` hook scripts and `key.vdf` depot decryption keys.
- **[SteamToolsApp.com](https://steamtoolsapp.com)** is the high-speed web interface that queries these branches via global CDN edge caches and serves ready-to-use ZIP packages.

---

## 🛠️ How the Data Flows

```text
SteamToolsApp.com (Cloudflare Global Edge)
  │
  ├── 1. Edge Metadata & Branch Check
  │     GET /repos/steamtoolsapp/ManifestHub/branches/{appId}
  │     → Validates App ID and branch existence
  │
  └── 2. High-Speed Raw CDN Stream
        GET raw.githubusercontent.com/.../ManifestHub/{appId}/{appId}.lua
        GET raw.githubusercontent.com/.../ManifestHub/{appId}/key.vdf
        → Streams raw manifest files with zero API rate limits
```

---

## ⚡ Why Use SteamToolsApp.com?

- ⚡ **Instant Lookup** — Search any game title or AppID with live 200ms debounced autocomplete.
- 📦 **Complete Drop-in Package** — Generates canonical `.lua` and `key.vdf` files ready to place into your SteamTools installation root.
- 🌐 **Global Edge Acceleration** — Distributed across 300+ edge locations worldwide with sub-35ms response times.
- 🛡️ **100% Virus-Free & Open Source** — Verified clean manifests with cryptographic SHA-256 validation.
- 🚫 **No Signup / No API Key** — 100% free and open for the entire gaming community.

---

## 🚀 Quick Usage in 3 Simple Steps

1. Open **[SteamToolsApp.com](https://steamtoolsapp.com)**.
2. Enter your game name (e.g. *Black Myth: Wukong*) or App ID (e.g. `2358720`).
3. Click **Download ZIP Package** and copy the extracted files into your SteamTools installation folder. Launch Steam to synchronize!

---

## 🔌 Free REST API & Automation

Plain HTTP endpoints with zero authentication:

### 1. Search Games Catalog
```bash
curl -s "https://steamtoolsapp.com/api/search?q=portal" | jq
```

### 2. Generate Manifest Package
```bash
curl -s -X POST "https://steamtoolsapp.com/api/generate" \
  -H "Content-Type: application/json" \
  -d '{"appId": "400", "branch": "public"}' | jq
```

**Sample Response:**
```json
{
  "code": 0,
  "data": {
    "appId": "400",
    "branch": "public",
    "gameName": "Portal",
    "downloadUrl": "https://steamtoolsapp.com/api/files/400/zip",
    "luaUrl": "https://steamtoolsapp.com/api/files/400/lua",
    "keyVdfUrl": "https://steamtoolsapp.com/api/files/400/key"
  }
}
```

---

## ⚡ Recommended Network Optimizer (Global Players)

For overseas users experiencing high ping, packet loss, or slow Steam CDN downloads, we recommend **GearUP Booster**:
- 🚀 **Patented Adaptive Intelligent Routing** — Dynamic multi-path latency reduction directly to Steam CDN & multiplayer game server clusters.
- 📥 **Accelerated Depot Downloads** — Up to 5x faster manifest binary chunks synchronization.
- 🎮 **Zero Configuration** — Fully optimized for Windows 10/11, macOS, and handheld gaming.
- 👉 **[Download GearUP Booster (Free Trial)](https://gearup.gg/aff?p=KTeQ719IlU3u)**

---

## 🤝 Contributing

We welcome community contributions!
- **Request a new App ID** → [Open an Issue](https://github.com/steamtoolsapp/ManifestHub/issues/new?template=request-app-id.yml)
- **Report a broken file** → [Report a Problem](https://github.com/steamtoolsapp/ManifestHub/issues/new?template=report-broken-file.yml)
- **Submit manifest files** → Create a branch named `<AppID>`, add `<AppID>.lua` and `key.vdf`, and submit a PR.

---

## 📄 License

MIT License © 2026 [SteamToolsApp.com](https://steamtoolsapp.com)
