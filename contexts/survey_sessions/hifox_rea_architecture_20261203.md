# HiFox 0.4.590 解包与调用链

2026-12-03 · macOS arm64 · 本机安装包静态分析

HiFox 有两条相互独立的链路。**桌面端用 Electron IPC 管理本机服务，任务运行由 Go 平台与独立 Rust daemon 协作。** 例如，桌面端上的「查看本机服务状态」会走 Preload 和 Electron 主进程。将工单指派给 Agent 后，执行机器通过自身连接领取运行，在工作目录里启动 Runtime，再回报进度和结果。两条链路在本机 daemon 相交，分别承担机器管理和任务执行。

## 架构图

```mermaid
flowchart TD
    subgraph Desktop["桌面包 · Electron"]
        Bootstrap["app.asar<br/>启动与业务包更新"]
        Main["HiFox.asar · Main<br/>index.js → bytecode-loader.cjs → index.jsc"]
        UI["React Renderer<br/>包内恢复界面 / 远程应用入口"]
        Preload["Preload<br/>__appHostBridge.runtime / localRuntime"]
        Bootstrap -->|加载业务入口| Main
        UI -->|调用桥对象| Preload
        Preload <-->|IPC 请求与状态事件| Main
    end
    subgraph Platform["HiFox 平台 · Go"]
        Run["工单 / 会话 / Run 调度"]
        Results["运行事件、状态、附件"]
    end
    subgraph Computer["执行机器"]
        Daemon["Rust hifox daemon<br/>机器会话、Runtime 探测与任务执行"]
        Worktree["指定目录 / Git worktree"]
        ACP["ACP 适配层<br/>会话池、进程与权限请求"]
        Runtime["Codex / Claude Code / 其他 Runtime"]
        Outbox["消息批次 / Outbox"]
        Daemon -->|准备目录| Worktree
        Daemon -->|启动运行| ACP
        ACP <--> Runtime
        Runtime <-->|读写| Worktree
        ACP -->|会话更新| Outbox
    end
    Main -.->|本机 CLI 生命周期管理| Daemon
    UI -.->|远端业务页面或 Web 入口| Run
    Daemon <-->|主动连出 · 心跳、领取 Run| Run
    Outbox -->|进度、消息、用量和结果| Results
    Results -->|实时输出| UI
```

实线表示包内直接接口及公开执行链路。虚线表示有多处静态证据支持、但本次未逐次观测的跨边界连接。平台框是逻辑职责。远程业务前端的完整路由、实际加载路径及 Go 服务内部调用仍待验证。

## 双 ASAR 与启动链

| 包内文件 | 证据 |
| --- | --- |
| `app.asar` | 2 个文件，`package.json` 的入口为 `dist-entry/entry.js`。入口代码通过 `app.getAppPath()` 的父目录定位 `HiFox.asar/main/index.js`，随后 `require` 业务入口。它还处理待激活的业务 ASAR 和启动失败。 |
| `HiFox.asar` | 21 个文件，分为 main、preload、renderer 和版本记录。主入口注册 `bytecode-loader.cjs`，再加载约 3 MB 的 `main/index.jsc`。加载器使用 V8 `cachedData`。 |
| React 渲染资源 | 本地 `renderer/index.html` 加载 React 和两个前端 chunk。chunk 有断连恢复界面、网络和本机 daemon 设置。恢复界面在网络恢复或手动操作时调用 `retryRemoteLoad`。主进程字节码另有 `loadURL`、`did-fail-load`、`renderer/index.html` 和远程 app origin 常量。合起来支持桌面端有远程业务入口和本地恢复界面这一判断。 |
| `resources/bin/hifox` | 随包分发的 Rust arm64 CLI 0.4.590。进程表另有独立运行的 `~/.local/bin/hifox`，该文件版本为 0.4.595。此会话观测到 hifox 进程有一个回环 TCP 监听和已建立的 TCP 连接。回环端口的调用者与协议尚未验证。 |

本次解出了两个 ASAR 的全部 23 个文件。每个文件的 SHA-256 均通过复核，两个 ASAR 的原始 JSON header 哈希分别匹配应用 Info.plist 的 Electron 完整性记录。

## 桌面 IPC 怎么走

Preload 定义了统一桥接映射。渲染层优先取 `window.__appHostBridge.runtime`，也尝试 `window.localRuntime`。Preload 将 `invoke` 类型的映射交给 `ipcRenderer.invoke`，订阅交给 `ipcRenderer.on`。下面列出在 Preload 映射中直接可读，且在 Main V8 字节码里能找到同名字面量的例子。

| 渲染侧方法 | IPC | Main 字节码偏移，十进制 |
| --- | --- | ---: |
| `getStatus()` | `rt:get-status` | 1654865 |
| `onStatusChange(fn)` | `rt:status` | 1298953 |
| `getLifecycleSnapshot()` | `rt:get-lifecycle` | 1655485 |
| `ensureLocalComputer(...)` | `rt:ensure-local-computer` | 1657057 |
| `start()` | `rt:launch` | 1172883 |
| `getAcpSessions()` | `rt:get-acp-sessions` | 1655069 |
| `retryRemoteLoad()` | `host:retry-remote` | 2810399 |

例如包内 React 生命周期组件先读 `getLifecycleSnapshot`，再订阅 `onLifecycleSnapshotChange`。源码级链路可以确认到 `rt:get-lifecycle` 和 `rt:lifecycle`。Main 字节码里还同时出现 `node:child_process`、daemon 启动与停止日志以及本机服务管理通道，支持主进程通过 CLI 管理服务。找到同名 IPC 字符串只证明常量存在，无法单凭它恢复处理函数、入参映射、权限检查或实际子进程命令。

## Run 在机器上怎么走

下列路径由随包 Rust 二进制的编译产物字符串恢复。它们可以佐证模块和阶段，逐函数调用顺序还需要运行观测或进一步反汇编。

| 阶段 | 安装包证据 | 能确认到的边界 |
| --- | --- | --- |
| 机器上线与任务认领 | `machine_session.rs`、`machine_realtime_session.rs`、`heartbeat.rs`、`claim_run.rs`、`start_run.rs` | daemon 包含机器会话、实时连接、心跳、认领及启动相关实现。官方文档确认机器主动连平台，常规连接无需开放入站端口。 [机器文档](https://help.hifox.com/docs/agent-and-computer/computers) · [机器连接日志](https://help.hifox.com/changelog/2026-11-13) |
| 执行环境 | `runtime_task_execution.rs`、`sandbox/worktree.rs`、`sandbox/session_env` | 有工作目录准备与 Runtime 执行职责。Worktree 是 Git 工作目录隔离，进程权限取决于机器账户和 Runtime 权限设置。 [目录选择](https://help.hifox.com/docs/agent-and-computer/working-directory) |
| Runtime 会话 | `adapters/acp/backend.rs`、`session_pool.rs`、`owned_process.rs`、`permission.rs`，另见 `codex-acp` 和 ACP 的 `session/new`、`session/load`、`session/prompt`、`session/update`、`session/cancel` | ACP 适配层负责会话、进程和更新。官方确认集成 `codex-acp`。该上游适配器使用 Codex App Server。自定义 Runtime 另有兼容入口。 [HiFox Codex 更新](https://help.hifox.com/changelog/2026-11-19) · [上游实现](https://github.com/agentclientprotocol/codex-acp) |
| 结果回送 | `run_message_batcher.rs`、`run_message_outbox.rs`、`report_run_messages.rs`、`report_run_usage.rs`、`run_status.rs`、`upload_run_attachment.rs` | 二进制包含输出分批、待发送队列和上报职责。包内证据不足以确定 outbox 的持久化格式、重放顺序和最终一致性保证。 [运行结果](https://help.hifox.com/docs/agent-and-computer/agent-task-execution) · [断连补齐日志](https://help.hifox.com/changelog/2026-11-21) |

最值得复用的边界是把「桌面管理本机进程」与「服务端调度 Run」做成两条不同的接口。机器在线后，Web、移动端和桌面端可共享任务记录，而执行机器通过独立连接工作。客户端能否断开、运行怎么续、终态会不会重复上报，最终取决于 daemon 与平台之间的 Run 和事件协议。

## 取证与覆盖范围

- 本地取证目录 `/private/var/folders/ns/st330w7d5yb6gxckjmdpvhmw0000gn/T/hifox-rea-tkqsvwj3`，内有两个解包目录及 `SHA256SUMS`。临时目录由系统管理。
- ASAR 文件 SHA-256：`app.asar` 为 `830cda84cadd918e46618e422757922a10df6798322fe1658716958e2b3411c2`，`HiFox.asar` 为 `43ac2af26112ebb9a108e0c368953ef7af117a49f45bf0966a609f742c84354a`。
- REA 分析了启动脚本、Preload 样本和 Rust 二进制元数据。样本识别 8 个 Electron contextBridge 暴露。随包 Rust 二进制无 `.dep-v0` 依赖段，模块和库名证据来自静态字符串。
- 本次解包和分析均为只读。未执行解包后的 JS/V8 载荷，未附加调试器、读取账号资料或发起任务。具体活跃页面、IPC 对端函数和事件协议，以及服务端内部实现仍待确认。
