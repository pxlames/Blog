# OpenClaw 项目代码讲解（覆盖 90%+ 核心）

本文基于 OpenClaw 源码仓库，按模块梳理整体架构与核心流程，**结合关键代码与类型定义**，便于对照源码阅读与二次开发。

---

## 一、仓库总览与入口

### 1.1 顶层目录

| 目录/文件 | 作用 |
|-----------|------|
| **src/** | 主逻辑：TypeScript 后端（网关、Agent、渠道、配置等） |
| **extensions/** | 渠道/能力扩展：每个子目录一个插件（telegram、discord、slack、whatsapp、feishu、imessage 等），通过 `api.registerChannel()` 注册 |
| **skills/** | 内置技能：每个子目录一个 `SKILL.md`（如 apple-notes、local-places、github），供 Agent 按描述调用 |
| **apps/** | 原生客户端：macOS (Swift)、iOS、Android (Kotlin) 等 |
| **ui/** | Web Control UI：前端资源 |
| **docs/** | 文档站（Mint 等） |
| **openclaw.mjs** | CLI 入口脚本（见 `package.json` bin） |
| **scripts/** | 构建、测试、协议生成等脚本 |

### 1.2 技术栈与依赖

- **运行时**：Node.js ≥ 22，ESM。
- **核心依赖**：`@mariozechner/pi-agent-core` / `pi-coding-agent` / `pi-ai`（Agent 与工具）、`commander`（CLI）、`express`/`ws`（网关 HTTP/WS）、`grammy`（Telegram）、`@slack/bolt`、`@whiskeysockets/baileys`（WhatsApp）等。
- **构建**：tsdown、rolldown 等，产出 `dist/`，CLI 通过 `node scripts/run-node.mjs` 间接跑 `dist` 或源码。

### 1.3 进程入口链（结合代码）

入口调用链：

```
openclaw (bin) → src/entry.ts → cli/run-main.ts runCli(argv) → buildProgram() + program.parseAsync()
```

**`src/entry.ts`** 开头：设置进程名、环境与 ExperimentalWarning 抑制，必要时 respawn 子进程再退出。

```ts
// src/entry.ts（节选）
process.title = "openclaw";
installProcessWarningFilter();
normalizeEnv();
// ...
if (!ensureExperimentalWarningSuppressed()) {
  const parsed = parseCliProfileArgs(process.argv);
  // ...
  import("./cli/run-main.js")
    .then(({ runCli }) => runCli(process.argv))
    .catch((error) => { /* ... */ });
}
```

**`src/cli/run-main.ts`**：先 `tryRouteCli(argv)` 做快速路由；否则 `buildProgram()` 得到 Commander 实例，注册插件 CLI（`registerPluginCliCommands(program, loadConfig())`），再 `program.parseAsync(parseArgv)`。

**`src/cli/program/build-program.ts`**：构建主程序。

```ts
// src/cli/program/build-program.ts
export function buildProgram() {
  const program = new Command();
  const ctx = createProgramContext();
  configureProgramHelp(program, ctx);
  registerPreActionHooks(program, ctx.programVersion);
  registerProgramCommands(program, ctx, argv);
  return program;
}
```

子命令在 **`cli/program/command-registry.js`** 等处注册，包括：`gateway`、`agent`、`channels`、`onboard`、`cron`、`skills`、`plugins`、`memory`、`dashboard`、`doctor`、`update` 等。

---

## 二、配置系统

### 2.1 配置路径与 IO（结合代码）

**`src/config/paths.ts`**：状态目录默认 `~/.openclaw`，可通过 `OPENCLAW_STATE_DIR` 覆盖；兼容旧目录 `.clawdbot` 等。

```ts
// src/config/paths.ts（节选）
const NEW_STATE_DIRNAME = ".openclaw";
const CONFIG_FILENAME = "openclaw.json";

export function resolveStateDir(
  env: NodeJS.ProcessEnv = process.env,
  homedir: () => string = envHomedir(env),
): string {
  const override = env.OPENCLAW_STATE_DIR?.trim() || env.CLAWDBOT_STATE_DIR?.trim();
  if (override) {
    return resolveUserPath(override, env, effectiveHomedir);
  }
  const newDir = newStateDir(effectiveHomedir);
  // 若已存在 ~/.openclaw 则用新目录，否则回退到 legacy 目录
  // ...
  return newDir;
}
```

**`config/io.ts`**：`loadConfig()` 读 `openclaw.json`（JSON5），`writeConfigFile()` 写回；**config/config.ts** 对外导出 `loadConfig`、`migrateLegacyConfig`、`validateConfigObject` 等。

### 2.2 配置类型（OpenClawConfig）

**`src/config/types.openclaw.ts`** 定义顶层类型，例如：

```ts
// src/config/types.openclaw.ts（节选）
export type OpenClawConfig = {
  meta?: { lastTouchedVersion?: string; lastTouchedAt?: string };
  auth?: AuthConfig;
  agents?: AgentsConfig;      // list, defaults, bindings
  channels?: ChannelsConfig; // 各渠道 enable、allowFrom、mentionPatterns 等
  plugins?: PluginsConfig;   // enable、loadPaths、slots.memory
  skills?: SkillsConfig;      // load.extraDirs、watch、entries
  session?: SessionConfig;
  models?: ModelsConfig;
  memory?: MemoryConfig;
  gateway?: GatewayConfig;
  cron?: CronConfig;
  hooks?: HooksConfig;
  browser?: BrowserConfig;
  approvals?: ApprovalsConfig;
  // ...
};
```

校验在 **zod-schema.ts** 及 `zod-schema.*.ts` 中完成；插件参与时用 `validateConfigObjectWithPlugins`。

---

## 三、网关（Gateway）

### 3.1 启动入口与职责

- **commands/gateway.ts**（或等价入口）：调用 **gateway/server.impl.ts** 的 `startGateway()`（或类似导出），传入 `bind`、`host`、`controlUi` 等选项。
- **server.impl.ts** 是网关主控：
  - 加载配置、解析运行时配置（`resolveGatewayRuntimeConfig`）、创建运行时状态（`createGatewayRuntimeState`）。
  - 加载插件（`loadGatewayPlugins`）、注册技能变更监听（`registerSkillsChangeListener`）、初始化子 Agent 注册表（`initSubagentRegistry`）。
  - 创建渠道管理器（`createChannelManager`）、注册 WS/HTTP 处理器（`attachGatewayWsHandlers`）、注册 RPC 方法列表（`listGatewayMethods`、`coreGatewayHandlers`）、注册插件提供的 gateway methods。
  - 启动 Cron（`buildGatewayCronService`）、心跳/维护定时器（`startGatewayMaintenanceTimers`）、Discovery（Bonjour/Tailscale 等）、Control UI 资源、TLS（若启用）。
  - 启动 Sidecars：Gmail watcher、Browser control、Plugin services、Internal hooks（`loadInternalHooks`）等（见 **server-startup.ts**）。
  - 最后启动各 channel 的 monitor（`startChannels`）。

**server.impl.ts** 中网关主控的类型与侧翼启动示意：

```ts
// gateway/server.impl.ts（节选）
export type GatewayServer = {
  close: (opts?: { reason?: string; restartExpectedMs?: number | null }) => Promise<void>;
};

export type GatewayServerOptions = {
  bind?: GatewayBindMode;  // loopback | lan | tailnet | auto
  host?: string;
  controlUi?: boolean;
  // ...
};
// 内部会：loadConfig、loadGatewayPlugins、registerSkillsChangeListener、
// createChannelManager、attachGatewayWsHandlers、coreGatewayHandlers、
// buildGatewayCronService、startGatewaySidecars（Gmail/Browser/Hooks）、startChannels
```

网关本质是**常驻进程**：提供 WebSocket + HTTP 的 RPC 层，统一处理聊天、会话、Agent 调用、配置、Cron、节点发现等。

### 3.2 RPC 与 HTTP

- **server-methods-list.ts**：列出所有 RPC 方法名（如 `chat/run`、`sessions/list`、`config/patch`、`cron/list`、`skills/snapshot` 等）。
- **server-methods/**：每个方法一个模块，例如：
  - **chat.ts**：处理 `chat/run`，解析 session、调用 auto-reply 的 `getReplyFromConfig`，流式或一次性返回。
  - **agent.ts**：Agent 相关 RPC（列表、默认等）。
  - **sessions.ts**：会话列表、当前会话等。
  - **config.ts**：读配置、patch 配置。
  - **cron.ts**：Cron 任务的增删改查。
  - **skills.ts**：技能快照、安装状态等。
  - **exec-approval.ts**：敏感执行的审批流。
- **server-http.ts** / **server-ws-runtime**：将 HTTP 请求或 WS 消息路由到上述方法，并做认证、限流等。

### 3.3 会话与路由（结合代码）

**`src/routing/resolve-route.ts`**：根据 channel、accountId、peer、guildId/teamId 解析出要用的 agent 和 sessionKey；绑定来自 `agents.bindings`。

```ts
// src/routing/resolve-route.ts（类型与入口）
export type ResolveAgentRouteInput = {
  cfg: OpenClawConfig;
  channel: string;
  accountId?: string | null;
  peer?: RoutePeer | null;   // { kind: ChatType, id: string }
  parentPeer?: RoutePeer | null;
  guildId?: string | null;
  teamId?: string | null;
};

export type ResolvedAgentRoute = {
  agentId: string;
  channel: string;
  accountId: string;
  sessionKey: string;
  mainSessionKey: string;
  matchedBy: "binding.peer" | "binding.channel" | "binding.account" | "default" | /* ... */;
};

export function resolveAgentRoute(input: ResolveAgentRouteInput): ResolvedAgentRoute {
  const bindings = listBindings(input.cfg).filter((binding) => {
    if (!matchesChannel(binding.match, channel)) return false;
    return matchesAccountId(binding.match?.accountId, accountId);
  });
  // 按 peer / guild / team / account / channel 优先级选 binding，得到 agentId
  // 再 buildAgentSessionKey(...) 得到 sessionKey、mainSessionKey
}
```

**`routing/session-key.ts`**：`buildAgentSessionKey`、`buildAgentPeerSessionKey` 等构造 `sessionKey`（如 `main`、`dm:telegram:123`）。**config/sessions/** 负责会话目录、transcript 路径与 store 读写；**session-utils.ts** 在网关侧加载会话条目。

---

## 四、渠道（Channels）与扩展（Extensions）

### 4.1 渠道注册与发现

- **channels/registry.ts**：定义 `CHAT_CHANNEL_ORDER`（telegram、whatsapp、discord、googlechat、slack、signal、imessage 等）及每个 channel 的 `ChannelMeta`（id、label、docsPath、blurb 等）。
- **channels/plugins/**：渠道的抽象接口（`ChannelPlugin`、`ChannelDock` 等），与 gateway 的 channel 管理对接。具体实现在各 **extensions/** 下。

### 4.2 扩展入口模式（结合代码）

每个渠道扩展实现一个插件对象并导出，在 `register(api)` 里注册 channel。例如 **`extensions/telegram/index.ts`**：

```ts
// extensions/telegram/index.ts
import type { OpenClawPluginApi } from "openclaw/plugin-sdk";
import { emptyPluginConfigSchema } from "openclaw/plugin-sdk";
import { telegramPlugin } from "./src/channel.js";
import { setTelegramRuntime } from "./src/runtime.js";

const plugin = {
  id: "telegram",
  name: "Telegram",
  description: "Telegram channel plugin",
  configSchema: emptyPluginConfigSchema(),
  register(api: OpenClawPluginApi) {
    setTelegramRuntime(api.runtime);
    api.registerChannel({ plugin: telegramPlugin });
  },
};

export default plugin;
```

其他渠道（discord、slack、whatsapp、feishu 等）同理：`api.registerChannel({ plugin: xxxPlugin })`，必要时带 `dock`。插件由 **plugins/loader.ts** 在网关启动时发现并加载；扩展目录通过 **plugins/discovery** 或 package 的 `openclaw.extensions` 被扫描。渠道插件提供登录/登出、收发消息、typing、媒体等；网关收到消息后经 **resolveAgentRoute** 得到 `agentId`/`sessionKey`，再进入自动回复流程。

---

## 五、自动回复与 Agent 执行

### 5.1 从消息到回复的入口（结合代码）

渠道拼出 `MsgContext` 后调用 **`auto-reply/reply/get-reply.ts`** 的 `getReplyFromConfig`。该函数是「消息 → 回复」的核心入口：

```ts
// src/auto-reply/reply/get-reply.ts（节选）
export async function getReplyFromConfig(
  ctx: MsgContext,
  opts?: GetReplyOptions,
  configOverride?: OpenClawConfig,
): Promise<ReplyPayload | ReplyPayload[] | undefined> {
  const cfg = configOverride ?? loadConfig();
  const agentSessionKey = targetSessionKey || ctx.SessionKey;
  const agentId = resolveSessionAgentId({ sessionKey: agentSessionKey, config: cfg });
  const mergedSkillFilter = mergeSkillFilters(opts?.skillFilter, resolveAgentSkillsFilter(cfg, agentId));
  const { defaultProvider, defaultModel, aliasIndex } = resolveDefaultModel({ cfg, agentId });
  let provider = defaultProvider, model = defaultModel;
  if (opts?.isHeartbeat) {
    // 使用 heartbeat 专用 model
    const heartbeatRef = resolveModelRefFromString({ raw: agentCfg?.heartbeat?.model ?? "", ... });
    if (heartbeatRef) { provider = heartbeatRef.ref.provider; model = heartbeatRef.ref.model; }
  }
  const workspaceDirRaw = resolveAgentWorkspaceDir(cfg, agentId) ?? DEFAULT_AGENT_WORKSPACE_DIR;
  const workspace = await ensureAgentWorkspace({ dir: workspaceDirRaw, ensureBootstrapFiles: ... });
  const workspaceDir = workspace.dir;
  // ...
  const finalized = finalizeInboundContext(ctx);
  await applyMediaUnderstanding({ ... });
  // 解析 directive、调用 runPreparedReply → PI Agent 跑一轮
}
```

流程概括：按 `sessionKey` 解析 `agentId` → 解析 model（含 heartbeat）→ `ensureAgentWorkspace`（BOOTSTRAP、SOUL、USER 等）→ `finalizeInboundContext`（链接/媒体理解）→ 解析 directive → **get-reply-run.ts** 的 `runPreparedReply` 内部调用 agents 的「跑一轮 Agent」。

### 5.2 Agent 执行（PI Embedded）

- **agents/pi-embedded.ts**：对外暴露 `runEmbeddedPiAgent`、`queueEmbeddedPiMessage`、`compactEmbeddedPiSession` 等；实际实现在 **pi-embedded-runner**。
- **agents/pi-embedded-runner**：负责构造 PI Agent 的 run 参数（model、tools、system prompt、session 历史等），调用 `@mariozechner/pi-coding-agent`（或 pi-agent-core）跑一轮对话，处理流式输出、compact、abort。
- **commands/agent.ts** 的 `agentCommand()`：CLI 的 `openclaw agent --message "..."` 会解析 session/agent、加载 workspace、构建 skill snapshot、调用 `runEmbeddedPiAgent` 或 `runCliAgent`，并把结果通过 `deliverAgentCommandResult` 发到指定 channel。

因此，无论是「网关收到聊天消息」还是「CLI 发一条 agent 消息」，最终都会落到「在某个 workspace 上、用某套 tools + system prompt 跑一次 PI Agent」。

### 5.3 System Prompt 与 Skills 注入（结合代码）

**`src/agents/system-prompt.ts`** 中的 **buildSkillsSection** 把「可用技能」描述注入系统提示，并约定「先选一个 skill，再用 Read 读其 SKILL.md」：

```ts
// src/agents/system-prompt.ts（节选）
function buildSkillsSection(params: {
  skillsPrompt?: string;
  isMinimal: boolean;
  readToolName: string;
}) {
  if (params.isMinimal) return [];
  const trimmed = params.skillsPrompt?.trim();
  if (!trimmed) return [];
  return [
    "## Skills (mandatory)",
    "Before replying: scan <available_skills> <description> entries.",
    `- If exactly one skill clearly applies: read its SKILL.md at <location> with \`${params.readToolName}\`, then follow it.`,
    "- If multiple could apply: choose the most specific one, then read/follow it.",
    "- If none clearly apply: do not read any SKILL.md.",
    "Constraints: never read more than one skill up front; only read after selecting.",
    trimmed,
    "",
  ];
}
```

`skillsPrompt` 来自 **agents/skills.js** 的 `buildWorkspaceSkillSnapshot`，其背后是 **agents/skills/workspace.ts** 的 `loadSkillEntries`（见下节）。

---

## 六、Skills 与 Plugins 两套扩展

### 6.1 Skills（文档型技能，结合代码）

**定义**：每个技能是一个目录，内含 **SKILL.md**（Markdown + YAML frontmatter）。例如 **`skills/apple-notes/SKILL.md`** 开头：

```yaml
---
name: apple-notes
description: Manage Apple Notes via the `memo` CLI on macOS (create, view, edit, delete, search...)
homepage: https://github.com/antoniorodr/memo
metadata:
  {
    "openclaw": {
      "emoji": "📝",
      "os": ["darwin"],
      "requires": { "bins": ["memo"] },
      "install": [{ "id": "brew", "kind": "brew", "formula": "antoniorodr/memo/memo", "bins": ["memo"], "label": "Install memo via Homebrew" }]
    }
  }
---
# Apple Notes CLI
Use `memo notes` to ...
```

**加载**：**`src/agents/skills/workspace.ts`** 的 `loadSkillEntries` 从多处目录扫描并合并，**优先级**：extra < bundled < managed < workspace（后者覆盖同名）。

```ts
// src/agents/skills/workspace.ts（节选）
function loadSkillEntries(workspaceDir: string, opts?: { config?: OpenClawConfig; managedSkillsDir?: string; bundledSkillsDir?: string }): SkillEntry[] {
  const loadSkills = (params: { dir: string; source: string }): Skill[] => {
    const loaded = loadSkillsFromDir(params);  // @mariozechner/pi-coding-agent
    return Array.isArray(loaded) ? loaded : (loaded?.skills ?? []);
  };
  const managedSkillsDir = opts?.managedSkillsDir ?? path.join(CONFIG_DIR, "skills");
  const workspaceSkillsDir = path.join(workspaceDir, "skills");
  const bundledSkillsDir = opts?.bundledSkillsDir ?? resolveBundledSkillsDir();
  const bundledSkills = bundledSkillsDir ? loadSkills({ dir: bundledSkillsDir, source: "openclaw-bundled" }) : [];
  const managedSkills = loadSkills({ dir: managedSkillsDir, source: "openclaw-managed" });
  const workspaceSkills = loadSkills({ dir: workspaceSkillsDir, source: "openclaw-workspace" });
  const merged = new Map<string, Skill>();
  // Precedence: extra < bundled < managed < workspace
  for (const skill of [...extraSkills, ...bundledSkills, ...managedSkills, ...workspaceSkills])
    merged.set(skill.name, skill);
  return Array.from(merged.values()).map((skill) => ({ skill, frontmatter: parseFrontmatter(...), metadata: resolveOpenClawMetadata(...), invocation: ... }));
}
```

**bundled-dir.ts** 解析内置 `skills/` 路径（包根或可执行文件同级）；**refresh.ts** 负责变更刷新与 `getSkillsSnapshotVersion`。使用方式：模型根据 system prompt 中的技能描述选中一个 skill，用 **Read** 读对应 `SKILL.md` 再按文档执行（可配 `scripts/` 如 Python/Shell）。

### 6.2 Plugins（代码型插件，结合代码）

**Manifest 定义**：**`src/plugins/manifest.ts`** 规定插件目录下要有 **openclaw.plugin.json**，并定义加载结果类型：

```ts
// src/plugins/manifest.ts（节选）
export const PLUGIN_MANIFEST_FILENAME = "openclaw.plugin.json";

export type PluginManifest = {
  id: string;
  configSchema: Record<string, unknown>;
  kind?: PluginKind;           // 如 "memory"
  channels?: string[];
  providers?: string[];
  skills?: string[];          // 该插件提供的 skill 目录名列表
  name?: string;
  description?: string;
  version?: string;
  uiHints?: Record<string, PluginConfigUiHint>;
};

export type PluginManifestLoadResult =
  | { ok: true; manifest: PluginManifest; manifestPath: string }
  | { ok: false; error: string; manifestPath: string };

export function loadPluginManifest(rootDir: string): PluginManifestLoadResult {
  const manifestPath = resolvePluginManifestPath(rootDir);
  if (!fs.existsSync(manifestPath))
    return { ok: false, error: `plugin manifest not found: ${manifestPath}`, manifestPath };
  const raw = JSON.parse(fs.readFileSync(manifestPath, "utf-8"));
  // 校验 id、configSchema，解析 kind/name/description/channels/providers/skills...
  return { ok: true, manifest: { id, configSchema, kind, channels, providers, skills, ... }, manifestPath };
}
```

**发现与加载**：**plugins/discovery.ts** 的 `discoverOpenClawPlugins()` 扫描 bundled、global、workspace、config 的 `plugins.loadPaths` 及 package 的 `openclaw.extensions`。**plugins/loader.ts** 的 `loadOpenClawPlugins(options)` 根据 config 做 enable/disable 与 slot 选择，用 **jiti** 动态加载入口并调用 `register(api)`；插件通过 **OpenClawPluginApi** 调用 `registerTool`、`registerHook`、`registerChannel`、`registerGatewayMethod`、`registerCommand`、`registerProvider` 等。**plugins/tools.ts** 的 `resolvePluginTools(context)` 内部调 `loadOpenClawPlugins`，收集插件 tools 与核心 tools 合并、去重、应用 allowlist 后返回。**plugins/registry.ts** 维护内存注册表供网关与 Agent 查询。

---

## 七、Agent 与工具（Tools）

### 7.1 工具来源与组装（结合代码）

**`src/agents/pi-tools.ts`** 集中创建 OpenClaw 侧 Agent 工具集，来源包括：

- **@mariozechner/pi-coding-agent**：`readTool`、`createEditTool`、`createWriteTool`、`codingTools` 等；
- **agents/bash-tools.ts**：`createExecTool`、`createProcessTool`（Shell）；
- **agents/apply-patch.ts**：`createApplyPatchTool`；
- **agents/openclaw-tools.ts**：`createOpenClawTools`（会话、子 Agent、发送等）；
- **agents/channel-tools.ts**：`listChannelAgentTools`；
- **plugins/tools.ts**：`resolvePluginTools(context)` 收集插件注册的 tools。

插件在 `register(api)` 里通过 **OpenClawPluginApi**（`src/plugins/types.ts`）注册工具与渠道：

```ts
// src/plugins/types.ts（节选）
export type OpenClawPluginApi = {
  id: string; name: string; config: OpenClawConfig; runtime: PluginRuntime; logger: PluginLogger;
  registerTool: (tool: AnyAgentTool | OpenClawPluginToolFactory, opts?: OpenClawPluginToolOptions) => void;
  registerHook: (events: string | string[], handler: InternalHookHandler, opts?: OpenClawPluginHookOptions) => void;
  registerChannel: (registration: OpenClawPluginChannelRegistration | ChannelPlugin) => void;
  registerGatewayMethod: (method: string, handler: GatewayRequestHandler) => void;
  registerCommand: (command: OpenClawPluginCommandDefinition) => void;
  registerProvider: (provider: ProviderPlugin) => void;
  // ...
};
```

再经 **tool-policy**、**pi-tools.policy** 做 allowlist/denylist、subagent 限制后，传给 PI Agent 的 run。

### 7.2 Read / Write / Edit 与沙箱

- **agents/pi-tools.read.ts**：`createOpenClawReadTool`、`createSandboxedReadTool` 等，限制可读路径（workspace、技能目录等）；**pi-tools.policy** 与 **tool-policy** 决定哪些工具对当前 session 开放。
- 写、编辑类工具同样有沙箱与策略，避免越权访问。

### 7.3 工作区与 Agent 作用域

- **agents/agent-scope.ts**：`resolveAgentWorkspaceDir`、`resolveAgentDir`、`resolveDefaultAgentId`、`listAgentIds`、`resolveAgentSkillsFilter` 等，把 config 与 session 映射到具体目录和 agentId。
- **agents/workspace.ts**：`ensureAgentWorkspace` 创建并维护工作区目录，写入 BOOTSTRAP、SOUL、USER、IDENTITY、HEARTBEAT 等 Markdown 文件；**hooks** 的 boot-md、session-memory 等会依赖这些文件。

---

## 八、记忆（Memory）

### 8.1 架构

- **memory/manager.ts**：记忆同步与检索的总控。从 **MemorySource**（如 MEMORY.md、memory/*.md、session transcripts）读取内容，分块、做 embedding（OpenAI/Voyage/Gemini 等），写入 **sqlite-vec** 或兼容的向量库；支持关键词（FTS）+ 向量混合检索（**hybrid.ts**）。
- **memory/embeddings.ts**：封装各厂商的 embedding API；**batch-*** 做批量请求以省成本。
- **agents/memory-search.ts**：对外提供「按 query 搜记忆」的接口，供 memory_search / memory_get 等工具调用；配置来自 `config.memory` 与 agent 级别覆盖。

### 8.2 同步与索引

- 会话 transcript 更新时（**sessions/transcript-events.ts**）可触发增量同步；**sync-memory-files.ts**、**sync-session-files.ts** 等负责把 Markdown 与 session 文件纳入索引。Manager 内部有并发与去重逻辑（如 **manager.vector-dedupe**）。

---

## 九、Hooks

### 9.1 类型与加载

- **hooks/types.ts**：定义各类 hook 事件（如 `before_agent_start`、`message_received`、`before_tool_call`、`session_start` 等）及 payload 类型。
- **hooks/loader.ts**：`loadInternalHooks(cfg, workspaceDir)` 从配置与目录发现 hook 实现（如 **hooks/workspace.ts** 的 `loadWorkspaceHookEntries`），按 HOOK.md 与 config 过滤后动态加载并 **registerInternalHook**。
- **hooks/internal-hooks.ts**：维护注册表，提供 `triggerInternalHook`、`createInternalHookEvent`；网关与 Agent 在关键节点触发对应 hook。

### 9.2 内置 Hooks

- **hooks/bundled/**：如 soul-evil（安全/内容策略）、session-memory、command-logger、boot-md 等，随仓库分发，在 workspace 或 managed 目录可覆盖。

---

## 十、Cron 与 Heartbeat

### 10.1 Cron

- **config/types.cron.ts**：定义 cron 任务结构（name、schedule、message、delivery 等）。
- **gateway/server-cron.ts**：`buildGatewayCronService` 使用 **croner** 按配置调度；到点后构造「发送给 Agent 的消息」或系统事件（如 `system-event`），通过 **cron/isolated-agent/run.ts** 在隔离上下文中跑一次 Agent（`runEmbeddedPiAgent`），再根据 **cron/delivery.ts** 的 `resolveCronDeliveryPlan` 把结果发到指定 channel（如 WhatsApp、Telegram）。

### 10.2 Heartbeat

- **infra/heartbeat-runner.ts**：按配置间隔（如 30 分钟）读取工作区中的 **HEARTBEAT.md**，检查待办、邮件摘要、日历等，生成一段「心跳消息」交给 Agent 跑一轮；若需要提醒用户则通过现有 channel 发送。可见「主动推送」是由 Cron + Heartbeat 驱动的。

---

## 十一、Daemon 与 CLI 子命令

### 11.1 Daemon

- **daemon/launchd.ts**（macOS）：生成并管理 LaunchAgent plist，使网关以服务形式在后台运行；**daemon/paths.ts** 解析 state dir、日志路径等。
- **daemon/systemd**（Linux）、**daemon/schtasks**（Windows）：同类逻辑，保证 `openclaw gateway` 可被注册为系统服务并开机自启。

### 11.2 典型子命令

- **gateway**：启动网关（见第三节）。
- **agent**：发一条消息到指定 session/agent，并可选交付到 channel（见 5.2）。
- **channels**：列出/登录/登出渠道（如 `channels login telegram`）。
- **onboard**：首次配置向导（**wizard/onboarding.ts**），写 config、创建 workspace、配对渠道等。
- **cron**：Cron 任务的增删改查（与 server-methods/cron 对应）。
- **skills**：技能列表、安装、同步（**agents/skills-install.ts**、**skills-status.ts**）。
- **plugins**：插件列表、enable/disable、sync（**plugins/commands.ts**、**plugins/install.ts**）。
- **memory**：记忆索引/搜索相关 CLI。
- **doctor**：诊断配置与环境（**security/audit.ts** 等）。
- **dashboard**：打开本地 Control UI 或 TUI（**tui/**）。

---

## 十二、安全与审批

- **gateway/server-methods/exec-approval.ts**：敏感操作（如执行任意 Shell）可要求「审批」；网关暴露审批接口，前端或用户确认后才真正执行。
- **config/types.approvals.ts**：审批相关配置。
- **security/audit.ts**：安全审计与 `openclaw doctor` 的检查项（暴露的端口、allowFrom 等）。

---

## 十三、小结：核心数据流与文件索引

| 场景 | 主流程涉及文件 |
|------|----------------|
| 用户发一条聊天消息 | extensions/* → gateway channel monitor → routing/resolve-route → auto-reply/get-reply.ts → get-reply-run → pi-embedded-runner → agents/pi-tools + plugins/tools → 模型 → 回复写回 channel |
| 配置加载 | config/paths.ts, config/io.ts, config/config.ts, config/types.*.ts |
| 网关启动 | gateway/server.impl.ts, server-startup.ts, server-methods/*, server-ws-runtime, server-http |
| 技能列表与注入 | agents/skills/workspace.ts, agents/skills/refresh.ts, agents/system-prompt.ts, skills/*/SKILL.md |
| 插件加载与工具 | plugins/loader.ts, plugins/discovery.ts, plugins/manifest.ts, plugins/tools.ts, extensions/*/index.ts |
| 会话与路由 | routing/resolve-route.ts, routing/session-key.ts, config/sessions/* |
| 记忆检索 | memory/manager.ts, memory/embeddings.ts, agents/memory-search.ts |
| Cron/Heartbeat | gateway/server-cron.ts, cron/isolated-agent/run.ts, infra/heartbeat-runner.ts |

以上覆盖了 OpenClaw 的入口、配置、网关、渠道、自动回复与 Agent 执行、Skills 与 Plugins、工具与工作区、记忆、Hooks、Cron/Heartbeat、Daemon 及安全等绝大部分核心路径。文中**文件路径均相对于仓库根目录 `openclaw/`**（即 `src/`、`extensions/`、`skills/` 等），可直接在本地仓库中搜索对应符号或文件名对照阅读与二次开发。
