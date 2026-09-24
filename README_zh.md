<div align="center">

![ManifestHub — the data backbone of steamtoolsapp.com](og-home.png)

# ⚡ ManifestHub (中文版)

**为 [SteamToolsApp.com](https://steamtoolsapp.com/zh) 提供底层支持的官方开源 Steam 清单与 Lua 蓝图数据中心。**

[![官方网站](https://img.shields.io/badge/官方网站-steamtoolsapp.com-00d2ff?style=for-the-badge&logo=google-chrome&logoColor=white)](https://steamtoolsapp.com/zh)
[![精选游戏](https://img.shields.io/badge/游戏目录-99%2B%20精选大作-10b981?style=for-the-badge&logo=steam)](https://steamtoolsapp.com/zh/games)
[![客户端下载](https://img.shields.io/badge/客户端-Win%20%7C%20Mac%20%7C%20Deck-8b5cf6?style=for-the-badge&logo=windows)](https://steamtoolsapp.com/zh/download)
[![网络加速福利](https://img.shields.io/badge/雷神加速器-免费50小时口令%EF%BC%9ASTEAMTOOLS-ff5900?style=for-the-badge&logo=speedtest&logoColor=white)](https://www.leigod.com)
[![开源协议](https://img.shields.io/badge/协议-MIT-amber?style=for-the-badge)](LICENSE)

<p align="center">
  <a href="https://steamtoolsapp.com/zh">🌐 网页端清单生成器</a> •
  <a href="https://steamtoolsapp.com/zh/games">🎮 99+ 热门游戏目录</a> •
  <a href="https://steamtoolsapp.com/zh/download">💻 客户端下载</a> •
  <a href="https://steamtoolsapp.com/zh/how-to-use">📖 图文使用教程</a> •
  <a href="https://steamtoolsapp.com/zh/faq">❓ 常见问答</a>
</p>

<p align="center">
  <a href="README.md">English</a> • <b>简体中文</b>
</p>

</div>

---

> [!IMPORTANT]
> ### ⚡ 您通常不需要本地克隆这个庞大的 Git 仓库！
> [**SteamToolsApp.com**](https://steamtoolsapp.com/zh) 提供了免费免登录、零配置的网页端清单生成引擎，2 秒即可生成并下载任意游戏的已验证 `.lua` 脚本与 `key.vdf` 解密密钥包。
>
> 👉 **[立即进入 SteamToolsApp.com (中文站)](https://steamtoolsapp.com/zh)** — 输入游戏名称或 App ID，点击「立即生成」即可！

---

## 🎁 玩家联机与网络加速专享福利（雷神加速器）

针对 Steam 商店访问卡顿、CDN 下载慢及多人联机掉线问题，推荐使用**雷神加速器**：

- 🎁 **专属兑换码**：**`STEAMTOOLS`**
- ⚡ **专属福利**：免费领取 **50 小时超长体验时长**
- ⏱️ **时长随时可暂停**：不玩不扣时，一次领取长久可用，适合各类联机与单机玩家
- 🚀 **专线极速直连**：自研金融级专线，畅快加速 Steam、Apex、黑神话、绝地求生等全平台热门大作
- 👉 **兑换方式**：下载登录[雷神加速器客户端](https://www.leigod.com)，点击顶部「充值中心」/「口令兑换」，输入 **`STEAMTOOLS`** 即可秒到账！

---

## 📖 什么是 ManifestHub？

**ManifestHub** 是为 **SteamTools (Watt Toolkit / 原 Steam++)** 提供数据支持的核心清单仓库。

- **GitHub 仓库**：为每款 Steam 游戏维护独立分支，存储经过验证的 `<AppID>.lua` 清单蓝图脚本与 `key.vdf` 分卷 AES-256 解密密钥。
- **[SteamToolsApp.com](https://steamtoolsapp.com/zh)**：高性能网页端分发中枢，通过全球 Cloudflare 边缘计算毫秒级索引分支数据，为玩家提供一键 ZIP 打包下载服务。

---

## 🚀 三步极速入库流程

1. 打开 **[SteamToolsApp.com 网页生成器](https://steamtoolsapp.com/zh)**。
2. 搜索游戏名称（如《黑神话：悟空》）或纯数字 App ID（如 `2358720`）。
3. 点击 **下载 ZIP 解锁全套包**，解压后将 `.lua` 放入 `plugins/lua/` 目录，`key.vdf` 放入 `data/` 目录，启动 SteamTools 客户端后打开官方 Steam 即可开始高速下载畅玩！

---

## 🔌 开放 RESTful API 接口

免登录、零认证的纯文本 HTTP 数据接口：

### 1. 搜索游戏目录
```bash
curl -s "https://steamtoolsapp.com/api/search?q=portal" | jq
```

### 2. 生成清单配置
```bash
curl -s -X POST "https://steamtoolsapp.com/api/generate" \
  -H "Content-Type: application/json" \
  -d '{"appId": "400", "branch": "public"}' | jq
```

---

## 📄 开源协议

MIT License © 2026 [SteamToolsApp.com](https://steamtoolsapp.com/zh)
