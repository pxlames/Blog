# Pipeline CI 总结（GitHub Actions）

基于当前仓库的 GitHub Actions 配置整理的流水线结构与职责说明。

---

## 一、触发与并发

- **触发**：`push` / `pull_request` 到 `main` 分支时运行。
- **并发**：同一 ref 下新运行会取消未完成的旧运行（`concurrency.group: pipeline-${{ github.ref }}`，`cancel-in-progress: true`）。
- **环境变量**：`CARGO_TERM_COLOR`、`BENCH_VERBOSE`、`LOADGEN_WARN` 等，用于统一构建/测试输出与告警行为。

---

## 二、Job 依赖关系（概览）

```
                    lint
                   /  |  \  \
                  /   |   \  \
            build  unit  images  bench_image  codeql  coverage
              |     |      |         |
              |     |      +----+----+
              |     |           |
         e2e_binary  |      e2e_docker
              |     |           |
              |     |      bench (standalone / system)
              |     |           |
              |     |      bench_report
              |     |           |
              +-----+-----------+--------+
                            |
                        summary
```

- **入口**：`lint` 是唯一无依赖的 job，其余均直接或间接依赖 `lint`。
- **build**、**unit**、**images**、**bench_image**、**codeql**、**coverage** 均 `needs: [lint]`。
- **e2e_binary** 依赖 `build`（需要 release 二进制）。
- **e2e_docker** 依赖 `images` + `build`（需要镜像 + 二进制）。
- **bench** 依赖 `images`、`bench_image`、`build`。
- **bench_report** 依赖 `bench`。
- **summary** 依赖 lint / build / unit / e2e_binary / e2e_docker / bench_report（不包含 codeql、coverage），用于最终汇总。

---

## 三、各 Job 职责简述

| Job | 作用 | 依赖 | 说明 |
|-----|------|------|------|
| **lint** | 代码风格与静态检查 | 无 | `make fmt-check`、`cargo clippy`（全 workspace、all-targets、all-features）、`make shellcheck`；安装 OpenSSL 依赖、Rust、使用 rust-cache。 |
| **build** | 构建 release 二进制 | lint | `make binary-build` 构建 workspace 及 `pavis-benchkit`（bench-loadgen）；上传 `pavis`、`pavctl`、`pavis-relay`、`bench-loadgen`、`pavis-mock-*` 等为 `release-bins` artifact（保留 7 天）。 |
| **unit** | 单元测试 | lint | `cargo test --workspace --locked`，不依赖 build 产物。 |
| **e2e_binary** | 二进制形态 E2E | build | 矩阵 `suite: [pavis, relay, integrated]`；下载 release 二进制、加执行权限、加入 PATH，执行 `make e2e-<suite>-binary`。 |
| **images** | 构建 Docker 镜像 | lint | 矩阵构建 `pavis`、`relay`、`mock-relay`、`mock-upstream`；用 Buildx、`make docker-build IMAGE=... MODE=ci`；检查镜像存在后 `docker save` 为 tar，按镜像名上传不同 artifact（如 `img-core-pavis`、`img-e2e-mock-*`），保留 7 天。 |
| **e2e_docker** | 容器形态 E2E | images + build | 矩阵 `suite: [pavis, relay, integrated]`；下载 release 二进制 + 对应镜像 tar（`img-core-*`、`img-e2e-*`），`docker load` 后执行 `make e2e-<suite>-docker`。 |
| **bench_image** | 压测用镜像 | lint | 仅非 PR 时跑；构建 `pavis-bench-upstream` 镜像，保存为 `img-bench-upstream.tar` 并上传。 |
| **bench** | 性能压测 | images + bench_image + build | 仅非 PR；矩阵 `mode: [standalone, system]`；安装 wrk/jq/bc，system 时安装 kind/kubectl；下载二进制与镜像，load 后执行 `make bench-standalone` 或 `make bench-system`；`continue-on-error: true`，失败也做清理并上传 `bench/output/`（保留 30 天）。 |
| **bench_report** | 压测报告汇总 | bench | 仅非 PR；下载各 `bench-output-*`，`make bench-report`，将 `bench/output/report.github.md` 追加到 Job Summary。 |
| **codeql** | 安全/质量分析 | lint | 仅非 PR；CodeQL init（Rust、security-and-quality）、安装构建依赖、`cargo build` 全量，再 `analyze`；需 `security-events: write`。 |
| **coverage** | 代码覆盖率 | lint | 仅非 PR；在 `xd009642/tarpaulin` 容器内用 `cargo tarpaulin` 生成 XML，排除 benchkit/testkit 及测试文件，上传 codecov（需 `CODECOV_TOKEN`）。 |
| **summary** | 流水线汇总 | lint, build, unit, e2e_binary, e2e_docker, bench_report | 仅打印结束提示，便于在 UI 上看到「主流程」是否全部完成。 |

---

## 四、关键点小结

1. **Rust 项目**：统一用 `dtolnay/rust-toolchain@stable` + `Swatinem/rust-cache`，需要 OpenSSL（`libssl-dev pkg-config`）。
2. **E2E 双形态**：同一套 suite（pavis / relay / integrated）既用**二进制**跑（e2e_binary），又用** Docker 镜像**跑（e2e_docker），保证发布形态与容器形态都被验证。
3. **Bench 仅非 PR**：bench_image、bench、bench_report 均 `if: github.event_name != 'pull_request'`，避免 PR 上跑压测；bench 允许失败但会清理并保留产物。
4. **安全与质量**：codeql、coverage 仅在非 PR 时跑，减少 PR 耗时；coverage 依赖 `secrets.CODECOV_TOKEN`。
5. **Artifact 使用**：build 产出的 `release-bins` 被 e2e_binary、e2e_docker、bench 复用；images 产出的多个镜像 tar 被 e2e_docker、bench 按需下载并 load。
6. **summary** 不依赖 codeql、coverage，因此「主流程」通过即视为流水线主体完成，安全与覆盖率作为补充维度。

---

## 五、与测试知识体系的对应

| 流水线环节 | 对应测试类型 |
|------------|--------------|
| **unit** | 单元测试（`cargo test`） |
| **e2e_binary** / **e2e_docker** | E2E 测试（二进制/容器两种部署形态） |
| **bench** | 性能/负载测试（非功能） |
| **lint**（含 clippy） | 静态检查与风格，辅助质量 |

当前流水线没有单独的「集成测试」job；若存在多组件协作的集成用例，可能合并在 unit（同进程）或 e2e（多进程/多容器）中，具体以仓库内 `make` 与 `cargo test` 的实际定义为准。

---

## 六、大型项目管理视角：为什么这么做、如何做

### 6.1 为什么把 lint 作为唯一入口

- **快速失败**：格式、clippy、shellcheck 在几分钟内就能暴露问题，且多数是「改完即过」的机械问题。先过 lint，再跑耗时的 build/unit/e2e，避免在明显违规的提交上浪费整条流水线。
- **统一标准**：所有人共用一个 lint 配置，合并前必须通过，减少 review 在风格上的扯皮，也便于后续静态分析、安全扫描（如 codeql）基于同一套代码状态。
- **管理成本**：入口单一，新人/协作方只需理解「先过 lint，再跑后续」；扩展新 job 时也只需挂在 `needs: [lint]` 或下游，依赖关系清晰。

**如何做**：保持 lint 严格（如 `-D warnings`），必要时把「必须修复」和「建议修复」分开（例如部分 clippy 用 `-W` 而非 `-D`），避免一夜之间全红；新加语言/脚本时同步加对应检查（如 shellcheck）。

### 6.2 为什么 build / unit / images 并行且都只依赖 lint

- **缩短反馈时间**：unit 不需要 release 二进制，只依赖代码与依赖；build 和 images 各自产出不同 artifact。三者并行，总耗时约等于「lint + max(build, unit, images)」，而不是串行相加。
- **资源与成本**：大型项目里 build、镜像构建、单元测试都吃 CPU/内存；拆成多 job 可让平台并行调度，避免单机资源争抢。
- **失败隔离**：build 失败只影响 e2e/bench，unit 失败不影响镜像构建；修 build 的人不必等 unit，修 unit 的人不必等镜像，便于分工与定位。

**如何做**：凡不依赖 build/镜像产物的检查，一律只依赖 lint，避免人为串行；若 unit 将来需要「带 feature 的二进制」，再考虑拆成「unit-fast（仅 lint）」「unit-full（依赖 build）」等，仍保持主路径尽量短。

### 6.3 为什么用 concurrency + cancel-in-progress

- **同一 ref 上多次触发**：同一分支连续 push 或 rebase 后，旧的一次运行往往已经过时；跑完也只是对「旧提交」的结论，对当前 ref 无意义。
- **节省资源与排队时间**：取消过时运行，把算力留给最新一次，流水线总时长和平台占用都更可控；在 PR 多、提交频繁时效果明显。

**如何做**：`group` 按 `github.ref`（或 `github.ref + github.workflow`）划分，保证「同一分支、同一流水线」只保留最新运行；若希望 bench/codeql 等长任务不被取消，可单独设 `concurrency.group`（例如仅对「主流程」job 取消，长任务不取消），但会增加重复运行风险，需权衡。

### 6.4 为什么 bench / codeql / coverage 只在非 PR 跑

- **PR 目标**：合并前需要的是「能否合」的快速结论：能编译、风格合格、单测过、E2E 主流程过。bench 耗时长、波动大；codeql/coverage 也耗时，且结果多为「趋势与基线」而非单次 PR 门禁。
- **合并后**：main 上的 push 代表已合入，此时跑 bench 得到性能基线、跑 codeql 做安全扫描、跑 coverage 更新覆盖率趋势，更符合「持续监控」而非「单次门禁」的定位。
- **体验与成本**：PR 上少跑这些 job，开发者看到的结果更快、更稳定；CI 总时长和配额占用也更可控。

**如何做**：用 `if: github.event_name != 'pull_request'` 限制上述 job；若希望 PR 也能看覆盖率，可改为「PR 跑轻量 coverage（抽样或仅变更加密），push 跑全量」；bench 若要做「性能门禁」，可对 main 设阈值报警，而不是在 PR 上强失败。

### 6.5 为什么大量使用 artifact 传递

- **一次构建、多处复用**：同一份 release 二进制被 e2e_binary、e2e_docker、bench 使用，避免「各跑各的 build」导致版本不一致或重复编译。
- **环境一致性**：E2E 和 bench 测的是「同一批二进制 + 同一批镜像」，复现问题时版本明确，便于排查。
- **可追溯**：artifact 与 run 绑定，出问题时能回溯「是哪个 build、哪次流水线」的产物。

**如何做**：凡下游需要「构建/镜像产物」的 job，一律从上游 artifact 下载，不在下游再 build；命名与保留策略统一（如 release-bins 7 天、bench 输出 30 天），便于策略调整和清理。

### 6.6 如何做：日常运维与扩展

- **失败时先看谁红**：lint 红 → 先修格式/clippy；unit 红 → 修逻辑/用例；build 红 → 修编译/依赖；e2e 红 → 修行为或环境。summary 把主流程聚在一起，便于一眼看到「卡在哪一层」。
- **加新 job**：若只做静态/代码级检查，`needs: [lint]`；若需要二进制，`needs: [build]`；若需要镜像，`needs: [images]` 或更具体 artifact；避免无谓依赖拉长关键路径。
- **保持可维护性**：流水线逻辑尽量用 Makefile/脚本封装（如 `make e2e-*-binary`），YAML 只做「调什么、传什么 artifact」；这样改行为时改脚本即可，YAML 少动，diff 更清晰。

---

## 七、软件测试体系论视角：为什么这么做、如何做

### 7.1 测试金字塔在本流水线中的体现

- **底层（多、快）**：**unit** 对应单元测试层；**lint** 可视为「静态测试」或质量门禁。数量多、执行快、不依赖部署形态，是主要的质量兜底；失败表示逻辑或风格问题，定位粒度细。
- **中层（适量）**：当前没有独立「集成测试」job，集成行为可能落在 unit（同进程内多模块）或 e2e（多进程/多容器）。若将来拆出「只测组件间接口、不启完整系统」的 job，应放在这一层：比 unit 慢、比 e2e 快，覆盖契约与集成点。
- **顶层（少而精）**：**e2e_binary** 与 **e2e_docker** 对应 E2E/系统测试。用少量 suite（pavis / relay / integrated）覆盖关键路径，验证「从用户/调用方视角的完整行为」；双形态保证「二进制发布」与「容器发布」两种交付物都被测到。

这样做的原因：符合「金字塔」的投入分配——多数问题在单元层发现并修复成本最低；E2E 少而稳定，避免 E2E 泛滥导致慢、脆、难维护。

**如何做**：保持 unit 覆盖核心逻辑与边界条件，新增业务逻辑时同步加单测；E2E 只加「主流程、关键变体」，不追求每个分支都 E2E；若出现「单元都过、一上线就错」的集成类问题，再考虑加显式的集成测试 job 或扩展现有 e2e suite。

### 7.2 为什么 unit 不依赖 build

- **测试层级**：单元测试测的是「代码单元在隔离或轻量依赖下的正确性」，不需要 release 优化与打包产物；用 `cargo test` 的 dev 构建即可，与「是否产出 release 二进制」解耦。
- **反馈速度**：unit 只依赖 lint 通过，可与 build/images 并行，开发者更快看到「测试是否通过」；从测试理论看，单元测试应优先、独立于部署形态。

**如何做**：保持 unit 只 `needs: [lint]`；若未来有「依赖 release 二进制」的测试（如集成或端到端型），应放到 e2e 或独立集成 job，不混入 unit。

### 7.3 为什么 E2E 要跑两遍（binary + docker）

- **部署形态等价**：同一套功能可能以「直接跑二进制」或「容器内跑镜像」两种方式交付；若只测一种，另一种在部署时可能因环境、路径、权限等差异出问题。双形态 E2E 相当于对两种「系统边界」都做验收，符合测试中「等价类/部署等价」的考虑。
- **风险覆盖**：binary 更贴近开发/本地调试形态，docker 更贴近生产部署形态；两者都过，能更好覆盖「构建→发布→运行」全链路的差异。

**如何做**：保持同一批 suite（pavis / relay / integrated）在 binary 与 docker 下都跑；共用同一份 release 二进制和同一批镜像，避免实现漂移；若资源紧张，可先保证 main 上两种都跑，PR 上只跑 binary 或只跑一种，在文档中写清策略。

### 7.4 为什么 bench 允许失败（continue-on-error）仍保留产物

- **定位**：性能测试的结果是「趋势与基线」，单次失败可能来自环境抖动、负载波动，不一定代表功能回退；若直接让流水线红，会干扰「功能是否可合并」的判断。
- **价值**：bench 产出（报告、曲线）仍有价值，需要保留以便对比、分析；上传 artifact + 汇总到 bench_report，满足「可观测、可追溯」而不绑架合并门禁。

**如何做**：bench 保持 `continue-on-error: true`，用 bench_report 把结果写入 Job Summary；若要做「性能门禁」，可在 main 上根据报告做阈值检查并单独报警或打标签，而不是在 PR 上因 bench 失败直接阻塞合并。

### 7.5 为什么 summary 不依赖 codeql / coverage

- **主流程与补充维度**：从测试/质量体系看，「能合不能合」的主流程是：lint → build → unit → e2e；codeql（安全）和 coverage（覆盖率趋势）是补充维度，用于持续监控与改进，而非单次合并的硬门禁。
- **心理与流程**：summary 代表「主流程结束」；若把 codeql/coverage 也纳入 summary 的 needs，则主流程通过与否会受安全/覆盖率任务影响，在非 PR 或 token/配额异常时容易造成「主流程其实都过了但 summary 红」的困惑。

**如何做**：保持 summary 的 needs 仅包含 lint、build、unit、e2e_binary、e2e_docker、bench_report；codeql、coverage 单独查看，或在安全/质量仪表盘中聚合。

### 7.6 如何做：与测试体系的持续对齐

- **分层清晰**：新增用例时先归位——纯逻辑→unit；跨模块/跨进程接口→集成或 e2e；性能/容量→bench。避免「什么都塞进 E2E」导致金字塔倒挂。
- **可重复与稳定**：同一 commit、同一 artifact 下，unit 与 e2e 结果应可重复；flaky 用例要修或隔离，避免「随缘过」削弱信任。
- **文档化**：在团队内文档中写清「PR 门禁是什么」「main 上额外跑什么」「失败时先看哪一层」，与本文档的「为什么、如何做」保持一致，便于新人与协作方对齐测试策略。

---

*根据仓库 GitHub Actions 配置整理，并从大型项目管理和软件测试体系论两个角度说明「为什么这么做、如何做」，便于排查失败、扩展流水线并与团队测试策略对齐。*
