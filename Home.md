# NFLSHC Chat 文档

> 南京外国语学校淮安分校（NFLSHC）学生聊天平台 — 纯前端 + Cloudflare D1 驱动，零服务器、零数据库成本。

🌐 **站点地址**：[https://nflshcchat.cc.cd](https://nflshcchat.cc.cd)（GitHub Pages 自定义域名，默认仓库页为 `https://user-henry.github.io/nflshcchat`）

---

## 项目简介

NFLSHC Chat 是一个为 NFLSHC 学生打造的在线聊天平台。项目最大的特点是**完全不依赖任何后端服务器**，而是利用 **Cloudflare Workers + D1** 作为无服务器数据存储层——每个业务类型（label）对应一张"数据表"，每条数据是一条"记录"，以 JSON 形式存储业务数据。

这样部署成本为零（GitHub Pages 免费托管前端，Cloudflare Workers + D1 免费提供后端能力），且不再受 GitHub API 速率限制，对校园场景的小规模使用完全够用。

- **开发者**：HZY
- **管理员用户名**：`huangzhiyuan`
- **技术架构**：纯前端 HTML/CSS/JavaScript（零框架）+ Cloudflare Workers API + Cloudflare D1
- **部署方式**：GitHub Pages + GitHub Actions 自动部署 + Cloudflare Workers

---

## 文档导航

- [功能介绍](功能介绍) — 聊天、用户、数据、主题、AI 等模块详解
- [技术架构](技术架构) — Cloudflare D1 即数据库的设计理念
- [部署指南](部署指南) — GitHub Pages 与 Cloudflare Workers 部署
- [公告系统](公告系统) — 管理员发布公告、删除与修改
- [常见问题](常见问题) — 注意事项与已知问题

---

> 本文档基于 NFLSHC Chat 当前版本编写，最后更新于 2026-08-11。
> 如有疑问，请在主站创建与 `huangzhiyuan` 的私聊房间联系管理员。
