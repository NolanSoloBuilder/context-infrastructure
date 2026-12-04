# PS5 Remote Play 原生 Mac 客户端选型

2026 年 12 月 3 日

## 首版与工期

Mac 首版并行比较 `chiaki-ng-swift` 和 FluidPlay，用 `chiaki-ng v1.10.1` 的正式桌面客户端做对照。四端选型另验证 Pylux 的共享核心及平台构建。两个原生项目都有开源协议核心、Apple 原生播放代码和手柄反馈实现。固定版本后，在手头的 Apple Silicon Mac 和 PS5 上比较两个候选的局域网配对、播放与断线重连。若两者都需要较多修复，采用已发布版本的 `libchiaki`，用小型 Swift/C 适配层接原生前端。先支持一台 PS5、局域网、一个 DualSense、一种 1080p60 SDR 模式。可另用 720p 做故障回退，1080p60 仍为验收目标。 [上游原生 Swift 项目](https://github.com/chiaki-ng/chiaki-ng-swift) · [桌面版 v1.10.1](https://github.com/chiaki-ng/chiaki-ng/releases/tag/v1.10.1)

| 范围 | 估算 | 可验收产物 |
| --- | ---: | --- |
| Mac 底座的真机验证 | 1–2 个工作日 | 在同一台 PS5 上做配对、串流、输入与重连，确定底座 |
| 复用原生项目的首版 | 5–10 个工作日，自开工累计 | 可独立启动的 Mac App。发现或手输 IP、PIN 配对与保存、唤醒、1080p60 SDR、音频、基础 DualSense、断开和重连 |
| 自建 Swift 前端及媒体管线 | 10–20 个工作日，自开工累计 | 同等首版范围，使用已发布版本的 `libchiaki` |
| 画质和显示性能 | 首版后约 2–4 周 | HEVC HDR、MetalFX 超分、30→60 与 60→120 插帧、显示器与性能回退 |
| 异地和完整手柄反馈 | 首版后约 2–4 周 | PSN 异地、令牌刷新、网络故障恢复，USB/蓝牙触觉、扳机、触控板和体感的设备矩阵 |
| 面向外部测试的完整版本 | 约 6–10 周累计 | 以上功能、诊断、签名和公证，测试规模受设备和网络覆盖限制 |

估算按一位熟悉 Swift 与原生音视频的工程师全职、现有 PS5 和 DualSense 可用、允许遵循所选开源许可计算。各条高级能力可交叉推进，表中的分项区间不简单相加。完整版本估算涵盖上表所列能力。与 Console Remote 完全一致的延迟和体验，以及闭源协议实现或 Mac App Store 审核，需单独估算。

## 架构

```mermaid
flowchart LR
    PS5["PS5"]
    Core["开源协议核心<br/>发现、配对、唤醒、串流、手柄回传"]
    Session["自建会话层<br/>状态、重连、错误、统计"]
    UI["SwiftUI 界面<br/>连接、设置、播放器"]
    Video["Apple 视频层<br/>VideoToolbox 解码"]
    Display["画面呈现<br/>首版 SDR，后续 Metal、HDR、超分与插帧"]
    Audio["音频层<br/>libopus 或平台解码、AVAudioEngine"]
    Pad["DualSense 适配<br/>GameController，后续按需接 IOKit"]
    Store["本地设置与 Keychain"]
    PS5 <-->|音视频和控制| Core
    UI --> Session
    Session <--> Core
    Session <--> Store
    Core --> Video --> Display
    Core --> Audio
    Pad -->|输入| Core
    Core -.->|进阶反馈| Pad
```

Mac App 直接连接 PS5。首版的展示任务是稳定地播出硬解画面。沿用选定底座已有的原生播放管线，首版先验收 SDR，进入 HDR 和超分阶段后再扩展渲染。同一画面经超分或插帧前后的延迟需分别测量。媒体回调只负责把压缩帧或 PCM 送入有界队列。呈现层管播放时钟、落后帧和卡顿恢复，避免网络抖动后的积压继续增加延迟。Swift/C 只在选择 C 版核心时需要。局域网首版可按设定的账号 ID 完成 PIN 配对，账户引导与凭据保存需要由产品实现。 [C 会话 API](https://github.com/chiaki-ng/chiaki-ng/blob/v1.10.1/lib/include/chiaki/session.h) · [本地网络权限](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) · [Apple 视频处理](https://developer.apple.com/documentation/videotoolbox/frame-processing)

## 复用与自建

| 能力 | 可用组件 | 工作量落点 |
| --- | --- | --- |
| 局域网协议 | `libchiaki` 或原生 Swift 项目所用的 `chiaki-ng-core` | 固定版本、构建包装、会话生命周期、错误映射、配对信息和本地权限 |
| 音视频 | 开源 Opus 解码，Apple VideoToolbox、Core Media、AVAudioEngine | 接时间戳、有界缓冲、音画同步、断流恢复和显示刷新 |
| 手柄 | GameController 提供基础按键、摇杆及 DualSense 专有接口。原生项目有 IOKit 与触觉代码可评估 | 映射、热插拔、暂停和断开时释放按键，逐项测试 USB/蓝牙反馈 |
| 画质 | Apple MetalFX、VideoToolbox 插帧、Metal。可查 macos-nativeplay 与 FluidPlay 的实现 | HDR 色彩和 SDR 回退、帧调度、插帧开关、设备能力和性能探测。3K 为客户端输出规格 |
| 异地 | chiaki-ng PSN 连接实现与文档 | 登录与刷新、设备选择、连接阶段提示、不同 NAT 和系统更新回归 |
| 产品体验 | SwiftUI、Keychain 和平台打包能力 | 设置、诊断、恢复提示、发布和真实设备矩阵 |

[库构建脚本](https://github.com/chiaki-ng/chiaki-ng/blob/v1.10.1/lib/CMakeLists.txt) · [DualSense 公开接口](https://developer.apple.com/documentation/gamecontroller/gcdualsensegamepad) · [macos-nativeplay](https://github.com/rajatonit/macos-nativeplay) · [FluidPlay](https://github.com/pkozubski/fluidplay) · [chiaki-ng 异地连接说明](https://chiaki-ng.github.io/chiaki-ng/setup/remoteconnection/)

## FluidPlay 单独评估

核对版本为 FluidPlay v1.0.1，发布源码提交为 `9ab98208062db192f56598ee8d2791f33d796f4d`。发布页提供未公证的 Mac 安装包，项目只有一个 macOS 应用目标，要求 Apple Silicon、macOS 26+。PS5 串流覆盖局域网发现、按 IP 添加、账号 ID 与 PIN 配对、休眠唤醒、H.264/HEVC。当前文档与实现以同网直连为目标。开源协议来自固定提交的 chiaki-ng C 库，构建明确关闭 Qt GUI、CLI 和 FFmpeg 解码器，Apple 媒体层由 FluidPlay 实现。 [v1.0.1 发布](https://github.com/pkozubski/fluidplay/releases/tag/v1.0.1) · [应用目标](https://github.com/pkozubski/fluidplay/blob/v1.0.1/project.yml) · [协议库构建](https://github.com/pkozubski/fluidplay/blob/v1.0.1/Scripts/build-chiaki.sh)

| 模块 | 可复用内容与边界 |
| --- | --- |
| Mac 首版 | 可验证其局域网配对、音视频、手柄输入以及首页和播放窗口是否适合做 fork 起点。账号 ID 当前由用户输入，配对数据保存在 Keychain。 [快速入门](https://github.com/pkozubski/fluidplay/blob/v1.0.1/README.md#quick-start) |
| 画面与诊断 | VideoToolbox 硬解、重复帧检测、低延迟插帧、MetalFX、呈现队列及逐秒诊断值得优先看。其解码输出配置为 8-bit NV12，不能按已实现 10-bit HDR 计入。1080p 路径可用 MetalFX，独立的 VideoToolbox ML 超分选项面向 720p 及以下。 [解码源码](https://github.com/pkozubski/fluidplay/blob/v1.0.1/Sources/FluidPlay/RemotePlay/VideoDecoder.swift#L205-L210) · [帧管线](https://github.com/pkozubski/fluidplay/blob/v1.0.1/Sources/FluidPlay/Pipeline/FramePipeline.swift) · [画质设置](https://github.com/pkozubski/fluidplay/blob/v1.0.1/README.md#settings) |
| DualSense | 源码有扳机效果映射，并把主机触觉信号按左右振幅处理，经 CoreHaptics 输出。需要分别量 USB 和蓝牙效果，再判断与主机原始触觉的差距。 [反馈源码](https://github.com/pkozubski/fluidplay/blob/v1.0.1/Sources/FluidPlay/RemotePlay/ControllerFeedback.swift) |
| 可复现性能 | 作者的 M3 MacBook Air、1080p HEVC、60 Hz 测试中，30 fps 源插帧计算约 18–22 ms，管线额外延迟约 45–60 ms。项目可用合成流测试抖动和帧调度。这些是作者数据，首轮应在本机分别测原生 60 fps、30→60 和高刷输出。 [作者测试](https://github.com/pkozubski/fluidplay/blob/v1.0.1/README.md#performance) · [诊断与自测](https://github.com/pkozubski/fluidplay/blob/v1.0.1/README.md#diagnostics) |
| 许可 | AGPL-3.0-only 加 OpenSSL 链接例外。若 fork 或抽取代码进入分发产品，纳入源码交付和第三方依赖许可核对。 [LICENSE](https://github.com/pkozubski/fluidplay/blob/v1.0.1/LICENSE) · [依赖许可](https://github.com/pkozubski/fluidplay/blob/v1.0.1/THIRD_PARTY_NOTICES.md) |

四端目标下，FluidPlay 进入 **Mac 首版底座候选和渲染质量对照**。如果以后做 iPad，可评估抽取帧调度和部分 Apple 媒体代码，另接移动端生命周期、输入、音频会话和显示。安卓平板和 Windows 共用候选是独立的协议核心，两端各接原生音视频与输入。跨平台对照优先用已经提供四端分发入口的 Pylux。此次核对未安装 FluidPlay 或连接 PS5，Mac 首版估算继续以实测选定底座为前提。 [Pylux 四端安装说明](https://forward-technologies-llc.github.io/Pylux/setup/installation/)

## 行业证据和未决项

| 项目 | 可以支持的判断 | 现有边界 |
| --- | --- | --- |
| 索尼 PS Remote Play | 官方兼容和连接基线，Mac 专页说明 DualSense 有线反馈 | 同设备的实际延迟尚未对照。 [索尼 Mac 版](https://remoteplay.dl.playstation.net/remoteplay/lang/en/1100002.html) |
| Console Remote 28.0.12 | 本机 arm64 REA 显示 VideoToolbox 解码及插帧、MetalFX 空间缩放、Audio Unit、IOKit 导入。M2 Pro 探针报告支持前两项图像处理能力 | 3K、帧率和蓝牙触觉表现仍只有功能声明和静态线索。 [功能说明](https://apps.apple.com/us/app/console-remote/id6738534883?platform=mac) |
| PXPlay | v3.2.0 发布说明列出 Mac Metal 渲染、延迟模式和 HDR。是最相关的商业对照之一 | 具体性能与 Mac 蓝牙触觉范围仍需实测。 [PXPlay v3.2.0](https://github.com/streamingdv/PSPlay-Application-Hosting/releases/tag/v3.2.0_v9.0.0) |
| chiaki-ng v1.10.1 | 有正式安装包和公开 C 会话 API，能作为兼容及串流底座 | 公共问题 #746 涉及历史 Mac 冻结和显示问题，#891 记录异地数据通道失败。个案不能外推为总体失败率。 [Mac 问题](https://github.com/chiaki-ng/chiaki-ng/issues/746) · [异地问题](https://github.com/chiaki-ng/chiaki-ng/issues/891) |
| chiaki-ng-swift 与 core | 上游原生实现，有 C++23 独立协议库和原生媒体代码，两个仓库的 GitHub Releases 都为空，上游维护者公开了 TestFlight 测试入口 | Swift 目标是 Apple Silicon macOS 26+，README 要求 Xcode 27，本机已有 Xcode 27.0。新版 core 文档仍将 Windows/Android 标为未编译和未测试。 [Swift 仓库](https://github.com/chiaki-ng/chiaki-ng-swift) · [core 仓库](https://github.com/chiaki-ng/chiaki-ng-core) · [上游 TestFlight 公告](https://github.com/chiaki-ng/chiaki-ng/issues/746#issuecomment-6932322002) |
| macos-nativeplay、Framelift、P5M | 原生媒体、渲染、手柄和统计的公开项目，能读代码确认已实现的机制 | Mac 版本、HDR、异地及手柄反馈各有边界。作者自测不等于用户 M2 Pro 的实测。 [macos-nativeplay](https://github.com/rajatonit/macos-nativeplay) · [Framelift](https://github.com/talha90a1/framelift) · [P5M](https://github.com/beecrepaldi-afk/P5M-mac) |
| Pylux、PS-WRAP、PlayFX | Pylux 可做跨平台产品参考。PS-WRAP 可做基于 chiaki-ng 的产品化参考。PlayFX 可做图像处理体验对照 | PlayFX 当前 main 许可为专有，历史 v0.2.4 的 LICENSE 内容不同，须逐版本看许可。 [Pylux](https://github.com/ForWard-Technologies-LLC/Pylux) · [PS-WRAP](https://github.com/iDevGIS/PS-WRAP) · [PlayFX 当前许可](https://github.com/deblanco/PlayFX/blob/main/LICENSE) · [PlayFX 历史许可](https://github.com/deblanco/PlayFX/blob/v0.2.4/LICENSE) |

主线 v1.10.1 的相关文件使用 AGPL-3.0-only 带 OpenSSL 例外。Swift/core 当前 README 对商店例外的概述提到维护者，实际 LICENSE 中写的是 “grant you additional permission”，并继续保障接受者获取 Corresponding Source。适用范围应按锁定版本与整个组合核对。若采用这些组件对外分发，把对应源码的交付纳入发布计划。若产品必须闭源，先落实许可或独立底座，再另排工期。 [v1.10.1 文件许可](https://github.com/chiaki-ng/chiaki-ng/blob/v1.10.1/LICENSES/AGPL-3.0-only-OpenSSL.txt) · [Swift LICENSE](https://github.com/chiaki-ng/chiaki-ng-swift/blob/main/LICENSE) · [core LICENSE](https://github.com/chiaki-ng/chiaki-ng-core/blob/main/LICENSE) · [Apple 外部分发](https://developer.apple.com/macos/distribution/)

## 真机验收

同一台 M2 Pro、同一台 PS5、同一游戏、同一显示和网络配置。先比较 Console Remote、索尼官方、FluidPlay 和其余底座候选的 1080p60 SDR。验收包含 30 分钟连续游玩、手柄重连、断网恢复、窗口和全屏切换。记录掉帧、呈现间隔、重连耗时。用高帧率相机同时拍实体按键和画面，比较按键到画面的 p50、p95。后续将超分、HDR 和插帧分别开关进行对照，并记录芯片负载。当前调研覆盖选型所需的文档、源码、许可和已知问题，缺少本场景对照数据和压力测试，暂无性能排名。
