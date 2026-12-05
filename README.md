<p align="center">
  <img src="assets/logo.png" alt="YuAnBie Logo" width="120" height="120" />
</p>

<h1 align="center">屿岸别 (YuAnBie)</h1>

<p align="center">
  <b>一款基于 Tauri 2 与 Rust 打造的新一代 QQ 官方机器人桌面控制台</b>
</p>

<p align="center">
  <a href="https://github.com/RO-Series/YuAnBie/releases/latest"><img src="https://img.shields.io/badge/Download-v1.2.45-blue?style=flat-square" alt="Download" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/License-GPL--3.0-green?style=flat-square" alt="License" />
  <img src="https://img.shields.io/badge/Tauri-2.0-24C8DB?style=flat-square&logo=tauri" alt="Tauri" />
  <img src="https://img.shields.io/badge/Rust-2024-orange?style=flat-square" alt="Rust" />
</p>

---

## ✨ v1.2.45 全新特性：小白化完全体

- 🧙‍♂️ **零代码指令配置**：全新「指令向导」与快捷插入栏，不懂代码也能配出强大机器人。
- 🧪 **试运行 (Dry-run)**：在编辑器内直接模拟群友发消息，实时预览 AST 解析与 Markdown 渲染结果，不再需要去群里盲测。
- 📦 **官方预设库**：一键导入「查书」「点歌」「完整菜单」等常用业务流，开箱即用。
- 🌌 **记忆星图**：将 AI 长期记忆以动态星云图呈现，直观看到 AI 记住了什么。
- 🎭 **AI 人格模板**：内置傲娇女友、高冷管家、沙雕群友、专业助手等预设人格，一键切换 AI 语气。
- 🛡️ **防呆与纠错**：自动检测并一键修复缺失的 `[send]` 标签，高亮未识别变量。

## 📸 界面预览

<div align="center">
  <img src="assets/overview.png" alt="概览与监控" width="45%" />
  <img src="assets/memory-constellation.png" alt="记忆星图" width="45%" />
</div>
<br/>
<div align="center">
  <img src="assets/business-commands.png" alt="小白化指令配置" width="45%" />
  <img src="assets/ai-config.png" alt="AI 配置与人格预设" width="45%" />
</div>

---

## 📖 简介

**屿岸别** 是一个完全抛弃了 NapCat / OneBot 等历史包袱的现代桌面级 QQ 官机控制台。它基于 Rust 和高性能的 Tauri 2 框架开发，原生对接 QQ 开放平台 API v2，旨在为你提供最纯净、最稳定、极具极客风且**对新手极其友好**的机器人管理体验。

## 🚀 快速开始

1. **下载安装**：前往 [Releases](https://github.com/RO-Series/YuAnBie/releases/latest) 下载最新的 `.msi` 安装包或 `.exe` 便携版。
2. **登录授权**：打开软件，前往「个人」页扫码登录澄知账号（OAuth2）。
3. **拉取密钥**：授权后，系统会自动拉取你的官机 AppID 与 Secret 并存入系统安全存储。
4. **一键连接**：在「机器人」页点击连接，进入「业务中心」一键导入预设指令，即可开始使用。

> 系统要求：Windows 10/11 + WebView2 Runtime（系统通常自带）。数据默认落在 `%ProgramData%\屿岸别`。

## 🧩 指令与模板

「查书」指令的完整模板只有两行，却同时完成了即时回复与异步任务派发：

```text
[send.markdown.**正在查书：**[arg]
[cmd.查书.搜索.[arg]]]
```

- `[send.…]` 是唯一的外发出口，所有可见输出必须写在里面；
- `[arg]` 取触发词之后的全部参数；
- `[cmd.查书.搜索.[arg]]` 不直接回复，而是入一条任务，由后台 worker 执行搜索、写 `book.list` 变量，再由「选择」指令发送文件。

支持的输出段：`text` / `markdown` / `image` / `record` / `video` / `file` / `json` / `button`，配合 `[newline]`、`[or]`、`[random]`、`[judge]`、`[userid]`、`[username]`、`[groupid]`、`[time.format]`、`[book.list]`、`[book.result.*]` 等标签组合。

## 🛠️ 技术栈

- **前端**：React 19, TypeScript, Tailwind CSS, Radix UI, Zustand, react-force-graph
- **后端**：Rust 2024, Tauri 2, Tokio, SQLx (SQLite), Reqwest
- **协议**：QQ 开放平台 API v2（WebSocket 网关 + HTTP OpenAPI）

## 📄 开源协议

本项目以 **GNU General Public License v3.0** 发布，详见 [LICENSE](https://github.com/RO-Series/YuAnBie/blob/main/LICENSE)。

## 🙏 致谢

- 感谢 [Tauri](https://tauri.app/) 提供强大的跨平台桌面框架。
- 感谢 [Rust](https://www.rust-lang.org/) · [React](https://react.dev/) · [Vite](https://vitejs.dev/) · [SQLite](https://sqlite.org/) 等优秀开源项目。
- 感谢所有为项目提供反馈和测试的群友。

---

<p align="center">
  <sub>本仓库仅发布安装包与更新元数据，主程序源码不在本仓库。</sub>
</p>
