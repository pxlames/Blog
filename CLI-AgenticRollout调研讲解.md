# CLI（AgenticRollout）调研讲解

## 一、Kimi CLI 概览

文档调研的是 **Kimi CLI** 的 Agentic 工作流与 Agent 设计，核心是：在长上下文场景下如何做**上下文压缩**和**多级 Agent 协作**。

---

## 二、Workflow 设计

**核心机制：上下文窗口管理**

- 当 **上下文长度 + 预留 token**（Kimi 设为 50000）超过大模型窗口时：
  1. **先做上下文压缩**（基于 LLM + prompt 实现）
  2. **再基于压缩后的上下文做 response 生成**

**压缩时的优先级考虑：**

- Task State（任务状态）
- Errors（错误信息）
- Code Evolution（代码演进）
- 等其它对任务推进重要的信息

也就是说：Workflow 不是“无限堆上下文”，而是**先压缩、再推理**，保证在窗口内仍能保留关键信息。

---

## 三、Agent 设计：Main Agent + Sub Agent

Kimi CLI 采用 **两级 Agent**：Main Agent 和 Sub Agent，职责和工具集不同。

### 3.1 Main Agent

**职责：** 面向用户的主控 Agent，负责理解需求、拆任务、调用工具、维护整体进度。

**设计要点：**

1. **压缩规则**  
   明确哪些信息必须保留、哪些可合并、哪些可删除；对 **code / errors / discussion** 有专门处理策略。

2. **输入输出格式**  
   统一的输入输出与消息格式，便于和压缩、工具调用、Sub Agent 对接。

3. **核心逻辑三步：**
   - 基于 **thinking_effort** 模式（默认 false）、system prompt、工具集、history 生成回复；
   - **解析回复**得到 `tool_result`（要调用的工具及参数）；
   - 将 **result / results** 写回上下文，供下一轮使用。

---

### 3.2 Main Agent 的 System Prompt 设计

用 **Markdown** 编写，大致分为四块：

**Section 1：Prompt and Tool Use**

- 用户输入可能包含：代码片段、日志、文件路径、具体需求；
- 要求：**严格按用户要求执行，不做未要求的事**；
- 工具使用：必须遵循 tool 描述和参数；**鼓励多个互不干扰的 tool 并行调用**；
- 收到 tool 结果后，要决定：继续工作 / 告知用户完成或失败 / 向用户追问信息；
- 系统会通过 `<system>...</system>` 插入提示，Agent 需在下一 action 中考虑。

**Section 2：General Coding Guidelines**

- 分两种场景：
  - **从 0 构建**：理解需求 → 设计架构与实现计划 → 模块化、可维护地编码；
  - **在现有 codebase 上工作**：理解代码与需求、明确目标与基准，再动手。

**Section 3：Working Environments**

- 环境信息：OS（限制在项目目录下读写执行）、当前工作目录、时间（用于 web 搜索、文件修改参考）；
- 针对现有代码的三种工作类型：
  - **Bug fix**：看 error logs / failed tests，在 codebase 里找根因，修完后要能通过相关测试；
  - **Feature**：先设计架构，模块化、可维护，对现有代码侵入小，有测试的要补新测试；
  - **重构**：接口变化时更新所有调用处，**不改变现有逻辑**（尤其测试），只改接口变更引起的错误；
- 原则：**MINIMAL changes**，保持现有代码风格。

**Section 4：Project Information**

- 从 **Agents.md** 等读取：项目背景、结构、编码风格、用户偏好等，作为 Agent 的“项目说明书”。

---

### 3.3 Main Agent 的工具（概览）

- **Task**：把子任务交给 Sub Agent；
- **Think**：把推理过程写入 log，用于复杂推理或记忆；
- **SetTodoList**：拆解任务、跟踪进度；
- **Bash**：执行 shell 命令；
- 以及后面会说的 **File、Web** 等。

---

### 3.4 Sub Agent

**定位：** 在“子上下文”里执行 Main Agent 分配的具体任务，**上下文与 Main 隔离**。

**与 Main Agent 的差异：**

- System Prompt 与 Main 类似，但会**额外说明**：  
  “你作为子代理运行，所有‘用户’消息都来自主代理；主代理看不到你的完整上下文，只能看到你完成后的最后一条总结。”
- **必须**在最终回复里**总结做了什么、学到了什么**；若有文件编写或修改，必须在总结中列出。
- 工具集：**去掉 Task、SetTodoList**，只保留执行类工具（如 File、Bash、Web 等），避免 Sub 再拆任务。

这样做的目的：**保持主上下文简洁**，把“修代码、查资料、分析某块代码”等窄任务放到 Sub Agent，主 Agent 只关心“任务是否完成、结果是什么”。

---

## 四、Tools 设计详解

### 4.1 Task Tool（主代理委派子任务）

**作用：** Main Agent 把**具体、狭窄**的子任务交给 Sub Agent，通过 Sub Agent 的 prompt + 运行得到结果。

**设计要点：**

- **上下文隔离**：Sub Agent 有独立上下文，不会把大量中间过程、错误堆栈塞进 Main 的上下文；
- **典型用法**：
  - 代码写完了但跑不通 → 让 Sub Agent 根据错误修代码；
  - 需要查最新文档/库/API → 让 Sub Agent 做 web 搜索并整理（如 code example、API 文档）；
- **不推荐**：不要把整个 user prompt 直接丢给 Task；不要为每个 todo 项都开一个 Task；**只在“具体且狭窄”的任务**（如某个编译错误、某个具体技术问题）时用 Sub Agent；
- **多任务并行**：当用户请求里有多件**互不干扰**的事（如改多个模块、做多轮 web 查询），可以在**一次响应里发起多个 Task**，让多个 Sub Agent 并行工作，提高效率。

---

### 4.2 Bash Tool

**作用：** 在受控环境下执行 shell，用于：浏览文件系统、改文件、跑脚本、获取系统信息。

**设计要点：**

- 参数：命令内容 + 超时；内部用 **subprocess** 执行；
- 输出：以字符串返回；过长会截断；若命令失败，会通过 **system tag** 返回退出码；
- **安全与规范**：禁止交互式命令、死循环；限制文件访问和权限；
- **效率**：对常用命令类型有使用建议（文档中的 “Guidelines for efficiency”）。

---

### 4.3 File Tool（从 Bash 中拆出的专用文件工具）

把常用文件操作封装成 **MCP-style 的细粒度工具**，方便 LLM 精确调用，而不是全靠 Bash 拼命令。

**子工具包括：**

| 工具 | 作用 |
|------|------|
| **ReadFile** | 读文件，支持 `line_offset`、`n_lines`，可并行读多个文件；单文件最多 MAX_LINES（如 1000 行）、每行 MAX_LINE_LENGTH（如 2000 字符）；实现上可用 aiofiles 异步读 |
| **Glob** | 按 pattern 匹配文件，可递归子目录；参数：pattern、directory、include_dirs |
| **Grep** | 用 **ripgrepy**（ripgrep 语法）做内容过滤，参数比直接用 grep 更结构化 |
| **WriteFile** | 写文件，默认覆盖；内容过长可多次调用（先 overwrite 再 append） |
| **StrReplaceFile** | 对单个或一组字符串做替换（old→new），可仅替换第一次或全部；优先于 Bash + 手写 sed 或直接 WriteFile |
| **PatchFile** | 对**已存在**的**文本文件**应用 **diff 格式**的 patch；用 **patch_ng** 解析并应用 |

这样设计的好处：**对 LLM 更友好**——直接说“读哪几行”“在哪替换成什么”“应用这段 diff”，而不是生成一长串 bash。

---

### 4.4 Think Tool

- 把**推理过程或要记住的内容**写入 log；
- 在**复杂推理**或需要 **cache / memory** 时使用，便于后续步骤或压缩时保留“为什么这么做”。

---

### 4.5 SetTodoList Tool

- 用于**分解任务 + 跟踪进度**；
- 每个子项有状态：Pending / In Progress / Done；完成一个 subtask 就更新对应项。

**何时不用：**

- 用户只是简单问一个问题；
- 任务只需很少几步或很少几次 tool call；
- 用户指令已经非常具体，按步骤做即可。

避免**滥用 Todo** 导致任务列表膨胀、上下文变复杂。

---

### 4.6 Web Tool

- 通过 Moonshot API 做**搜索**；
- 支持按 **URL** 拉取页面内容；
- 常与 Task 配合：让 Sub Agent 查资料、抓取内容，再汇总给 Main Agent。

---

## 五、Kimi CLI 的设计亮点（小结）

1. **上下文管理**  
   用 **压缩优先级**（Task State、Errors、Code Evolution 等）控制什么保留、什么合并或删除，避免长上下文爆窗。

2. **两级 Agent**  
   **Main Agent** 管整体目标与用户沟通；**Sub Agent** 做具体、狭窄的子任务（修代码、查资料、分析某块代码），**上下文隔离**，主上下文保持干净。

3. **Task 的用法**  
   不简单“为每个 todo 开一个 Task”，而是**多任务并行**：多个独立子任务一次下发多个 Task；且仅对**具体、狭窄**的问题使用 Sub Agent。

4. **File 工具独立于 Bash**  
   把 ReadFile、Glob、Grep、Write、StrReplace、Patch 做成独立工具，**对 LLM 更友好**，调用更精确、可组合。

5. **Todo 使用克制**  
   用 **SetTodoList** 简洁地跟踪 SWE 任务进度，但在简单、步骤少的场景下**不用**，避免上下文噪音。

6. **System Prompt 分层清晰**  
   从“工具使用规范”到“编码原则”“环境与项目信息”分层写进 Markdown，便于维护和迭代。

---

整体上，这份调研把 Kimi CLI 的 **Agentic Rollout** 拆解为：**Workflow（压缩 + 生成）→ 双 Agent 分工 → 工具集设计（Task/Bash/File/Think/Todo/Web）**，适合作为“如何设计一个可用的 CLI Agent 系统”的参考。
