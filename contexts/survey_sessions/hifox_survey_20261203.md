# HiFox 产品、技术架构与开源底座调研

2026-12-03 · 本机 macOS arm64 安装包 0.4.590，独立 CLI 0.4.595

HiFox 把团队工单和 Agent 运行联系起来。人可以把现有任务交给 Agent 或小队，在自己的电脑或团队机器上执行，然后回到同一个任务看输出、改动、阻塞和验收证据。它把 Agent 配置、执行机器、运行时和任务分开管理，让团队可以继续使用已有的代码库、工单系统和模型订阅。官方明确将 HiFox 列为闭源产品，提供公网 SaaS 和付费私有化。公开资料确认它集成了开源的 `codex-acp`，目前没有证据表明整套产品基于某个开源项目。 [官网](https://hifox.com/) · [官方开源状态对照](https://hifox.com/blog/free-open-source-ai-native-alternative-to-clickup/) · [Codex 适配器更新](https://help.hifox.com/changelog/2026-11-19)

开源选型上，**Paperclip 适合做任务和治理底座，Firetower 最值得参考自托管执行整栈，Multica 最适合做产品对标。** 如果团队已经有成熟工单系统，直接参考 **Symphony + ACP** 可以把开发范围收窄到调度和执行。

## 产品架构

```mermaid
flowchart TD
    A["人 · 外部工单 · 飞书等 IM"]
    B["组织 / 空间<br/>任务、项目、迭代、文档与权限"]
    C["任务指派 · 评论 @ · 定时 / Webhook · 工作流"]
    D["Agent / 小队<br/>指令、技能、仓库、连接器、机器与 Runtime"]
    E["用户或团队机器<br/>任务目录 / Git worktree"]
    F["任务会话与运行记录<br/>输出、阻塞、Diff、附件和验证证据"]
    G["人审阅、回复或验收"]
    A --> B --> C --> D --> E --> F --> G
    G -->|补充上下文或继续执行| B
```

| 产品层 | 运行方式 |
| --- | --- |
| 任务与上下文 | 工单保存负责人、状态、需求和讨论。团队可以保留 Jira、Linear、禅道、TAPD 等原有入口，按集成能力导入或同步。 [官方欢迎页](https://help.hifox.com/docs/welcome) · [任务](https://help.hifox.com/docs/space/tasks) |
| Agent 与小队 | Agent 是可重复使用的执行配置，绑定指令、技能、仓库、Runtime 等。小队先启动队长，队长按需 @ 成员，各成员的结果汇回同一任务或会话。 [Agent](https://help.hifox.com/docs/agent-and-computer/agents) · [小队](https://help.hifox.com/docs/agent-and-computer/crews) |
| 自动化与工作流 | 自动化在状态变化、定时、关键词或 Webhook 命中后派发 Agent。工作流适合按明确步骤串联连接器、任务操作和 Agent 节点。无人值守会话遇到需要向人提问或授权时，该轮会失败并说明原因。 [自动化](https://help.hifox.com/docs/space/automations) · [团队实践](https://help.hifox.com/practice/hifox-team/progressive-ai-native) |
| 执行状态与验收 | 工单生命周期、对话上下文和单次 Run 状态分别存在。一次运行完成后，团队可以看输出和差异，再决定是否改工单状态、合并代码或发布。 [任务执行](https://help.hifox.com/docs/agent-and-computer/agent-task-execution) · [研发最佳实践](https://help.hifox.com/docs/best-practices/product-development-workflow) |

HiFox 团队的自述案例是飞书反馈建单、补验收标准、在 worktree 开发、回传 Diff 和截图、人工提测，再由不同验证环节写回证据。适合先把一段现有流程接给 Agent，团队仍能用原有标准验收。外部交叉证据有限，一个 Multica issue 中的用户描述了两款产品接入飞书后的成员权限差异。该反馈支持两者在实际场景里重叠，适合当作个例。 [HiFox 团队协作案例](https://help.hifox.com/practice/hifox-team/agent-collaboration-architecture) · [用户讨论](https://github.com/multica-ai/multica/issues/11437)

## 技术架构

[安装包解包与调用链证据](hifox_rea_architecture_20261203.md)补充了双 ASAR 启动、Renderer 到 Preload 的 IPC、独立 daemon 和 ACP 回报链路。

下面按本机可观察组件和官方公开行为绘制。服务端框内是逻辑职责，框的划分代表功能边界。

```mermaid
flowchart TD
    subgraph UI["交互入口"]
        DESK["macOS 桌面端<br/>Electron Main / Preload / React Renderer"]
        OTHER["Web / 移动 / CLI / 第三方入口"]
    end
    subgraph CTL["Go 服务端 · SaaS 或企业私有化"]
        API["业务 API<br/>组织、空间、任务、Agent 配置"]
        ROUTER["运行调度<br/>机器匹配、权限、队列与并发"]
        EVENTS["会话与 Run<br/>实时增量、终态、产物和通知"]
        API --> ROUTER
        EVENTS --> API
    end
    subgraph HOST["用户机器 · 本机或团队 Worker"]
        DAEMON["Rust hifox daemon<br/>机器注册、心跳、领取任务、回报"]
        WC["执行目录<br/>独立 Git worktree 或指定目录"]
        ADAPTER["Runtime 适配<br/>ACP 或兼容入口"]
        AGENT["Codex / Claude Code / 其他 Runtime"]
        DAEMON -->|准备目录| WC
        DAEMON -->|启动进程| ADAPTER --> AGENT
        AGENT <-->|读写文件| WC
    end
    EXT["Git 远端 / 模型提供方 / 授权工具"]
    DESK <-->|API 与实时更新| API
    OTHER <--> API
    ROUTER -->|任务下发与领取| DAEMON
    DAEMON -->|主动连出 · WS 心跳与租约| ROUTER
    DAEMON -->|增量进展与终态| EVENTS
    AGENT <--> EXT
```

### 本机安装检查

| 检查项 | 证据 |
| --- | --- |
| 应用身份 | `/Applications/HiFox.app`，bundle ID `cn.hifox.app`，桌面版 `0.4.590`。 |
| 桌面主进程 | `Info.plist` 有 Electron ASAR 完整性元数据，运行中存在 Electron Helper / Renderer。内层 ASAR 分为 `main/`、`preload/` 和 `renderer/`，主入口带 `.jsc` 字节码，Preload 有 IPC 桥接。 |
| 渲染层 | 应用包的 `renderer/index.html` 加载本地 React / React DOM 资源，因此桌面包内含可加载的 React 前端资产。 |
| 执行进程 | 应用包内自带原生 arm64 `hifox 0.4.590`，正在运行的独立 CLI 路径为 `~/.local/bin/hifox`，该文件版本为 `0.4.595`。两份二进制的 `--version` 均标出 Rust。CLI 帮助支持独立启停、重连和本地 ACP 会话查询。 |

官方工程案例直接提到 Go 服务端与 Rust CLI Daemon，脱敏 QA 文档也给出了 Go 路由文件路径。 [无人值守研发案例](https://help.hifox.com/practice/hifox-team/agent-unattended-development) · [接口维护案例](https://help.hifox.com/practice/agent-prompts/test/ce-xiao-kou)

### 一次 Run 经过哪些边界

1. **触发与调度**。可执行状态的任务被指派后，平台装配任务和 Agent 上下文，检查运行权限、Agent/机器并发和目录占用。当前文档还说明运行权限受触发人和 Agent 所有者的权限共同约束。 [任务执行](https://help.hifox.com/docs/agent-and-computer/agent-task-execution)
2. **服务端到机器**。本地服务完成机器注册后主动连平台，更新日志明确记录机器 WebSocket 保活、租约、轮询和任务领取。断连恢复、终态上报和实时增量有公开修复记录，各类消息的完整传输协议仍待确认。 [机器](https://help.hifox.com/docs/agent-and-computer/computers) · [11 月 13 日更新日志](https://help.hifox.com/changelog/2026-11-13) · [11 月 14 日更新日志](https://help.hifox.com/changelog/2026-11-14) · [11 月 21 日更新日志](https://help.hifox.com/changelog/2026-11-21)
3. **机器到 Runtime**。daemon 准备目录、启动 Runtime、汇报进展。Codex 使用内嵌的 `codex-acp`，上游实现把 ACP 会话交给 Codex App Server。Claude 的更新日志也提到 ACP 适配；自定义 Runtime 另有兼容入口。ACP 是这一层的会话接口，常见载体是 stdio JSON-RPC。 [Codex 更新](https://help.hifox.com/changelog/2026-11-19) · [Claude 更新](https://help.hifox.com/changelog/2026-11-20) · [codex-acp](https://github.com/agentclientprotocol/codex-acp) · [ACP 规范](https://agentclientprotocol.com/protocol/v1/overview)
4. **结果回流**。会话增量和运行终态返回平台，长工具输出可按需获取全文。代码在选中的机器执行，worktree 隔离 Git 工作区，进程权限仍由执行账户及 Runtime 设置决定。会话上下文、日志、文件变更和运行输出可能由平台处理，模型调用另有提供方的数据边界。 [实时通道更新](https://help.hifox.com/changelog/2026-11-27) · [工作目录](https://help.hifox.com/docs/agent-and-computer/working-directory) · [机器权限](https://help.hifox.com/docs/best-practices/agent-computer-security) · [隐私条款](https://help.hifox.com/legal/privacy-policy)

后端部署拓扑、队列和缓存产品、完整存储策略仍待确认。公开日志里的 `jsonb` 和 TOAST 是 PostgreSQL 的强线索，目前证据不足以确定实际拓扑。企业私有化是商用交付，客户端和 worker 安装文档提供的是执行端能力。本次检查使用本机包、CLI 版本和帮助以及官方公开资料，未在你的账号上实跑任务或抓取会话流量。 [11 月 13 日更新日志](https://help.hifox.com/changelog/2026-11-13) · [11 月 21 日更新日志](https://help.hifox.com/changelog/2026-11-21) · [PostgreSQL TOAST 文档](https://www.postgresql.org/docs/current/storage-toast.html) · [官方部署选项](https://hifox.com/)

## 开源项目与复用边界

| 项目 | 适合复用 | 与 HiFox 的主要差异 |
| --- | --- | --- |
| **Paperclip · MIT** | 组织、工单、原子认领、运行队列、审批、预算、日志、Agent adapters，可选 worktree 和 sandbox provider。 | 远程执行有实验性的 SSH / provider 环境。机器自助登记、个人与团队机器共享、跨端会话和 IM 体验仍需按目标验证或补齐。 [仓库](https://github.com/paperclipai/paperclip#whats-under-the-hood) · [远程环境](https://docs.paperclip.ing/experimental/environments/) |
| **Firetower · AGPL-3.0-only** | 可自托管控制面、桌面与移动端、独立 worker、共享 Agent 配置和技能、审阅 Diff 与产物。 | 控制面通过 SSH 连接 worker，执行用 tmux 保活，工单可接外部 tracker。机器注册体验和 HiFox 不同，修改版提供网络服务时需评估 AGPL 义务。 [仓库](https://github.com/firetower-cloud/firetower) · [技术架构](https://usefiretower.com/docs/architecture) · [任务集成](https://usefiretower.com/docs/trackers) |
| **Multica · 源码可见** | 团队看板、给 Agent 指派 issue、本机 daemon、使用自带运行时，可自托管。 | 产品交互最接近。官方架构为 Electron / Web / 移动客户端、Go 后端、PostgreSQL、通过 WebSocket 连接的机器 daemon。当前 Multica License 含托管服务、商业嵌入和品牌附加条件。 [架构](https://github.com/multica-ai/multica#architecture) · [许可证](https://github.com/multica-ai/multica/blob/main/LICENSE) |
| **Vibe Kanban · Apache-2.0** | 多仓并行、worktree、预览、Diff/PR 和开发会话。 | 2026 年 4 月官方关闭托管服务，11 月发布重新加入可选的自托管共享功能。共享项目需要自建 remote-server，跨机通道需要另外部署 relay。 [停服公告](https://www.vibekanban.com/blog/shutdown) · [恢复版本](https://github.com/BloopAI/vibe-kanban/releases/tag/v0.1.47.1795936102) · [部署文档](https://vibekanban.com/docs/self-hosting/deploy-docker) |
| **OpenHands Agent Canvas · MIT 核心仓库** | 参考跨 Runtime 会话、ACP、Agent Server、Automation Server 和工作区体验。 | 重点是 Agent 会话和工作区。采用时应确认所用组件和企业功能的单独许可证。 [仓库](https://github.com/OpenHands/OpenHands) · [Canvas 架构](https://docs.openhands.dev/openhands/usage/agent-canvas/architecture) |
| **OpenAI Symphony · Apache-2.0** | 参考外部工单轮询、状态门控、每工单工作区、重试和状态对账，以及 Codex App Server 对接。 | 是规范和参考实现，官方将其定位为可信环境里的工程预览。适合在现有工单系统旁做窄范围调度。 [仓库](https://github.com/openai/symphony) · [规范](https://github.com/openai/symphony/blob/main/SPEC.md) |

国内开源项目里，**腾讯 LoopForge（MIT）**适合复用研发工作流：它可以串起脚本、Codex / Claude Code / CodeBuddy 和人工审批。公开仓提供可自托管平台与 GitHub 适配器，企业内网适配和团队工单协作需按公开范围评估。 [仓库](https://github.com/Tencent/LoopForge) · [开源范围](https://github.com/Tencent/LoopForge/blob/main/docs/open-source-scope.md)

执行端还有两个更窄的参考。Happier 的 CLI daemon、配对和自托管 relay 适合研究个人机如何远程续看会话。ACP 协议和 Codex / Claude 适配器适合复用 Runtime 会话接入代码。机器注册、租约、重连和任务派发需要由执行系统处理。 [Happier 源码](https://github.com/happier-dev/happier) · [Happier 自托管结构](https://docs.happier.dev/self-hosting/how-it-works) · [Codex ACP 适配器](https://github.com/agentclientprotocol/codex-acp) · [Claude ACP 适配器](https://github.com/agentclientprotocol/claude-agent-acp)

## 选型判断

- **要尽快搭出团队版**，先用 Paperclip 验证「工单进入可执行状态 → 指派 Agent → 指定机器上的隔离目录执行 → 回传日志和 PR → 人审阅」。同时覆盖断连回补和重复触发，观察是否重启同一轮或重复提交结果。确认现有 Adapter 已能满足控制面后，再决定是否需要自建机器配对 daemon。
- **已有工单系统，只缺分派和执行**，以 Symphony 的工单状态机为参考，先接一个 Codex Runtime。第二个 Runtime 确实有需求时再抽象 ACP 接入。可以保留原系统的权限、任务状态和讨论。
- **要快速看完整的自托管体验**，先试 Firetower 的控制面、worker、桌面与手机续接。若核心需求是跨团队地派发工单，再对照 Paperclip 和 Multica 的组织与任务模型。

开源对照以仓库、规范、版本和部署文档为据，未部署候选项目做同一条真实工单验收。最影响选型的实测差异是机器断连后运行能否续接、最后一批输出能否回补，以及权限是否始终与发起人和目标机器对应。
