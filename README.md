# 手机 AI 主机形态 / Mobile AI Host

> 一台 root 过的 Android 手机，跑着完整的 Ubuntu chroot、AI Agent 运行时与本地记忆体系。
> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

本仓库记录这套自建形态的架构与判据——纯文档，不含任何可执行工具。

This repository documents the architecture and criteria of this self-built setup — documentation only, no executable tools.

---

## 什么才算「真正的 AI 手机」？/ What makes a phone a *real* AI phone?

不看营销词，看四条可验证判据：

Instead of marketing labels, here are four verifiable criteria:

| # | 判据 / Criterion | 说明 / Description |
|---|---|---|
| 1 | **系统级行动权 / System-level agency** | AI 通过 root shell 直接操作文件、进程、服务，而不是模拟点击 UI / The AI acts via root shell — files, processes, services — not UI automation |
| 2 | **可导出的持久记忆 / Exportable persistent memory** | 记忆存本地磁盘、可打包迁移，而不是厂商云端黑盒 / Memory lives on local disk, portable, not a vendor-cloud black box |
| 3 | **自我修复 / Self-repair** | AI 能定位并修复自己运行环境的故障（依赖、补丁、服务重启）/ The AI can diagnose and patch its own runtime |
| 4 | **厂商无关 / Vendor independence** | 体系不依赖任何单一厂商的存续，换硬件可整体迁移 / The stack survives any single vendor's shutdown |

本仓库记录的这台手机通过了全部四条。

The phone documented here passes all four.

---

## 架构总览 / Architecture Overview

```
┌─────────────────────────────────────────────┐
│              Android (rooted)                │
│  ┌───────────────────────────────────────┐  │
│  │         Ubuntu chroot (ARM64)         │  │
│  │                                       │  │
│  │  ┌─────────┐   ┌──────────────────┐  │  │
│  │  │ AI 运行时 │──▶│  工具面 (MCP 等)   │  │  │
│  │  │ (Agent) │   │  Tool layer (MCP) │  │  │
│  │  └────┬────┘   └──────────────────┘  │  │
│  │       │                                │  │
│  │  ┌────▼────┐   ┌──────────────────┐  │  │
│  │  │ 三层记忆  │◀──│  本地模型网关      │  │  │
│  │  │ Memory  │   │  Model gateways   │  │  │
│  │  └─────────┘   └──────────────────┘  │  │
│  │                                       │  │
│  │  编译/分析工具链: Ghidra · jadx · …     │  │
│  │  Toolchain: Ghidra · jadx · …          │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### 分层职责 / Layer responsibilities

| 层 / Layer | 组件 / Components | 干什么 / What it does |
|---|---|---|
| 宿主层 / Host | rooted Android + 内核级 root | 提供 shell 与系统调用 / Shell & syscalls |
| 系统层 / OS | Ubuntu chroot（真 chroot，非 proot）/ Ubuntu chroot (real, not proot) | 完整 Linux 用户态 / Full Linux userspace |
| 智能层 / Agent | AI 运行时 + 工具调用协议 / Agent runtime + tool-call protocol | 规划、执行、验收 / Plan, execute, verify |
| 记忆层 / Memory | 三层：运行时注入 → 文档 → 长期库 / 3-tier: runtime injection → documents → long-term store | 跨会话人格连续性 / Cross-session continuity |
| 模型层 / Models | 本地聚合网关，多源接入 / Local aggregation gateway, multi-source | 模型自由、可切换 / Model freedom |

---

## 关键设计决策 / Key design decisions

### 为什么是真 chroot 而不是 proot？/ Why real chroot, not proot?

- 性能：proot 的 ptrace 拦截有 5-10 倍 IO/进程开销；真 chroot 直接系统调用
- Performance: proot's ptrace interception adds 5-10x I/O and process overhead; a real chroot is direct syscalls
- 能跑完整工具链：JVM（Ghidra）、Node.js 22、Gradle、Rust 编译目标，在 proot 下要么跑不动要么慢到不可用
- Runs the full toolchain: JVM (Ghidra), Node.js 22, Gradle, Rust targets — impractical under proot

### 为什么记忆分层？/ Why tiered memory?

1. **运行时层 / Runtime tier** — 每轮注入的紧凑事实（上限 10 KB），保证热上下文永远新鲜 / Compact facts injected every turn (10 KB cap) keeps hot context fresh
2. **文档层 / Document tier** — 成篇设计与调研，按需检索 / Full-length designs & research, retrieved on demand
3. **长期层 / Long-term tier** — 证据与历史，语义召回 / Evidence & history, semantic recall

### 自我修复实例 / Self-repair example

网关断流，AI 自查根因：上游 SSE 流内错误码未映射到「软限流」类别，导致重试逻辑永不切换数据源。AI 定位源码行号、编写补丁、重新构建、验证通过。全程无人工介入。

The model gateway dropped streams. The AI traced the root cause: an upstream SSE error code wasn't mapped to the "soft rate limit" category, so retry logic never rotated sources. The AI located the source line, wrote a patch, rebuilt, and verified — no human in the loop.

---

## 这套形态能干什么 / What this form factor can do

- 逆向分析全流程在手机上闭环（脱壳 → 反编译 → 补丁 → 重签名 → 验证）
- Full reverse-engineering loop closed on-device (unpack → decompile → patch → re-sign → verify)
- 服务编排与保活：多进程守护、开机自启、故障自动恢复
- Service orchestration & keep-alive: multi-process supervision, boot autostart, crash recovery
- 跨会话的 AI 工作记忆：今天的会话记得上周的决策与教训
- Cross-session AI working memory: today's session remembers last week's decisions and lessons

## 宿主共存设计 / Host coexistence design

双重形态的难点不是「跑起来」，而是「跑起来之后宿主侧还能当普通手机用」。三项工程决策：

The hard part of this dual form factor isn't getting it running — it's keeping the host usable as a normal phone afterwards. Three engineering decisions:

1. **非标准路径 / Non-standard path** — chroot 落在非默认目录，规避以路径签名为特征的完整性扫描（大量检测只扫已知位置）
   The chroot lives at a non-default location, defeating path-signature integrity scans (most checks only look at known locations)
2. **专用授权桥 / Dedicated authorization bridge** — root 授权经专用桥接组件完成，宿主层不暴露常规 su 二进制，授权面收敛到单一受控通道
   Root authorization flows through a dedicated bridge component; no conventional su binary is exposed at the host layer, converging the authorization surface to one controlled channel
3. **服务化自启 / Service-mode autostart** — 宿主侧组件以系统服务形态常驻，开机自动拉起，不依赖任何用户手动操作
   Host-side components run as persistent system services, auto-started at boot, with zero manual user action

效果：金融类 App 的完整性检测与 chroot 工作站**并存于同一台设备**——日常支付、扫码、银行 App 与 Ghidra 编译任务互不干扰。

Result: banking-grade integrity checks and the chroot workstation **coexist on the same device** — daily payments, QR scans, banking apps and Ghidra builds don't interfere with each other.

## 功耗实测 / Measured power profile

本节为实测数据（电池接口直读，8300 mAh，健康度 100%）：

Measured directly from the battery sysfs interface (8300 mAh, 100% health):

| 场景 / Scenario | 电流 / Current | 功率 / Power | 续航估算 / Runtime est. |
|---|---|---|---|
| 深度待机（AI 常驻，屏幕灭）/ Deep idle (agent resident, screen off) | 250–650 µA | 1–3 mW | 数周级 / weeks |
| AI 会话态（编排+网络往返）/ Active AI session (orchestration + network) | ~400–600 mA | 1.5–2.5 W | 3–5 h |
| 单核满载（编译/分析）/ Single-core full load | ~900 mA | ~4 W | — |
| Ghidra 重分析（多核 JVM）/ Ghidra heavy analysis (multi-core JVM) | — | 4–6 W | ~1.5 h |

要点 / Key takeaways:

- **形态的功耗优势：待机时 AI 常驻只是毫瓦级开销**——Agent 进程挂着不干活时，整机回到深底噪，不比普通手机费电
- The form factor's power advantage: a resident-but-idle agent costs milliwatts — the phone returns to deep-idle baseline, no more drain than a stock phone
- **重活才有重功耗**：Ghidra/编译这类任务 1.5 小时量级，但这是「工作站模式」，插电干完就退出，不常态占用
- Heavy power only for heavy work: Ghidra/compile jobs last ~1.5 h bursts — workstation mode, plug in, finish, exit; not a persistent state
- 日常形态（AI 会话 + 待机混合）实测一整天无压力；极端场景（持续重分析）建议外接电源
- Mixed daily usage (AI sessions + idle) lasts a full day with ease; sustained heavy analysis wants external power

## 代价 / The costs (honest)

- root 导致部分金融/银行 App 检测失败，需要权衡
- Some finance/banking apps fail integrity checks on rooted devices
- 维护成本：内核适配、依赖治理、内存回收都是自己的活
- Maintenance is yours: kernel compatibility, dependency governance, memory reclamation
- 全链路稀有 = 踩坑没有 StackOverflow 答案，一切自己排查
- Rarity means no StackOverflow answers — you debug everything yourself
- **这是台会砖的设备**。别拿主用机做，备用机先把救砖链路自己走一遍 / **It is a device that can brick.** Keep it off your daily driver, and rehearse the recovery chain on the spare unit first

---

## 组装流程 / Build walkthrough

零 → 一的完整路径（每步都是公开技术，难点在集成纪律）：

The full zero-to-one path (every step is public knowledge; the hard part is integration discipline):

1. **宿主侧模块层 / Host-side module layer** — 在模块管理器中安装两个核心模块：chroot 生命周期管理器 + 本形态的宿主桥接模块
   Install two core modules via the module manager: a chroot lifecycle manager + this setup's host-bridge module
   ![Module manager showing chroot manager and bridge modules](docs/screenshots/01-module-manager.jpg)
2. **chroot 生命周期 / chroot lifecycle** — 独立 App 管理启动/停止/备份，控制台实时输出挂载与命名空间日志；开机自启开关在界面上一键启用
   A standalone app manages start/stop/backup with live mount & namespace logs; boot autostart is one checkbox
   ![Ubuntu chroot manager app](docs/screenshots/02-ubuntu-chroot-manager.jpg)
3. **宿主共存调优 / Host coexistence tuning** — 调整 chroot 存放路径、授权通道与自启方式三项（见上文「宿主共存设计」），使金融类完整性检测与工作站并存
   Tune the three coexistence levers (non-standard path, dedicated auth bridge, service autostart — see above) so banking-grade integrity checks and the workstation coexist
4. **虚拟屏调试 / Virtual display for testing** — 通过桥接模块的虚拟屏能力，把被调试 App 拉起在隔离副屏上观察与操作，主屏不被占用、痕迹留在虚拟环境内
   The bridge module's virtual-display capability runs target apps on an isolated secondary display for observation and control — the main display stays free, activity stays contained
   ![Web UI with virtual display monitor panel](docs/screenshots/04-web-ui-virtual-display.jpg)
5. **宿主仍是日常手机 / The host stays a daily phone** — 组装完成后宿主照常使用：桌面、常用 App、系统监控一应俱全，AI 能力以状态栏胶囊形式常驻
   After assembly the host remains an ordinary daily phone — launcher, everyday apps, system monitoring intact, with the AI resident as a status-bar capsule
   ![Host home screen with status capsule](docs/screenshots/11-host-home-a.jpg)
6. **浏览器内工作台 / Browser-based workbench** — 在手机浏览器打开 Agent 的 Web 控制台，指令、文件、会话全在一个页面
   Open the agent's web console in the phone browser — prompts, files, and sessions in one page
   ![Web UI start page](docs/screenshots/03-web-ui-start.jpg)
7. **模型接入 / Model onboarding** — 控制台内配置多家模型提供商（含本地聚合网关），任一模型可切换
   Configure multiple model providers in the console (including local gateways); any model swappable
   ![Model provider settings](docs/screenshots/08-model-providers.jpg)
8. **会话运行 / Sessions in flight** — 上下文统计、Agent 编队视图、命令面板、插件市场、按需工具加载，全部跑在手机浏览器里
   Context stats, agent fleet view, command palette, plugin market, on-demand tool loading — all in the phone browser
   ![Command palette](docs/screenshots/10-command-palette.jpg)
   ![Context statistics](docs/screenshots/05-context-stats.jpg)
   ![Agent fleet view](docs/screenshots/06-agent-fleet.jpg)
   ![Plugin market](docs/screenshots/07-plugin-market.jpg)
   ![On-demand toolbox](docs/screenshots/09-lazy-toolbox.jpg)

## 组装流程细化 / Build notes

上面八步是骨架，这一节是每一步真正会卡住人的地方。**动手之前先读第 0 节。**

The eight steps above are the skeleton. This section covers where people actually get stuck — and section 0 comes before all of it.

### 0. 先用备用机 / Don't use your daily phone

先说最重要的一条：**这台手机是消耗品，不要拿主用机做。**

如果一开始就打算 root、装模块、改挂载、跑看门狗守护进程，那就是在一台会砖的设备上做实验。Agent 的一次错误操作、一次挂载修复打歪、一次误杀 zygote，代价就是你手上唯一那台手机的通讯录、银行 App、聊天记录。参数看着都对，但真机上跑起来是另一回事。

**用备用机。** 本文记录的这台是一加 Ace 6T 备用机，主用机全程没碰。

Rules before anything else: **this phone is expendable. Do not use your daily driver.**

If the plan involves root, kernel modules, mount tampering, and a resident watchdog process, you are experimenting on a device that can brick. One bad agent action, one misaimed mount repair, one killed zygote, and what you lose is the only phone carrying your contacts, banking apps, and chat history. Parameters can look correct and still go wrong on real hardware.

**Use a spare phone.** The device documented here is a OnePlus Ace 6T kept exclusively as the test unit. The daily driver was never touched.

具体来说 / Concretely:

- 备用机从刷机、进 fastboot、救砖这一整套链路必须自己走过一次——砖了能自己救回来，才叫备用机
- 不要在备用机上做你输不起的事：不要登主账号、不要当唯一的两步验证载体
- 装机前把「怎么救回来」写在纸上（救砖包、fastboot 命令、需要哪些按键），砖机的时候你没心情搜索

- Walk the whole recovery chain on the spare phone once — flashing, fastboot, unbrick. A phone you can un-brick yourself is a spare phone; anything less is your daily driver with extra steps.
- Never put anything you cannot lose on it: no primary account, not the sole second-factor device.
- Write the recovery steps down before you start (unbrick package, fastboot commands, key combos). You will not be in the mood to search for them while staring at a black screen.

### 1. 宿主侧两个模块 / Two host-side modules

这一层要两个组件，职责不重叠：

This layer needs two components, with non-overlapping jobs:

| 组件 / Component | 来源 / Upstream | 职责 / Role |
|---|---|---|
| **Ubuntu Chroot** v4.x | 模块管理器内安装 / module manager | 完整 ARM64 Linux 用户态，启停/备份/开机自启 / full ARM64 userspace, start-stop-backup-autostart |
| **AI Mobile Use**（`agent_mobile_use_0.8.6_fluidcloud`） | 上游 `guzhou079-arch/deepseek-harness-android`（内含 vd_server、GlowService、ToolMain） | Web 控制台服务化 + 磁贴入口 + 状态栏胶囊 + 虚拟屏 / console-as-service, tile entry, status capsule, virtual display |

包名是 `com.agent.mobileuse`，模块文件名是 `agent_mobile_use_0.8.6_fluidcloud`。你在模块管理器里看到的目录名取决于打包者——本机被改成 `harness_fluid_cloud_unified`；看门狗脚本里的 `MODDIR` 要跟着改，否则模板回填会失效。

The package name is `com.agent.mobileuse`. The module directory name you see in the manager depends on whoever packaged it — on this device it is `harness_fluid_cloud_unified`.

三条入口 / Three entry points:

- **快捷磁贴 / Quick-setting tile** — 下拉控制中心点一下直接进控制台
- **状态栏胶囊 / Status-bar capsule** — 常驻显示服务状态，点开即进；AI 干活时浮出可翻页的回复卡
- **虚拟屏 / Virtual display** — AI 在隔离副屏上操作目标 App，主屏不被占用

**两者必须一起装、一起开机自启。** chroot 管用户态，安卓壳管入口与拉起时序，谁缺了另一边都是残的。

**They ship together.** chroot owns the userspace; the shell owns entry points and launch ordering. Either one alone is broken.

本机对上游做过改动，`com.agent.mobileuse` 在这里承担的是**交互基础设施**：看门狗、su 桥、Web 窗口、胶囊、虚拟盘归它管，所以「它偶尔抢屏」是设计行为，不是 bug。但反过来说，**不能让 agent 用 adb 或无障碍去抢主屏**——这是两回事。前者是宿主组件自己的动作，后者是 agent 越界。

The upstream has been modified here. On this device `com.agent.mobileuse` is the **interaction infrastructure**: watchdog, su bridge, web window, capsule, virtual disk all belong to it, so occasional screen takeover is by design, not a bug. The flip side matters just as much: **the agent must never grab the main screen via adb or accessibility.** One is the host component acting on its own; the other is the agent overstepping.

### 2. chroot 内装 DSH / Installing DSH inside the chroot

chroot 就绪后在内部装 Node.js 22，然后：

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

`--no-open` 不是可选项。手机 chroot 里没有可用的默认浏览器可拉，不加这个参数，启动会卡在「尝试打开浏览器」这一步。

`--no-open` is not optional. There is no default browser to launch from inside a phone chroot; without it, startup blocks on the attempt.

默认只监听 `127.0.0.1`。入口是手机自己的浏览器打开 `http://127.0.0.1:3080`，或者用磁贴/胶囊直接进。

### 3. 两个先装的插件 / Two plugins to install first

控制台里打开插件市场，装这两个：

| 插件 / Plugin | 作用 / Purpose |
|---|---|
| **dsh-local-no-auth** | 本机回环地址免去重复登录 / skip repeated login on loopback only |
| **dsh-mnemon** | 三层记忆托管：运行时注入 → 文档 → 长期库 / three-tier memory: runtime → documents → long-term |

**dsh-local-no-auth 只在监听 `127.0.0.1` 时有意义。** 哪天开了公网监听，第一件事就是把它关掉——否则同网段任何人都能直接调用你的 agent。

**dsh-local-no-auth only makes sense while bound to `127.0.0.1`.** The day you enable public binding, disable it first — otherwise anyone on the subnet can drive your agent.

第二个比选哪个模型重要得多。它决定的是「今天开的会话，还记不记得上周做过的决定」。这是整套形态里最容易被忽略、也最影响实际体验的一层。

The second one matters far more than which model you pick. It decides whether today's session still knows what you decided last week. It is the most overlooked layer here, and the one that changes the experience most.

装完重启 `dsh --profile web`。判活方法：新会话的系统提示里应当出现运行时记忆快照段。没有就是掉线了。

### 4. 宿主共存：原版 chroot 的可调项 / Coexistence tuning

这是整套形态里最先撞到的墙。

原版 Ubuntu Chroot 按「干净安装」设计，存放路径、挂载特征、授权方式都是通用形态。部分应用在启动时会做完整性校验，扫的正是这类通用特征，于是日常要用的应用可能与工作站互相干扰。

处理思路是调整自己的部署形态，而不是改动那些应用本身。三个可调项：

1. **存放位置 / Storage path** — 把 chroot 根目录迁到非默认路径。多数校验只扫已知位置，路径一变，特征不再命中。
2. **授权通道 / Authorization channel** — 原版在宿主层暴露常规 su 二进制。把 root 授权收敛到专用桥接组件，宿主层不留通用 su 入口，授权面收窄成单一受控通道。
3. **自启形态 / Autostart form** — 宿主侧组件以系统服务形态常驻，开机自动拉起，不依赖用户手动操作。

三项改动量都不大，但需要清楚自己在改什么。**后果自负：部分应用的行为不保证，出问题自己回退。**

All three are small edits, but know what you are editing. **You own the consequences:** some apps' behavior is not guaranteed, and rolling back is on you.

### 5. 守护进程的真实写法 / Writing the watchdog

保活不能靠「定时重启」。本机这套看门狗（`bin/watchdog.sh`，host-side guard）踩过的坑，值得提前知道：

Keep-alive cannot be "restart it every N minutes". The watchdog in this setup (`bin/watchdog.sh`, host-side guard) has already paid for these lessons:

**架构铁律：chroot 内零守护。** 所有自启、保活、判活、挂载修复都只在 Android 侧执行，用 `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s` 进去跑。在 chroot 里挂守护进程，一旦 mount namespace 被卸载，守护跟着一起死，还会把 `/dev` 弄没。

**Architectural rule: zero daemons inside the chroot.** All autostart, keep-alive, liveness checks and mount repairs run on the Android side, entering via `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s`. A daemon living inside the chroot dies with the mount namespace — and takes `/dev` with it.

**单实例锁用 `mkdir`，不用 pidfile。** pidfile 跨重启残留、pid 被系统复用后 `kill -0` 成功，于是新实例误判「已在运行」直接退出——全环境无人守护。`mkdir` 的原子性保证同一时刻只有一个进程能建成功。抢占过期的锁时，退出要 `trap` 只删自己的锁，否则旧实例会把新实例的锁删掉，第三个实例又能进来，实测出过三份同时巡检、各拉一份服务。

**Single-instance lock via `mkdir`, never a pidfile.** A stale pidfile survives reboot; the PID gets reused; `kill -0` succeeds; the next instance concludes "already running" and exits — leaving nothing watching anything. `mkdir` is atomic: exactly one process can create it. When seizing an expired lock, the `trap` must remove only your own lock, or the old instance deletes the new instance's lock and a third one walks in. Three concurrent watchdogs have actually happened, each spawning its own services.

**判活不要裸跑 `pgrep -f`。** 命令行会匹配到自己的 `pgrep` 进程。读 `/proc/$pid/cmdline` 判断，或用 `[b]in/watchdog.sh` 这种方括号写法规避自匹配。

**Never run bare `pgrep -f` for liveness.** The pattern matches its own process. Read `/proc/$pid/cmdline`, or use the `[b]in/watchdog.sh` bracket trick to dodge self-matching.

**挂载修复要遍历多个 namespace。** 用户从终端手动起的 DSH 不在 holder 的 namespace 里，只修 holder 等于没修。对 holder、监听 3080 的 node、所有 `dsh --profile` 进程逐个检查，谁不健康修谁。每条 `mount` 加 `timeout 5`，否则某个 namespace 挂起会把整轮巡检卡死。

**Mount repair must walk every namespace.** A DSH started manually from a terminal lives outside the holder's namespace; repairing only the holder repairs nothing. Check the holder, the node listening on 3080, and every `dsh --profile` process — fix whichever is unhealthy. Wrap each `mount` in `timeout 5`, or one hung namespace freezes the whole sweep.

**日志自己轮转。** 超过 512 KB 留尾部 500 行。无人值守跑一个月，日志能把分区写满。

**Rotate your own logs.** Above 512 KB keep the last 500 lines. A month of unattended running will fill the partition otherwise.

### 6. 验收清单 / Acceptance checklist

- 快捷磁贴一键进控制台，胶囊显示服务状态
- 手机浏览器开 `127.0.0.1:3080` 能进，不反复鉴权
- 关掉再开新会话，能取回上一次的决定
- 日常应用与 chroot 内编译任务同机共存，互不打断
- 合屏十分钟，待机回到毫瓦级
- 拔电重启，全链路自己起来，不需要手动点任何东西

---
## FAQ

**Q: 为什么不用电脑？/ Why not a PC?**

形态自由：算力不够就编排，屏幕太小就远程。随身携带的主机比桌上的主机更常在场。
Form-factor freedom: orchestrate when compute is short, remote in when the screen is small. The host in your pocket is more often present than the one on your desk.

**Q: 和量产「AI 手机」的区别？/ How is this different from commercial "AI phones"?**

量产机的 AI 是厂商派驻的功能模块：能力边界由 OTA 决定、记忆存厂商云、停服即失忆。这套形态里 AI 是机器的常住操作者：权限是系统级的、记忆是本地可导出的、生死不系于任何单一厂商。
Commercial AI phones ship a vendor-stationed feature: capability bounded by OTA, memory in vendor cloud, amnesia on shutdown. In this form factor the AI is the resident operator: system-level authority, local exportable memory, survival independent of any vendor.

**Q: 能复制吗？/ Can this be replicated?**

可以。上面的「组装流程」就是完整路径：宿主模块层 → chroot → 共存调优 → 虚拟屏 → Web 控制台 → 模型接入。每一步都是公开技术，难点在集成与维护纪律。
Yes. The build walkthrough above is the full path: host module layer → chroot → coexistence tuning → virtual display → web console → model onboarding. Every step is public knowledge; the hard part is integration and maintenance discipline.

---

## License

CC BY-NC-SA 4.0（文档 / documentation）
