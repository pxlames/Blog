# OpenClaw 作者与 Skills 开发指南

本文介绍 OpenClaw 背后的「开源大佬」Peter Steinberger、项目的核心理念，以及**如何自己开发 Skills（技能）**。

---

## 一、Peter Steinberger 是谁？

| 项目 | 说明 |
|------|------|
| **GitHub** | [@steipete](https://github.com/steipete) |
| **最著名身份** | **PSPDFKit** 创始人——一个处理 PDF 渲染、在业界使用超过十余年的顶级框架 |
| **与 OpenClaw** | 在开发 OpenClaw（原名 Clawdbot / Moltbot）之前，已在底层与系统级开发领域深耕多年 |

正因有深厚的底层与系统经验，OpenClaw 在处理 iMessage 数据库、系统权限、本地集成时，比多数开源 AI 项目更稳健。他本人非常强调**「本地优先 (Local-first)」**和**「安全性」**。

---

## 二、核心理念：AI 像操作系统插件一样运行

之所以说 Peter 做了「一年的 OS 工具」，是因为 OpenClaw 的核心理念是：**让 AI 像操作系统插件一样运行**。

- 不仅仅是聊天框，而是深度整合：
  - macOS 文件系统
  - AppleScript 自动化
  - 甚至 SQLite 等本地数据源
- 入口在你已有的聊天 App（WhatsApp、Telegram 等），执行面在你本机——相当于把「对话」升级成「控制面」。

---

## 三、能自己开发 Skills 吗？可以

**答案：绝对可以。** OpenClaw 的设计初衷之一，就是让开发者根据自己的工作流定制「技能」。

| 你能做的事 | 说明 |
|------------|------|
| 查数据、调 API | 写一个技能封装某个数据库或外部服务 |
| 操控本机应用 | 通过 AppleScript / JXA 控制备忘录、音乐、系统设置等 |
| 自动化工作流 | 例如：定时拉数据、发通知、写文件 |
| 与 MCP 互通 | 遵循 MCP (Model Context Protocol)，一次编写可在多端使用 |

---

## 四、技能的本质与结构

在 OpenClaw 中，一个技能通常遵循 **Anthropic 的 Agent Skill 规范**，本质是一个**文件夹**，包含以下两类内容：

### 4.1 定义文件

- **文件名**：`skill.json` 或 `manifest.json`
- **作用**：告诉 AI 这个技能叫什么、需要什么参数（例如 `search_term`）、以及在什么情况下调用它

### 4.2 执行逻辑

- **语言**：JavaScript/TypeScript 或 Python
- **作用**：当 AI 决定使用该技能时，实际运行的代码——例如调用一个 API，或执行一段操控电脑的脚本

结构可抽象为：

```text
my-skill/
├── skill.json (或 manifest.json)   # 元数据与参数定义
├── index.ts (或 .js / .py)         # 执行逻辑
└── 其他依赖或资源
```

---

## 五、开发门槛与技术栈

| 技术 | 用途 |
|------|------|
| **Node.js / TypeScript** | OpenClaw 原生语言；大部分系统级技能（如 Apple Notes）用 TS 编写 |
| **AppleScript / JXA** | 操控 macOS 原生应用（备忘录、音乐、设置等）时，写简单脚本逻辑 |
| **MCP (Model Context Protocol)** | OpenClaw 已兼容 Anthropic 推动的 MCP，可「一次编写，多端使用」 |

若你已有上述基础，开发新技能会非常快；若只会其一，也可以从「照葫芦画瓢」现有技能开始。

---

## 六、如何开始：从范例到自建

### 6.1 查看本地已有技能

- **路径**：`~/.openclaw/skills/`（若曾用旧版，可能为 `~/.clawdbot/skills/`）
- **建议**：打开例如 **apple-notes** 文件夹，看 `index.ts` 如何定义函数并导出给 AI 使用

### 6.2 创建自己的技能

1. 在 `skills` 目录下**新建一个文件夹**（如 `my-db-query`）
2. 编写**定义文件**（`skill.json` / `manifest.json`）和**执行逻辑**（如 `index.ts`）
3. **重启 OpenClaw**，网关会自动扫描并列出新技能

### 6.3 可选：从 ClawdHub 找社区技能

- 在 [ClawdHub](https://clawdhub.com) 等注册表可发现、安装、同步他人发布的技能，作为参考或直接使用

---

## 七、关于「本地优先」与安全性

Peter Steinberger 在设计和文档中反复强调两点：

| 原则 | 含义 |
|------|------|
| **Local-first** | 数据与执行优先在你控制的设备上，不依赖第三方云；技能、记忆、配置都可本地管理与版本控制 |
| **安全** | 因技能可访问文件系统、系统 API，官方建议在隔离环境或专用机器上跑网关；安装/使用社区技能时注意来源（OpenClaw 已与 VirusTotal 合作做技能安全扫描） |

理解这两点，有助于在「能力」与「风险」之间做合理取舍。

---

## 小结

- **Peter Steinberger (@steipete)**：PSPDFKit 创始人，OpenClaw 作者；深耕底层与系统级开发，强调本地优先与安全。
- **OpenClaw 理念**：让 AI 像**操作系统插件**一样运行，深度整合文件系统、AppleScript、本地数据等，而不仅是聊天框。
- **Skills 可自研**：遵循 Agent Skill 规范，用 `skill.json` + TS/JS 或 Python 实现；具备 Node/TS、AppleScript 或 MCP 基础即可上手。
- **上手路径**：从 `~/.openclaw/skills/` 下的范例（如 apple-notes）学起，新建文件夹、写定义与逻辑、重启即可被扫描加载。

若你打算把 OpenClaw 当成「可编程的个人 AI 基础设施」，从开发一个自己用得上的小技能开始，是最快的入门方式。
