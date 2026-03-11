# OpenClaw 技术栈、开发方式与 Skills/插件问答

本文回答：**技术栈**、**如何编写完成（结合新闻）**、**是否借助 AI**、**Skills 作用**、**插件如何开发**。

---

## 一、技术栈

### 1.1 语言与运行时

| 类别 | 技术 |
|------|------|
| **主语言** | **TypeScript**（约 82%+，GitHub 语言统计） |
| **运行时** | **Node.js ≥ 22**，ESM 模块 |
| **包管理** | npm / pnpm / bun（项目用 pnpm） |
| **构建** | tsdown、rolldown 等，产出 `dist/` |

### 1.2 后端与网关

- **CLI**：commander
- **HTTP/WebSocket**：express、ws
- **Agent 内核**：`@mariozechner/pi-agent-core`、`@mariozechner/pi-coding-agent`、`@mariozechner/pi-ai`
- **渠道 SDK**：grammy（Telegram）、@slack/bolt、@whiskeysockets/baileys（WhatsApp）、@line/bot-sdk、discord-api-types 等
- **其他**：croner（定时）、chokidar（文件监听）、sqlite-vec（向量检索）、playwright-core（浏览器自动化）等

### 1.3 客户端与多端

- **macOS / iOS**：Swift（OpenClawKit、OpenClaw.app）
- **Android**：Kotlin
- **Web**：Control UI 前端资源在 `ui/`，文档站用 Mint

### 1.4 配置与校验

- 配置格式：JSON5（`openclaw.json`）
- 校验：Zod + 自研 schema（`config/zod-schema*.ts`）

---

## 二、如何编写完成？是否借助 AI？（结合新闻）

### 2.1 公开报道与作者说法

- **创作者**：奥地利开发者 **Peter Steinberger（@steipete）**，PSPDFKit 创始人，2025 年底推出 Clawdbot，后更名为 OpenClaw。
- **传播与规模**：开源后迅速在开发者社区传播，单日 GitHub Star 破万、总星数达数十万；Mac mini 一度因「跑 Clawdbot 24/7」被带火。
- **开发节奏**：The Pragmatic Engineer 等报道提到，Peter 在 2026 年 1 月单月提交超过 **6600+ commits**，并明确提到其开发流程中**大量使用 AI Agent**（如 Claude Code、Cursor 等）来提速迭代。
- **「100% AI 开发」**：有中文报道（如富途等）以「开源项目 Clawdbot 爆火，开发者爆料开发内幕：**100% AI 开发**」为题，指向项目在开发过程中**高度依赖 AI 辅助写代码**，而非传统手写每一行。

### 2.2 结论（综合新闻与项目形态）

| 问题 | 结论 |
|------|------|
| 是否借助 AI 来写？ | **是**。多方报道与作者本人信息表明，开发过程中**大量借助 AI**（Claude Opus、AI 编程 Agent 等）进行代码生成与迭代。 |
| 是否「100% AI」？ | 报道中有「100% AI 开发」的说法，更准确的理解是：**绝大部分代码在 AI 辅助下完成**，作者负责设计、评审、集成与发布，而非完全无人参与。 |
| 如何「编写完成」？ | 在「本地优先、多渠道、可扩展」的设计下，通过 **TypeScript 主仓 + 多端客户端 + 社区贡献** 迭代完成；AI 用于加速实现与修 bug，文档与架构仍由人主导。 |

---

## 三、Skills 的作用

### 3.1 定义与定位

**Skills（技能）** 是 OpenClaw 里**教 Agent 如何使用工具、完成某类任务**的**文档型扩展**。  
每个技能是一个**目录**，内含 **SKILL.md**（Markdown + YAML frontmatter），遵循 **AgentSkills 规范**，与 Pi-coding-agent 兼容。

### 3.2 主要作用

| 作用 | 说明 |
|------|------|
| **描述能力** | 用 `name`、`description` 告诉模型「这个技能能做什么」，便于模型在对话中**选择**是否使用。 |
| **注入系统提示** | 加载后的技能会以「可用技能列表」形式注入 Agent 的 system prompt；模型先扫描述，再决定是否用 **Read** 工具读对应 SKILL.md 全文。 |
| **约束执行方式** | SKILL.md 正文写清「如何做」（如调哪个 CLI、请求哪个 API、用哪个脚本），模型按文档执行，减少乱试。 |
| **环境与依赖** | 通过 frontmatter 的 `metadata.openclaw` 声明 `requires.bins`、`requires.env`、`os`、`install` 等，网关在**加载时过滤**不满足条件的技能，并可提示安装方式。 |
| **斜杠命令** | 可将技能暴露为用户斜杠命令（如 `/apple-notes`），`user-invocable`、`command-dispatch` 等控制是否从模型提示中排除、是否直接派发到工具。 |

### 3.3 加载位置与优先级（与代码一致）

- **bundled**：随安装包发布（仓库 `skills/`）
- **managed**：`~/.openclaw/skills`
- **workspace**：`<workspace>/skills`（每个 Agent 工作区可不同）

**优先级**：workspace > managed > bundled；同名时高优先级覆盖低优先级。  
还可通过 `skills.load.extraDirs` 配置额外目录（优先级最低）。

### 3.4 与「工具」的关系

- **Tools**：实际可调用的函数（Read、Write、Exec、Browser 等），由核心 + 插件注册。
- **Skills**：不直接实现代码，而是**说明**在什么场景、按什么步骤使用这些工具；模型通过「读 SKILL.md → 按说明调工具」完成技能所描述的任务。

---

## 四、插件（Plugin）如何开发

### 4.1 插件是什么

插件是**代码型扩展**：一个**目录或 npm 包**，包含 **openclaw.plugin.json**（manifest）和**入口 TS/JS**，在网关启动时由 **jiti** 动态加载，并执行 `register(api)`，通过 **OpenClawPluginApi** 注册各类能力。

### 4.2 必备结构

```
my-plugin/
├── openclaw.plugin.json   # 必须：id、configSchema 等
├── index.ts               # 或 package.json 里 openclaw.extensions 指向的入口
└── (其他源码/资源)
```

**openclaw.plugin.json 最少要有的字段**（与源码 `plugins/manifest.ts` 一致）：

```json
{
  "id": "my-plugin",
  "configSchema": { "type": "object", "additionalProperties": false },
  "name": "My Plugin",
  "description": "可选说明",
  "version": "1.0.0"
}
```

还可选：`kind`（如 `"memory"`）、`channels`、`providers`、`skills`（该插件提供的技能目录列表）、`uiHints` 等。

### 4.3 注册方式（结合官方文档）

插件可导出**函数**或**带 register 的对象**：

```ts
// 方式一：导出函数
export default function register(api: OpenClawPluginApi) {
  api.registerTool(/* ... */);
  api.registerChannel({ plugin: myChannel });
}

// 方式二：导出对象
export default {
  id: "my-plugin",
  name: "My Plugin",
  configSchema: { /* ... */ },
  register(api: OpenClawPluginApi) {
    api.registerTool(/* ... */);
  },
};
```

**常用 API**（均在 `api` 上）：

| API | 作用 |
|-----|------|
| `api.registerTool(tool, opts?)` | 为 Agent 注册工具（可多个），供模型调用 |
| `api.registerChannel({ plugin })` | 注册一个新渠道（如新 IM 平台） |
| `api.registerHook(events, handler, opts?)` | 注册生命周期/事件钩子 |
| `api.registerGatewayMethod(method, handler)` | 注册网关 RPC 方法 |
| `api.registerCommand({ name, description, handler })` | 注册斜杠命令（不经过模型，直接执行） |
| `api.registerProvider(provider)` | 注册模型提供商（OAuth/API Key 等） |
| `api.registerCli(registrar, opts?)` | 注册 CLI 子命令 |
| `api.registerService({ id, start, stop? })` | 注册后台服务 |

### 4.4 发现与加载（与代码一致）

网关按以下顺序扫描插件：

1. **config**：`plugins.load.paths` 指定的文件或目录  
2. **workspace**：`<workspace>/.openclaw/extensions/*.ts` 或 `*/index.ts`  
3. **global**：`~/.openclaw/extensions/*.ts` 或 `*/index.ts`  
4. **bundled**：OpenClaw 自带的 `extensions/*`（默认关闭，需在 config 里 enable）

安装官方插件示例：`openclaw plugins install @openclaw/voice-call`，然后重启网关，在 `plugins.entries.<id>.config` 下配置。

### 4.5 开发新渠道插件（摘要）

若要新增一个「消息渠道」（类似 Telegram/WhatsApp）：

1. 在 manifest 或 package 的 `openclaw.channel` 里定义 `id`、`label`、`docsPath`、`blurb` 等。
2. 实现 `config.listAccountIds`、`config.resolveAccount`，以及 `capabilities`（chatTypes 等）、`outbound.deliveryMode`、`outbound.sendText` 等适配器。
3. 在 `register(api)` 里调用 `api.registerChannel({ plugin: myChannel })`。
4. 用户配置写在 `channels.<id>` 下（如 `channels.acmechat.accounts.default.token`）。

详见官方文档：[Plugins](https://docs.clawd.bot/tools/plugin)、[Write a new messaging channel](https://docs.clawd.bot/tools/plugin#write-a-new-messaging-channel-step‑by‑step)。

### 4.6 与 Skills 的关系

- 插件可以在 **openclaw.plugin.json** 里通过 **skills** 字段列出自己提供的技能目录（相对插件根目录），这些目录下的 SKILL.md 会参与统一的技能加载与优先级规则。
- 即：**插件既可以提供「代码能力」（tools、channel、RPC），也可以提供「文档能力」（skills）**。

---

## 五、小结

| 主题 | 要点 |
|------|------|
| **技术栈** | TypeScript 为主，Node.js ≥22，pi-agent-core/pi-coding-agent 为 Agent 内核，grammy/bolt/baileys 等为渠道，Swift/Kotlin 为原生端。 |
| **如何完成** | 在明确架构与产品方向下，通过高迭代（单月 6600+ commits 等）与社区贡献完成；**开发过程大量借助 AI 写代码**，有报道称「100% AI 开发」，理解为「高度 AI 辅助」更准确。 |
| **Skills 作用** | 用 SKILL.md 描述「做什么、怎么做」，注入 system prompt，供模型选择并按文档调工具；支持依赖/环境过滤与斜杠命令。 |
| **插件开发** | 提供 openclaw.plugin.json + 入口 TS/JS，在 register(api) 里用 registerTool/registerChannel/registerCommand 等扩展能力；支持渠道、工具、RPC、CLI、Skills 等。 |

---

---

## 六、Vibe Coding 证据（可直接引用）

以下均为可查证的公开来源，可作为「OpenClaw/Clawdbot 与 vibe coding、AI 辅助开发」的证据使用。

### 6.1 作者本人：Peter Steinberger 的博客与工作流

**来源**：Peter 个人博客 [The Future of Vibe Coding: Building with AI, Live and Unfiltered](https://steipete.me/posts/2025/the-future-of-vibe-coding)（2025 年 6 月）

- **标题与定位**：文章标题即 **“The Future of Vibe Coding”**，副标题为 “Building with AI, Live and Unfiltered”。文中明确说做了 **3 小时无脚本的纯 “vibe coding” 工作坊**，从想法到可运行产品。
- **原话（节选）**：  
  - *“I decided to do a live workshop: go from a raw idea to a (hopefully) working product in a few hours, **unscripted, just pure ‘vibe coding.**’”*  
  - *“I’m using **Cursor** (the AI-first IDE) and Anthropic’s **Claude Code** (their command-line AI) **pretty heavily**. My Cursor bill was already **nudging $900** for the month.”*  
  - *“Throughout this three-hour whirlwind, I was an orchestrator, a prompter, a quality checker, and a debugger-by-proxy. I wrote **zero** lines of functional code myself. **All the Swift, TypeScript, HTML, CSS, JSON configs – everything came from the AI**, guided by my prompts and the initial spec.”*
- **工具链**：用 **Gemini（AI Studio）** 写规格与迭代、**Cursor IDE**（Gemini/o3/Claude）生成代码、**Claude Code CLI** 做大规模重构与“第二双眼睛”；并自建 MCP（如 claude-code-mcp、Peekaboo、Conduit、Terminator）让 Cursor 里的 AI 能调用 Claude Code、截图、文件操作等。
- **结论**：Peter 本人**公开以 “vibe coding” 命名自己的开发方式**，并在一次工作坊中**全程不手写功能代码、全部由 AI 生成**，是直接的 vibe coding 证据。

### 6.2 开发规模与 AI Agent：The Pragmatic Engineer

**来源**：[The Pragmatic Engineer - The creator of Clawd: “I ship code”](https://newsletter.pragmaticengineer.com/p/the-creator-of-clawd-i-ship-code)

- **原话（大意）**：Peter 在 **2026 年 1 月单月做了 6,600+ commits**；从提交量看像一家公司，但“**This is one dude sitting at home**”。
- **工作方式**：**以 AI Agent 为核心**，同时跑多个 AI agent（约 3–8 个），主要用 Claude 系工具（如 gpt-5-codex）；**不再逐行读代码，而是“watch it stream by”**；由 agent 做**原子级 commit**，本人负责监控与在适当时机中断、转向。
- **结论**：OpenClaw/Clawd 的**高提交量与快速迭代，与“多 Agent + 原子提交”的 AI 驱动工作流直接相关**，可作为 vibe coding / agentic coding 的间接证据。

### 6.3 “100% AI 开发”的媒体报道

**来源**：富途等中文报道（如「开源项目 Clawdbot 爆火，开发者爆料开发内幕：**100% AI 开发**」）

- **说法**：项目开发被描述为**“100% AI 开发”**，即开发过程高度甚至全部在 AI 辅助下完成。
- **结论**：与 Peter 博客中“zero lines of functional code myself”及 Pragmatic Engineer 的 agent 工作流一致，可作为**第三方对“vibe coding / AI 全流程参与”的概括性证据**（具体比例以作者本人表述为准）。

### 6.4 社区与评论中的“vibe coding”关联

**来源**：多篇英文/中文文章将 OpenClaw/Clawdbot 与 **vibe coding** 或 **AI 生成/构建** 并列讨论，例如：

- **aicoin**：《After Clawdbot became popular... Practical Vibe Coding for Beginners in the Humanities》——将 Clawdbot 爆火与“**vibe coding 实践**”挂钩。
- **webmatrices**：《Clawdbot and vibe coding have the same flaw...》——直接将 **Clawdbot 与 vibe coding** 放在同一讨论框架下（安全与攻击面）。
- **Karpathy 的 “vibe coding” 定义**：用户用自然语言描述需求、与 AI 对话完成构建，自己更像“产品经理/客户”；OpenClaw 社区中“通过对话让机器人自我扩展”的用例与此高度吻合。

### 6.5 证据小结表

| 类型 | 来源 | 内容摘要 |
|------|------|----------|
| **作者自述** | steipete.me “The Future of Vibe Coding” | 明确用 “vibe coding” 命名；3 小时工作坊中 **zero lines of functional code myself**，全部代码由 AI 生成；重度使用 Cursor + Claude Code + Gemini。 |
| **开发规模** | The Pragmatic Engineer | 单月 **6,600+ commits**；“one dude”；多 AI agent 并行、原子 commit、本人监控。 |
| **第三方概括** | 富途等 | 开发内幕被概括为 **“100% AI 开发”**。 |
| **社区关联** | aicoin、webmatrices 等 | Clawdbot 与 **vibe coding** 被并列讨论；与“用对话/描述构建”的 vibe coding 定义一致。 |

若要**引用为“vibe coding 证据”**，可优先使用：  
① Peter 博客原文（steipete.me）中的 “vibe coding” 与 “I wrote zero lines of functional code myself”；  
② Pragmatic Engineer 的 6,600+ commits 与 AI agent 工作流描述；  
③ 中文报道中的“100% AI 开发”作为概括性佐证。

---

*文档结合开源仓库、官方文档与公开报道整理，供参考。*
