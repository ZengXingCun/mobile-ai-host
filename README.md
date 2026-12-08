# 手机 AI 主机形态 / Mobile AI Host

**把一台一加改成了能跑 AI 的 Linux 工作站 —— 现在它是我唯一的手机。**

**I turned a OnePlus into an AI-capable Linux workstation — and now it is the only phone I carry.**

> 一台 root 过的 Android 手机，跑着完整的 Ubuntu chroot、AI Agent 运行时与本地记忆体系。
> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

**简体中文** | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

本仓库记录这套自建形态的架构与判据——纯文档，不含任何可执行工具。

This repository documents the architecture and criteria of this self-built setup — documentation only, no executable tools.

---

## 目录 / Contents

文章很长，按「是什么 → 怎么用 → 怎么搭 → 参考」四段组织。**只看前两段也能读懂这套东西是什么。**

Long read. Organised as **what it is → what you do with it → how to build it → reference**. **The first two parts alone explain the idea.**

### 一 · 是什么 / What it is

| # | 章节 / Section | 一句话 / In one line |
|---|---|---|
| 1 | [什么才算「真正的 AI 手机」](#什么才算真正的-ai-手机-what-makes-a-phone-a-real-ai-phone) | 四条可验证的判据 |
| 2 | [架构总览](#架构总览--architecture-overview) | 一张图看完所有组件 |
| 3 | [关键设计决策](#关键设计决策--key-design-decisions) | 为什么这么选 |
| 4 | [这套形态能干什么](#这套形态能干什么--what-this-form-factor-can-do) | 能力清单 |

### 二 · 怎么用 / What you do with it

| # | 章节 / Section | 一句话 / In one line |
|---|---|---|
| 5 | [虚拟屏：你刷视频，它在副屏点外卖](#虚拟屏你刷视频它在副屏点外卖--the-virtual-display-you-watch-videos-it-orders-food) | 你刷视频，它在副屏干活 |
| 6 | [虚拟屏当调试沙箱：hook 与抓包](#虚拟屏当调试沙箱hook-与抓包主屏照常--the-virtual-display-as-a-debug-sandbox) | 不占主屏的调试与抓包 |
| 7 | [远程控制：路由器 / 服务器 / NAS](#远程控制手机就是随身的运维终端--remote-control-the-phone-as-a-pocket-ops-terminal) | 把自己散落的设备拉进一张网 |
| 8 | [和桌面端 agent 协同](#和桌面端-agent-协同躺床上蹬模型--cooperating-with-a-desktop-agent) | 躺床上蹬模型 |

### 三 · 怎么搭与代价 / How to build it

| # | 章节 / Section | 一句话 / In one line |
|---|---|---|
| 9 | [宿主共存设计](#宿主共存设计--host-coexistence-design) | 让它能当主力机 |
| 10 | [功耗实测](#功耗实测--measured-power-profile) | 几种场景的电流 |
| 11 | [代价](#代价--the-costs-honest) | 诚实的那一面 |
| 12 | [组装流程](#组装流程--build-walkthrough) | 八步骨架 |
| 13 | [完整部署流程](#完整部署流程--full-deployment-walkthrough) | 带验证命令的零到一 |
| 14 | [组装流程细化](#组装流程细化--build-notes) | 每步会卡在哪 |

### 四 · 参考 / Reference

| # | 章节 / Section | 一句话 / In one line |
|---|---|---|
| 15 | [FAQ](#faq) | 三个常见问题 |
| 16 | [实测证据](#实测证据--live-evidence) | 本机实时读数 |
| 17 | [关于链接与分享](#关于链接与分享--on-links-and-sharing) | 为什么链接给得克制 |
| 18 | [交流](#交流--contact) | Issues 优先 |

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

两张图分开看：**先看一台手机里有什么，再看多台设备怎么连。**

Two diagrams, read in order: **what is inside one phone, then how several machines connect.**

### 图一 · 单机 / Diagram 1 · one phone

```
                    你 / You
        主屏 · 快捷磁贴 · 状态胶囊
                     │
                     ▼
┌──────────────────────────────────────────────────────┐
│  Android (rooted)                                    │
│                                                      │
│  虚拟屏 VirtualDisplay  ← agent 在此操作目标 App     │
│  快捷磁贴 / 状态胶囊    ← 你进入控制台的入口         │
│  service.d + 看门狗     ← chroot 与服务的存活        │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │  Ubuntu chroot (ARM64)                         │  │
│  │                                                │  │
│  │    感知 Perception                             │  │
│  │     控件树 → OCR → 视觉模型                    │  │
│  │                                                │  │
│  │    DSH Web :3080                               │  │
│  │     ├── 记忆 Memory  运行时 / 文档 / 长期      │  │
│  │     ├── 工具链   Ghidra·jadx·frida·mitmproxy   │  │
│  │     └── 模型网关 :<gw-a> :<gw-b>               │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**这张图回答「一台手机能干什么」。** 三段式：宿主提供权限、chroot 提供完整 Linux、DSH 在 chroot 里干活。虚拟屏让 agent 有独立工作台，不占你的主屏。

**This diagram answers "what can one phone do".** Three stages: host provides privilege, chroot provides a full Linux, DSH works inside it. The virtual display keeps your main screen yours.

### 图二 · 多设备 / Diagram 2 · several machines

```
                   手机 / Phone
          ┌──────────────────────────────┐
          │ DSH      :3080               │
          │ 模型网关  :<gw-a> :<gw-b>    │
          └───────────┬──────────────────┘
                      │
              EasyTier 覆盖网络
              10.<a>.<b>.0/24
              ◀────────────▶
              双向：谁都能调谁
                      │
   ┌──────────┬───────┴───────┬──────────┐
   │          │               │          │
 路由器     服务器          桌面 DSH     NAS
 :网关                       :网关      未实测
                 （还可继续加节点）
```

**这张图回答「这些设备怎么协作」。** 三个要点：

**This diagram answers "how these machines cooperate".** Three points:

1. **画的是手机视角，实际拓扑是 mesh。** 任意两个节点都能直达，不是必须以手机为中心——画成星型只是为了好读。
2. **双向。** 手机能调路由器、服务器、桌面；桌面也能调手机的模型网关。方向取决于那一刻谁需要什么，没有「主机 / 从机」之分。
3. **模型走另一条路。** 设备之间走覆盖网络，模型请求各自走公网 API，两条路互不干扰。

> **图里的 `:<gw-a>` `:<gw-b>` `10.<a>.<b>` 是占位符。** 端口和网段都由你在配置里自己定，写什么都可以，只要两端一致。本文一律打码——真实端口和网段是环境指纹，写出来既没有参考价值，又可能被拿去比对。

1. **Drawn from the phone's viewpoint; the real topology is a mesh.** Any two nodes reach each other directly — the star is only for readability.
2. **Bidirectional.** The phone can call the router, the server, the desktop; the desktop can call the phone's gateway. Direction depends on the moment, not on a host/client split.
3. **Models take a different path.** Devices talk over the overlay; model requests go to public APIs.

### 两张图连起来看 / Joining the two

| 想要 / You want | 看哪张 / Which diagram | 涉及组件 / Components |
|---|---|---|
| 手机自己干活（点外卖、跑脚本） | 图一 | 虚拟屏 + DSH + 感知栈 |
| 手机调别的机器（运维、下发任务） | 图二，往外出 | EasyTier + SSH / agent 协议 |
| 别的机器用手机的模型额度 | 图二，往里进 | EasyTier + 网关 :<gw-a> / :<gw-b> |
| 手机 + 桌面一起跑一个长任务 | 两张都要 | 图一提供判断与确认，图二提供算力 |

| **Phone works alone** (order food, run scripts) | Diagram 1 | virtual display + DSH + perception |
| **Phone drives another machine** (ops, dispatch) | Diagram 2, outbound | EasyTier + SSH / agent protocol |
| **Another machine uses the phone's model quota** | Diagram 2, inbound | EasyTier + gateway :<gw-a> / :<gw-b> |
| **Phone and desktop on one long job** | both | Diagram 1 for judgment, Diagram 2 for compute |

### 分层职责 / Layer responsibilities

| 层 / Layer | 组件 / Components | 干什么 / What it does |
|---|---|---|
| 接入层 / Access | 主屏 + 快捷磁贴 + 状态胶囊 / main screen, tile, capsule | 你看见和进入的界面 / what you see and enter through |
| 宿主层 / Host | rooted Android + 内核级 root + 虚拟屏 / rooted Android, kernel root, virtual display | shell、系统调用、独立副屏 / shell, syscalls, isolated secondary display |
| 系统层 / OS | Ubuntu chroot（真 chroot，非 proot）/ Ubuntu chroot (real, not proot) | 完整 Linux 用户态 / full Linux userspace |
| 智能层 / Agent | AI 运行时 + 工具调用协议 + 感知栈 / agent runtime, tool protocol, perception stack | 规划、执行、验收、看界面 / plan, execute, verify, see the UI |
| 记忆层 / Memory | 三层：运行时注入 → 文档 → 长期库 / 3-tier memory | 跨会话连续性 / cross-session continuity |
| 网络层 / Network | **EasyTier 覆盖网络** / EasyTier overlay | 把散落各处的自有设备拉进一个固定网段 / pull your scattered devices into one fixed subnet |
| 远端层 / Remote | 路由器 · 服务器 · 桌面 DSH · NAS / router, server, desktop DSH, NAS | 被管理、被调用、被协作者 / managed, invoked, cooperated with |
| 模型层 / Models | 本地聚合网关，多源接入 / local aggregation gateway, multi-source | 模型自由、可切换 / model freedom, swappable |

**注意「网络层」在架构里的位置。** 它不是手机内部的一层，而是**手机伸出去的那条臂**。没有它，这台设备只是一台很强的单机；有了它，它才是控制面。

**Note where the network layer sits.** It is not a layer inside the phone — it is **the arm the phone extends outward**. Without it this is a very capable single machine; with it, it is a control plane.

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

### 为什么用覆盖网络，而不是端口映射 / Why an overlay, not port forwarding

传统远程管理是在路由器上开端口、把公网流量导进内网。这套做法在家庭宽带上有三个硬伤：**没有固定公网地址**、**运营商可能做多层地址转换**、**每开一个端口就多一个暴露面**。

Classic remote management opens ports on the router and funnels public traffic inward. On home broadband that has three hard problems: **no stable public address**, **carrier-grade address translation**, and **every open port is one more exposed surface**.

覆盖网络把这三个问题一起消掉：每个设备拿到一个**永远不变的虚拟地址**，不需要任何公网端口，节点之间直连打洞，打不通才走中继。代价是多一层软件、多一份配置，但换来的是「不管设备在哪个网络里，地址永远是这个」。

An overlay removes all three at once: every device gets a **permanent virtual address**, no public port is needed, peers punch through directly and fall back to a relay only when they cannot. The cost is one more piece of software and one more config; what you buy is "the address is always the same, wherever the device happens to be".

### 为什么手机能同时当终端和控制器 / Why one phone can be both terminal and controller

因为分工是**按延迟需求切的**，不是按算力切的。你手上要做的判断是秒级的（要不要付款、这份结果对不对），重活是分钟到小时级的（编译、分类、扫描）。前者必须在你手里，后者可以交给任何一台在网的机器。

Because the split follows **latency requirements**, not raw compute. Judgments in your hand are second-scale (pay or not, is this result right); heavy work is minute-to-hour scale (compile, classify, scan). The former must be with you; the latter can go to any machine on the network.

这也是为什么架构图里「你」在那个位置：**判断留在人这里，执行才往下走。**

Which is why "you" sit where they do in the diagram: **judgment stays with the human; execution goes down the chain.**

---

## 这套形态能干什么 / What this form factor can do

- 逆向分析全流程在手机上闭环（解包 → 反编译 → 补丁 → 重签名 → 验证）
- Full reverse-engineering loop closed on-device (unpack → decompile → patch → re-sign → verify)
- 服务编排与保活：多进程守护、开机自启、故障自动恢复
- Service orchestration & keep-alive: multi-process supervision, boot autostart, crash recovery
- 跨会话的 AI 工作记忆：今天的会话记得上周的决策与教训
- Cross-session AI working memory: today's session remembers last week's decisions and lessons
- **虚拟屏上并行操作**：你在主屏刷视频、打游戏，agent 在副屏把外卖点了——两块屏互不干扰（下节详解）
- **Parallel operation on a virtual display**: you scroll videos or play a game on the main screen while the agent orders food on the secondary one — the two never interfere (detailed in the next section)
- **虚拟屏当调试沙箱**：hook、抓包、分析目标 App 全在副屏进行，主屏可以照常玩；崩溃不影响你正在做的事
- **A virtual display as a debug sandbox**: hooks, traffic capture and analysis run on the secondary screen while the main one stays yours; a crash does not disturb what you were doing

## 虚拟屏：你刷视频，它在副屏点外卖 / The virtual display: you watch videos, it orders food

这是这套形态里最容易被误解、也最值钱的一个能力。**它不是「agent 抢了你的屏幕帮你干活」，而是「另一边屏幕上多了一个操作者」。**

This is the most misunderstood and most valuable capability here. **It is not "the agent takes over your screen to work for you" — it is "a second operator on a second screen".**

### 两块屏为什么互不干扰 / Why two screens do not interfere

Android 的虚拟屏是一个**独立的 Display 实例**，有自己的一套合成、自己的触摸注入通道。关键在两点：

A virtual display on Android is an **independent Display instance** with its own composition and its own touch injection channel. Two things matter:

| 环节 / Stage | 主屏 / Main display | 虚拟屏 / Virtual display |
|---|---|---|
| 画面合成 / composition | 主屏 SurfaceFlinger 输出 | 独立 displayId，合成到缓冲区，不上屏 |
| 触摸注入 / touch injection | `input -d 0` | `input -d <displayId>`，事件只投递给该屏 |
| 前台应用感知 / app awareness | 正常 | 应用只知道自己在另一块屏上，看不到主屏 |

所以你在主屏刷视频、打游戏时，agent 在副屏点击，**触摸事件根本不会进入主屏的输入队列**。主屏那个前台应用连「有别人在点东西」都不知道。

So while you scroll videos or play a game on the main screen, the agent taps on the secondary one — and **those touch events never enter the main display's input queue**. The app in the foreground does not even know something else is being tapped.

```sh
# 看一眼当前有几块屏，各自的 displayId
dumpsys display | grep -E "mDisplayId|DisplayDeviceInfo" | head
```

### 感知怎么做：四层，从便宜到贵 / Perception: four tiers, cheap to expensive

agent 要「看见」并点击，靠的不是模型直接看图，而是四级递进——**能用便宜的就绝不用贵的**：

The agent does not look at pixels first. It walks four tiers and **never spends more than the tier requires**:

| 层 / Tier | 手段 / Method | 体积 / Size | 覆盖 / Coverage |
|---|---|---|---|
| 1 | **控件树 / UI tree** — `dump_ui` 拿 text / resource-id / content-desc / bounds，按规则匹配 | 0 | 标准控件，最快最准 |
| 2 | **OCR** — rapidocr（PaddleOCR 的 ONNX 版），中文整行识别强 | ~3.5 MB | 自绘界面、图片里的文字 |
| 3 | **图标检测** — OmniParser int8，只给 bbox 不给语义 | 按需 | 无文字的纯图标按钮 |
| 4 | **语义定位** — Florence-2 int8，英文语义理解 | ~262 MB | 前三层都定不下来时的兜底 |

**前三层合计约 3.5 MB，能覆盖 90% 以上的界面操作。** 第四层默认根本不加载——只在真的需要时载入，单次任务单次加载，任务结束立刻卸载。

**Tiers 1–3 together are about 3.5 MB and cover over 90% of UI interactions.** Tier 4 is not loaded by default; when it is, it is loaded for a single task and unloaded immediately after.



这就是为什么它能跑在手机上：**大部分时候它根本没在跑模型，只是在读控件树。**

That is why this runs on a phone at all: **most of the time it is not running a model, just reading the UI tree.**

### 模型的生命周期：为什么它不常驻内存 / Model lifecycle: why nothing stays resident

上一段说第四层默认不加载。**这一点是这套方案能在手机上成立的真正原因**，值得单独讲清楚。

The previous paragraph says tier 4 is not loaded by default. **That single fact is why this works on a phone at all** — it deserves its own explanation.

#### 加载前四道闸 / Four gates before loading

模型不是「点一下就能用」的东西。每次加载前依次校验，任一不过就直接返回 `model_unavailable`，**回落走规则和 OCR 路径**，不阻塞任务：

A model is not something you just "switch on". Four checks run in order before every load; any failure returns `model_unavailable` and **falls back to rule/OCR**, without blocking the task:

| 闸 / Gate | 校验 / Check | 不过怎么办 / On failure |
|---|---|---|
| 1 | 清单哈希 / manifest hash | 拒绝加载，报文件损坏 |
| 2 | 动态库可解析 / shared libs resolve | 拒绝加载，报缺依赖 |
| 3 | 可用内存 ≥ 1800 MB / free memory ≥ 1800 MB | 拒绝加载，避免触发系统 OOM |
| 4 | 模型目录只读 / model dir read-only | 拒绝加载，防止运行期被改写 |

第三道闸是硬门槛：**内存不够就不加载，而不是加载了再被系统杀掉。** 后者会在你主屏上随机杀进程，前者只是一个降级返回。

The third gate is the important one: **insufficient memory means refuse, not load-and-get-killed.** The latter kills random processes on your main screen; the former is just a degraded return.

#### 卸载六步，一步不能跳 / Six unload steps, none skippable

每次视觉调用结束——不管成功、失败、中止还是超时——都走同一套卸载序列：

Every vision call ends the same way — success, failure, abort or timeout:

1. 释放权重映射（`munmap` / 后端 release）
2. 清空 KV Cache
3. 销毁推理进程/线程组（`SIGTERM` → 3 秒 → `SIGKILL`）
4. 关闭 GPU / OpenCL / NPU / HTP 句柄
5. `malloc_trim(0)` 把堆还回去
6. 比对 `/proc/meminfo` 前后的可用内存

**为什么必须六步都做。** 只 kill 进程，GPU/OpenCL 句柄可能还挂着；只 munmap 权重，推理线程还活着；不清 KV Cache，下一次加载会从脏状态开始。**任何一步跳过，表现都是「卸载了但内存没回来」**，而这种泄漏在手机上是致命的——你只有十几 GB，不是六十四。

**Why all six.** Kill the process and GPU/OpenCL handles may persist; unmap the weights and threads still live; skip the KV cache and the next load starts dirty. **Skip any step and the symptom is "unloaded but memory never came back"** — fatal on a phone with 12–16 GB, not 64.

#### 泄漏怎么判定、怎么止损 / How leaks are detected and contained

| 判据 / Criterion | 阈值 / Threshold | 动作 / Action |
|---|---|---|
| 卸载前后可用内存差 / delta after unload | ≤ 8%（约 110 MB） | 正常 / normal |
| 超过 / exceeded | > 8% | 标记 `backend_leak` 写审计日志 / flag and audit-log |
| 连续 / consecutive | 3 次 | 该后端直接禁用，直到手工修复 / backend disabled until fixed manually |

**连续三次就熔断，不是「再试一次看看」。** 熔断状态写到 `state/audit/backend_disabled.json`，此后该后端的 `load` 直接返回 `model_unavailable`，直到你手工删掉这个文件。一个会泄漏的后端持续被调用，最终会把整台设备的可用内存吃光——那时候出问题的不是 agent，是你正在用的其他应用。

**Three strikes and the backend is cut off** — not "try once more". A leaking backend that keeps getting called will eventually eat all available memory, and what breaks then is not the agent but everything else you were using.

#### 那个 30 秒的兜底，不是系统看门狗 / The 30-second backstop is not the system watchdog

异常情况下没主动卸载，技能自己会拉起一个 Python 子进程，**空闲 30 秒就强制卸载**：

If an unload is missed, the skill itself starts a Python child process that **force-unloads after 30 seconds idle**:

```bash
$SK/scripts/runner.py watchdog --idle-timeout 30   # load 时自动拉起，unload 后自动退出
```

它不依赖系统的低内存终止机制（LMK），也不指望用户手动清后台——**空闲了就自己还回去，这是契约的一部分，不是优化项。**

It does not rely on the system low-memory killer, and does not expect the user to clear background apps: **returning memory when idle is part of the contract, not an optimization.**

**命名上必须分清，否则会查错地方：**

**The name must not be confused — otherwise you will debug the wrong thing:**

| 组件 / Component | 是什么 / What | 管什么 / Scope |
|---|---|---|
| **idle-reaper**（本项目） | 技能自己拉的 Python 子进程，PID 记在 `state/lock/watchdog.pid` | 只管「模型闲着就卸载」 |
| **`bin/watchdog.sh`**（模块） | Android 模块的系统看门狗，管 chroot 自启 | 和模型内存毫无关系 |

两者**互不调用、互不修改**。技能不碰系统看门狗，系统看门狗也不知道技能的存在。把它们混为一谈，排查内存问题时就会翻错日志。

They **never call or modify each other**. The skill does not touch the system watchdog, and the system watchdog does not know the skill exists. Conflating them sends you to the wrong log when debugging memory.

#### 模型没装也能用 / It still works with no model at all

这是最容易被忽略的一条：**模型未装、未加载、加载失败，技能依然完整可用**——回落规则与 OCR，任务照常完成，只是复杂图标可能点不中。

The most overlooked property: **model absent, not loaded, or failed to load — the skill still works fully.** It falls back to rules and OCR, the task completes, only exotic icon buttons may be missed.

所以「装模型」是**增强项，不是前置条件**。这也解释了为什么前面说前三层覆盖 90%：剩下那 10%，值得为它装 262 MB 吗？多数人的答案是不值得，这也是默认配置的样子。

So installing a model is an **enhancement, not a prerequisite**. That explains the earlier "90% covered by tiers 1–3": is the remaining 10% worth 262 MB? For most people, no — which is what the default configuration reflects.

### 一次点外卖的完整链路 / One food order, step by step

```
你说："帮我点一份黄焖鸡，老地方"
  ↓
① 把外卖 App 拉起到虚拟屏（不是主屏）
   am start --display <id> ...
  ↓
② 截图（screencap -d <id>），长边缩到 ≤1280
   原图 1264×2800 → 577×1280，scale ≈ 2.19
  ↓
③ 感知：dump_ui 找"搜索框" → 命中，直接用
  ↓
④ 注入：input -d <id> tap <x*scale> <y*scale>
  ↓
⑤ 输入文字："黄焖鸡" → 找结果列表 → 点第一个 → 加购 → 结算
  ↓
⑥ 到付款页停下，把截图发给你确认
```

**门槛动作要留给人。** 付款这一步不该由 agent 替你按——它把界面停在那里，你切过去看一眼，自己点。

**Keep the irreversible step human.** The agent should not press "pay". It parks the UI there, you switch over, look, and tap it yourself.

### 性能与代价（诚实）/ Performance and cost (honest)

| 项 / Item | 实测 / Measured | 说明 / Note |
|---|---|---|
| 单步耗时 / per action | 0.5–3 秒 | 截图 + 识别 + 注入；控件树命中时最快，上模型时最慢 |
| 额外功耗 / extra power | 明显上升 | 两块屏同时在合成，GPU 负担翻倍 |
| 内存 / memory | 常驻约 3.5 MB；加载 tier 4 时峰值 +262 MB | 卸载后需回落至 8% 以内，否则记一次泄漏；连续 3 次熔断 |
| 发热 / heat | 连续操作十几分钟会明显变热 | 这是双屏合成的物理代价，不是软件缺陷 |

**它不快。** 一次点外卖从搜索到结算大概半分钟到一分半，取决于页面复杂度和图片加载。这适合「我现在没空，你帮我搞定」，不适合「三秒内抢到」。

**It is not fast.** A full order takes thirty seconds to a minute and a half. This suits "I am busy, handle it" — not "get it within three seconds".

### 不适合拿它做的事 / What not to use it for

- **需要秒级竞速的场景**（限时开售、票务抢购等）— 这类操作对平台不公平，也不该由自动化代劳
- **需要毫秒级响应的游戏操作** — 同上
- **支付、转账、改密码** — 不可逆动作不该交给自动化
- **风控严格的金融类界面** — 部分应用检测到多屏会直接拒绝运行，硬上只会白费时间

- **Ticket grabs, flash sales** — second-level latency loses anyway, and it is unfair to the platform
- **Millisecond-response gameplay** — same
- **Payments, transfers, password changes** — irreversible actions do not belong to automation
- **Strictly risk-controlled finance UIs** — some apps refuse to run on a secondary display at all

### 边界：它不会偷看你的主屏 / Boundary: it never peeks at your main screen

技能有两条硬约束，写死在实现里：

Two hard rules are baked into the implementation:

1. **`target_display` 由调用方指定，技能只读。** 不指定就不做事，不会自己去猜哪块屏。
2. **禁止常驻无障碍服务。** 控件树只做一次性 dump，用完即释放——不会留一个后台进程持续监听你的全部界面。

1. **`target_display` is injected by the caller and only read by the skill** — no target, no action, no guessing.
2. **No persistent accessibility service.** The UI tree is dumped once per step and released. Nothing sits in the background watching every screen you visit.

这两条合起来的意思是：**它能看见的，只有你明确让它看的那块屏、那个应用。** 主屏上的聊天、银行、相册，不在它的取景框里。

Together that means: **it sees only the screen and app you explicitly point it at.** Chat, banking and photos on the main display are simply not in its viewfinder.

---
## 虚拟屏当调试沙箱：hook 与抓包，主屏照常 / The virtual display as a debug sandbox

点外卖只是入门示例。这套形态真正的用处在于：**把「调试一个 App」和「用手机」这两件事彻底分开**。

Ordering food is the entry-level example. The real value is this: **debugging an app and using the phone become two separate activities.**

### 为什么必须用虚拟屏 / Why the virtual display is the right place

传统调试的麻烦不是技术难，而是**互相打断**：你要盯着目标 App 的界面，就不能同时干别的；App 崩溃重启，你的主屏跟着闪；hook 到一半来了电话，会话就断了。

Ordinary debugging is not hard technically — the problem is **mutual interruption**: watch the target app and you cannot do anything else; the app crashes and your screen flickers; a call arrives mid-hook and the session dies.

放到虚拟屏之后，这些冲突全部消失：

Move it to a virtual display and all of it goes away:

| 冲突 / Conflict | 主屏调试 / Debugging on main | 虚拟屏调试 / On virtual display |
|---|---|---|
| 界面占用 / screen occupancy | 目标 App 占满屏幕 | 副屏输出，主屏完全自由 |
| 崩溃影响 / crash impact | 主屏闪退、回到桌面 | 副屏重建，主屏无感 |
| 你的操作 / your input | 不能碰，一碰就干扰 | 主屏可以刷视频、打游戏、回消息 |
| 触摸注入 / touch injection | 与你的操作抢输入队列 | `-d <id>` 独立通道，互不抢 |

**根本原因和点外卖那节相同**：虚拟屏是独立 Display，输入事件带 displayId，走两条互不相交的队列。你在主屏玩《王者》，agent 在副屏上点 Frida 脚本的按钮，两边都不知道对方存在。

**Same reason as the food-ordering section**: a virtual display is an independent Display; input events carry a displayId and travel two queues that never intersect.

### hook 链路 / The hook chain

Frida 附着的是**进程**，不是屏幕——所以这两件事天然解耦：进程跑在虚拟屏上，hook 就从主屏这边下。

Frida attaches to a **process**, not a screen — so the two are naturally decoupled: the process runs on the virtual display, the hook is driven from wherever you are.

```sh
# ① 设备侧起 frida-server（版本必须与客户端一致，否则 attach 直接失败）
#    server 与 python 客户端的 major.minor 必须相同
su -c '/data/local/tmp/frida-server -l 127.0.0.1:27042 &'

# ② 版本核对，不一致先统一，别急着往下走
frida --version
su -c '/data/local/tmp/frida-server --version'
```

**这几样工具多半不是预装的，先确认再写脚本：**

**These tools are usually not pre-installed — check before you script anything:**

```sh
command -v frida tshark mitmproxy tcpdump    # 空的那几个先装/先推
```

- `frida` 与 `frida-server` 都要有，且**版本必须对上**（本机实测 17.24.2 / android-arm64）
- `tshark`：chroot 内 `apt install -y tshark`
- `tcpdump`：Android 侧通常没有，需要把 aarch64 静态二进制推到 `/data/local/tmp` 并 `chmod 755`
- `mitmproxy`：chroot 内 `pipx install mitmproxy` 或 `apt install mitmproxy`

```sh
# ③ 把目标 App 拉起到虚拟屏（不是主屏）
am start --display <displayId> -n com.target.app/.MainActivity

# ④ 等界面出现后按进程名 attach（spawn 模式会回到默认屏，所以用 attach）
frida -U -n com.target.app -l /root/hooks/trace.js
```

**为什么用 attach 而不是 spawn。** `frida -f <包名>` 是「先 spawn 再续命」，spawn 出来的进程落在默认显示上——你就又回到主屏了。先 `am start --display` 把界面放好，再按名字 attach，屏幕归属才受控。

**Why attach, not spawn.** `frida -f` spawns the process on the default display, putting you right back on the main screen. Start it with `am start --display` first, then attach by name — that keeps display ownership under control.

**早挂 hook 的时机问题。** attach 模式下，进程到你能挂上去之间有一段空窗，App 最早的初始化逻辑（加固壳、证书校验、风控 SDK）可能已经跑完了。要抓这些，只能 spawn——那就得接受它在主屏启动，或者用模块把默认 display 改掉。

**The early-hook window.** With attach there is a gap between process start and your script loading; the earliest init (packers, certificate checks, risk SDKs) may already be done. Catching those requires spawn — which means accepting the main display, or redirecting the default display by other means.

### 抓包链路 / The capture chain

两条路，按「要不要在运行时看」选：

Two paths; pick by whether you need to watch traffic live:

**路线 A · pcap 离线分析（最省事，不影响 App 代理设置）**

**Path A · offline pcap analysis** — least invasive; the app's proxy settings are untouched.

```sh
# tcpdump 在 Android 上通常没有，推一个 aarch64 静态版进去
adb push tcpdump-arm64 /data/local/tmp/tcpdump
adb shell su -c 'chmod 755 /data/local/tmp/tcpdump'

# 设备侧抓包（需要 root）
su -c '/data/local/tmp/tcpdump -i any -n -s 0 -w /data/local/tmp/cap.pcap'

# chroot 内分析，不必传出手机
apt install -y tshark                     # 若尚未安装
tshark -r /data/local/tmp/cap.pcap -Y "http.request" -T fields \
  -e http.host -e http.request.uri | head -50
```

pcap 落在 `/data/local/tmp`，chroot 内直接可读——不必 `adb pull` 出来再导入，少一步。

优点：App 完全不知道被观察，改动最小。缺点：只能看到 TLS 密文，除非配合下一条路线解出明文。

Pro: the app has no idea it is being watched. Con: TLS stays opaque unless combined with the next path.

**路线 B · chroot 内跑代理，在线看明文**

**Path B · a proxy inside the chroot for live plaintext**

chroot 与 Android **共享网络命名空间**，所以 chroot 里监听 8080，设备上的 App 设代理为 `127.0.0.1:8080` 就能直接连上——不需要任何端口转发。

The chroot **shares the network namespace with Android**, so a proxy listening on 8080 inside the chroot is directly reachable from apps on the device at `127.0.0.1:8080` — no port forwarding.

```sh
# chroot 内
mitmproxy -p 8080 --set confdir=/root/.mitmproxy
```

然后两件事：

1. **把 CA 装进系统信任区。** Android 7 起默认不信任用户证书，只信 `/system/etc/security/cacerts`。以 `<hash>.0` 命名（`openssl x509 -inform PEM -subject_hash_old -in ca.pem` 得到的哈希），走模块方式放进去比直接 remount `/system` 安全。
2. **证书固定（pinning）需要额外处理。** 多数正经 App 都会做 pinning，代理一上就报证书错误——这不是配置错了，是它按设计工作。要看明文，得针对它的校验点写 hook（OkHttp 的 `CertificatePinner`、`TrustManager`、或自研的 native 校验），这部分属于逆向工作，具体脚本取决于目标 App 的实现。

Then two things: install the CA into the system trust store (Android 7+ ignores user CAs; put it in `/system/etc/security/cacerts` as `<hash>.0`, preferably via a module rather than remounting `/system`), and handle certificate pinning — most real apps pin, so a proxy produces a certificate error by design, not by misconfiguration.

### 三样一起跑时的资源账 / Running all three at once

主屏游戏 + 虚拟屏目标 App + Frida + 抓包，这不是白给的：

Main-screen game + target app on the virtual display + Frida + capture is not free:

| 资源 / Resource | 增量 / Extra | 说明 / Note |
|---|---|---|
| CPU | 明显 | 游戏本身已吃多核，hook 与解密再叠加 |
| 内存 / memory | 数百 MB 起 | 游戏 + 目标 App + frida-server + 分析工具 |
| 发热 / heat | 会很快变烫 | 三份负载同时跑，散热是硬约束 |
| 电量 / battery | 掉得很快 | 这种用法建议插电 |

**能同时做，但不建议长时间同时做。** 真实用法是：把目标 App 放在虚拟屏跑着（它是静态的，只占内存），你在主屏干自己的事；需要看 hook 输出时切过去看一眼，看完切回来。**不是让 agent 全程满负荷跑，而是让它在你不在的时候慢慢跑。**

**You can do it all at once; you should not do it for hours.** The real pattern: park the target app on the virtual display (it is static, just memory), do your own thing on the main screen, switch over when you want to read hook output. **Not the agent running flat out — the agent running while you are elsewhere.**

### agent 能自动做到什么程度 / How far the agent can automate this

| 能 / Can | 不能 / Cannot |
|---|---|
| 拉起目标 App 到指定 display | 替你判断「这个校验该不该 patch」 |
| 按需起停 frida-server、核对版本 | 在加固壳尚未解开时自动还原可分析代码（那是独立课题） |
| 挂上预设脚本、收集输出、整理成报告 | 一次没挂上就自己发明新思路 |
| 抓包、过滤、把可疑域名列出来 | 判断哪个域名是「不该外传的」 |
| 崩溃后重新拉起、重跑同一套脚本 | 保证每次都能复现（时序类问题本来就不保证） |

**边界在「判断」上，不在「操作」上。** 操作可以自动化，判断不能——它不知道你这次到底想找什么。

**The boundary is judgment, not operation.** Operations automate fine; judgment does not — it does not know what you are actually looking for.

### 一条硬约束 / One hard rule

**`target_display` 由你指定。** agent 不会自己去猜「哪块屏是目标」，也不会在你没让它看的时候读取任何界面。这是实现里的硬约束，不是建议。

**You specify `target_display`.** The agent does not guess which screen is the target, and does not read any UI you have not pointed it at. This is enforced in the implementation, not suggested.

---
## 远程控制：手机就是随身的运维终端 / Remote control: the phone as a pocket ops terminal

前面讲的都是「手机上做什么」。这一节往外走一步：**手机不再只是终端，它是你所有自建设备的入口。**

Everything so far has been about what happens on the phone. This section steps outward: **the phone is no longer just a terminal — it is the entry point to every machine you run yourself.**

### 为什么需要一层组网 / Why you need a network layer first

要远程管理自己的路由器、服务器、NAS，绕不开一个现实：**它们不在同一个网络里。** 家里的宽带没有固定公网地址，运营商还可能做多层地址转换；手机又常年在外面的蜂窝网和别人的 Wi-Fi 之间跳。

Managing your own router, server or NAS remotely runs into one reality: **they are not on the same network.** Home broadband rarely has a stable public address, carriers often nest address translation, and the phone hops between cellular and other people's Wi-Fi all day.

传统做法是在路由器上做端口映射——但你没有固定地址，映射到哪去？所以需要一层**覆盖网络**：把散落在不同网络里的设备，拉到同一个虚拟网段里，各自有一个固定不变的地址。

The traditional answer is port forwarding on the router — but with no stable address, forward to what? What you need is an **overlay network**: pull devices scattered across different networks into one virtual subnet, each with a fixed address that does not change.

### EasyTier：去中心化组网 / EasyTier: decentralised overlay

本文用的是 [EasyTier](https://github.com/EasyTier/EasyTier)（Rust 实现，**LGPL-3.0**，15k+ star，近期仍在活跃更新）。选它的理由有三条：**没有中心节点**——节点之间直连打洞，打不通才走中继，不存在「服务商关掉就全网瘫痪」；**单二进制**——`easytier-core` 一个文件就能跑，适合塞进手机 chroot；**跨平台**——路由器、服务器、桌面、手机是同一套协议。

**许可提醒**：LGPL-3.0 允许你自由使用和修改，但如果修改后**再分发**，需要按 LGPL 提供相应源码。自己用不受影响；打包分发给别人前先读一遍条款。

This setup uses [EasyTier](https://github.com/EasyTier/EasyTier) (Rust, Apache-2.0). The reason is **no central node**: peers punch through directly and fall back to a relay only when they cannot, so there is no "provider shuts down and the whole mesh dies".

本机实测的组网状态（虚拟地址已脱敏为网段）：

Measured state on this device (virtual addresses masked to the subnet):

```sh
easytier-cli node
```

| 项 / Item | 读数 / Reading |
|---|---|
| 虚拟地址 / virtual IP | `10.<a>.<b>.x/24`（默认网段 / default subnet） |
| 主机名 / hostname | `Chroot` |
| 对端数量 / peers | 8+ |
| 监听 / listeners | `tcp/udp 11010`、`wg 11011` |
| 打洞类型 / NAT type | `PortRestricted` |

**这台设备同时是客户端和中继候选。** 每个节点都监听同一组端口，谁先连上谁就承担转发——没有「服务器」和「客户端」的角色划分，只有拓扑上的远近。

**This device is simultaneously a client and a relay candidate.** Every node listens on the same ports; whoever connects first forwards for the rest. There is no server/client role split, only topological distance.

配置文件在 `/etc/easytier/config.toml`，结构很简单：

The config lives at `/etc/easytier/config.toml` and is deliberately plain:

```toml
instance_name = "<node-name>"
hostname      = "<node-name>"
dhcp = false                     # 用固定虚拟地址，不用 DHCP 分配

[[peer]]
uri = "tcp://<other-node>:11010"   # 至少一个已知对端，其余靠发现
```

**为什么关掉 DHCP。** 你要的是一个永远不变的地址，用来写进 `~/.ssh/config`。DHCP 分出来的地址会变，每次变都要改配置。

**Why disable DHCP.** You want an address that never changes, so it can live in `~/.ssh/config`. DHCP-assigned addresses move, and every move means editing config.

### 私钥放在哪里、怎么用 / Where the key lives, how it is used

组网只解决「能通」，不解决「能进」。进入靠 SSH 密钥：

The overlay only solves reachability, not authorisation. Entry is via SSH keys:

```sh
# 私钥放在 chroot 内，权限必须 600，否则 ssh 直接拒绝使用
chmod 600 ~/.ssh/id_ed25519

# 按别名连，不在命令行里写地址
ssh <router-alias>
ssh <server-alias>
```

`~/.ssh/config` 里每个别名固定指向虚拟地址：

Each alias in `~/.ssh/config` pins to the virtual address:

```
Host <router-alias>
    HostName 10.<a>.<b>.<n>
    User <user>
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30

Host <server-alias>
    HostName 10.<a>.<b>.<m>
    User <user>
    IdentityFile ~/.ssh/id_ed25519
```

**三条硬规矩 / Three hard rules**

1. **私钥不出手机。** 它躺在 chroot 的 `~/.ssh/` 里，权限 600。不复制到别处、不发给自己、不进任何同步目录。
2. **用别名，不写地址。** 换设备、换网段只改 `~/.ssh/config` 一处，脚本和 agent 的技能都不用动。
3. **能加 `from=` 就加。** `authorized_keys` 里限制来源地址，私钥万一丢了也不至于被任意来源直接用。

1. **The private key never leaves the phone.** It sits in the chroot's `~/.ssh/` at mode 600 — not copied, not mailed to yourself, not in any sync folder.
2. **Aliases, not addresses.** Moving a device or a subnet is a one-line change in `~/.ssh/config`; scripts and agent skills stay untouched.
3. **Add `from=` where you can.** Restrict the source address in `authorized_keys` so a lost key is not immediately usable from anywhere.

### 实际用到的场景（脱敏） / What it is actually used for (redacted)

下面每条都是本机的真实用途，地址与设备标识已脱敏：

Each of these is a real use on this device, with addresses and identifiers masked:

| 场景 / Scenario | 做什么 / What |
|---|---|
| **路由器配置** | 改端口转发、看连接状态、重启某个服务；不用回家，也不用开厂商云 |
| **服务器运维** | 看服务是否活着、拉日志、重启进程、装个包 |
| **自建服务** | 网关、面板、定时任务，都在这张网里，从手机直接访问 |
| **跨设备文件** | `scp` / `rsync` 在两个虚拟地址之间走，不经过任何第三方 |
| **CI 或备份** | 定时把手机上的产物推到服务器，或者反过来 |

| **Router config** | change forwards, inspect connection state, restart a service — no trip home, no vendor cloud |
| **Server ops** | check liveness, pull logs, restart a process, install a package |
| **Self-hosted services** | gateways, panels, scheduled jobs — all on this mesh, reachable from the phone |
| **Cross-device files** | `scp` / `rsync` between two virtual addresses, no third party in the path |
| **CI or backups** | push artefacts from the phone to the server on a timer, or the reverse |

**为什么这件事对这套形态意义重大。** 因为 agent 现在能操作的不只是这台手机——它能 SSH 到路由器改配置、到服务器重启服务。**手机从「终端」变成了「控制面」**，而你手上只有一个能装进口袋的东西。

**Why this matters for the form factor.** The agent no longer operates just this phone — it can SSH to the router to change config, to the server to restart a service. **The phone turns from a terminal into a control plane**, and what you carry is one pocket-sized device.

### 家庭 NAS / Home NAS

**这一项本文没有实测。** 写在这里是因为它是同一套方法的自然延伸，不是因为它被验证过。

**This one is not tested here.** It appears because it is the natural extension of the same method, not because it has been verified.

按前几节的方法推，路径应该是：NAS 上装 EasyTier 客户端 → 加入同一张网 → 拿到固定虚拟地址 → 手机用 `ssh` 或 Web 面板访问。难点不在组网，在**NAS 的权限模型**：多数家用 NAS 的 SSH 默认关闭，开启后也常限制到管理账号，而管理账号通常不适合给自动化用。

Following the method above, the path should be: install the EasyTier client on the NAS, join the same mesh, get a fixed virtual address, reach it by `ssh` or a web panel. The hard part is not the overlay but **the NAS permission model**: most consumer NAS SSH is disabled by default, and when enabled it is usually limited to the admin account — which is rarely the right account to hand to automation.

如果你要试：**先在备用设备或虚拟机里验证完再碰生产 NAS**，并且**不要给 agent 管理账号**，另建一个只读或限定目录的账号。

If you try it: **validate on a spare device or VM before touching the production NAS**, and **do not give the agent the admin account** — create a separate one with read-only or directory-scoped access.

### 边界 / Boundaries

- **只连你自己的设备。** 这张网里应该是你的路由器、你的服务器。不要往里加别人的东西，也不要连不属于你的网络。
- **私钥泄露等于门开着。** 定期轮换，`authorized_keys` 里删掉不再用的。
- **组网不等于安全。** 覆盖网络解决可达性，SSH 解决认证，但两者都不解决「这台机器本身有没有漏洞」。补丁该打还是要打。
- **别把管理面暴露成公网服务。** 这套方案的价值恰恰在于**不需要**开任何公网端口。

- **Your own devices only.** This mesh should contain your router, your server. Do not add other people's machines, and do not bridge networks you do not own.
- **A leaked key is an open door.** Rotate periodically; prune stale entries from `authorized_keys`.
- **An overlay is not security.** It solves reachability; SSH solves authentication; neither fixes "this box has unpatched holes". Keep patching.
- **Do not expose the management plane publicly.** The whole point here is that **you do not need to open any public port.**

---

### 双向调用：谁的网关都能被谁用 / Mutual invocation: anyone's gateway, from anywhere

前面几节讲的都是「手机去调别人」。反过来同样成立，而且这才是覆盖网络真正的价值——**每个节点既是调用方，也是被调用方。**

The previous sections were all about the phone calling others. The reverse holds too, and that is the real value of an overlay: **every node is both caller and callee.**

#### 三个方向 / Three directions

| 方向 / Direction | 典型用法 / Typical use |
|---|---|
| **手机 → 电脑 / 服务器** | SSH 运维、下发长任务、取结果 / SSH ops, dispatch long jobs, collect results |
| **电脑 → 手机的网关** | 坐在桌前用电脑写代码，模型走手机的聚合网关（那边的账号额度已经配好） |
| **手机 / 电脑 → 路由器上的网关** | 路由器常年在线，网关放在那里最省电；出门在外也能用上家里的额度 |

| **Phone → desktop / server** | SSH ops, dispatch long jobs, collect results |
| **Desktop → phone's gateway** | write code at your desk, route the model through the phone's aggregation gateway (accounts already set up there) |
| **Phone / desktop → gateway on the router** | the router is always on; hosting the gateway there saves power, and you can still use home quota when away |

#### 为什么这有意义 / Why this matters

**网关是「谁的账号额度」的抽象，不是「哪台机器」的抽象。** 你在手机上配好的那套账号，只要网关在网里可达，桌上的电脑就能直接用——不用在电脑上再登一遍、再维护一套凭证。

**A gateway abstracts "whose account quota", not "which machine".** The accounts you set up on the phone are usable from the desktop the moment the gateway is reachable on the mesh — no second login, no second set of credentials to maintain.

反过来也一样：路由器上的网关常年开着、功耗低，适合当「全家共用的一本账」；手机在外面时直接连它就完事。

And the reverse: a gateway on the router runs 24/7 at low power, which makes it a sensible "shared ledger for the household"; the phone connects to it from anywhere.

#### 本机实测的端口与鉴权 / Measured ports and auth on this device

```
LISTEN  127.0.0.1:3080   ← DSH 控制台，只绑回环
LISTEN  0.0.0.0:<gw-b>   ← 网关 A，监听全部 IPv4 接口
LISTEN  *:<gw-a>         ← 网关 B，监听全部接口（含 IPv6）
```

```sh
# 无 Key 与错误 Key 都会被拒
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:<gw-a>/v1/models
# → 401
```

**三件事要分清 / Three things to keep straight**

1. **DSH 控制台（3080）只绑回环，这是对的。** 它是「能驱动整个 agent」的接口，不该出现在网里。
2. **模型网关（<gw-a> / <gw-b>）监听全部接口，这是有意的。** 它的用途就是被别的设备调用。
3. **但「监听全部接口」也意味着——任何能到达这台机器的网络都能试。** 所以鉴权不是可选项。

1. **The console (3080) on loopback only — correct.** It can drive the entire agent; it has no business being on the mesh.
2. **The gateways (<gw-a> / <gw-b>) on all interfaces — intentional.** Being called by other devices is their purpose.
3. **But "all interfaces" also means any network that can reach the machine can try.** So authentication is not optional.

#### 跨设备调用必须做的四件事 / Four things required for cross-device calls

| # | 做什么 / What | 为什么 / Why |
|---|---|---|
| 1 | **打开 API Key 校验**（关掉「无 Key 调用」） | 监听全网卡 + 无鉴权 = 谁都能用你的额度 |
| 2 | **确认没有暴露到公网** | 虚拟网段之外不该可达；有公网地址就要有防火墙 |
| 3 | **客户端填虚拟地址**，如 `http://10.<a>.<b>.<n>:<gw-a>/v1` | 地址固定，换网络不用改配置 |
| 4 | **每个调用方单独一把 Key** | 出事能定位到人，也方便单独吊销 |

| 1 | **Enable API key checks** (turn off "no-key mode") | all-interface listening + no auth = anyone spends your quota |
| 2 | **Confirm it is not reachable from the public internet** | nothing outside the virtual subnet should reach it |
| 3 | **Clients use the virtual address**, e.g. `http://10.<a>.<b>.<n>:<gw-a>/v1` | fixed address, no config change when the network moves |
| 4 | **One key per caller** | attribution when something goes wrong, and per-caller revocation |

#### 一个具体的分工场景 / A concrete division of labour

```
路由器上的网关（常开、低功耗）
   ├─ 家里所有设备共用，谁在线谁用
   └─ 手机在外面时连它
        │
手机的网关（随身、账号最新）
   ├─ 你在外面、或桌面需要最新账号时，电脑连它
   └─ 桌面写代码时走这条，省得在电脑上重新配一套凭证
        │
桌面（算力）
   └─ 长任务、编译、批量处理，通过 SSH 或 agent 协议被驱动
```

**没有一个中心。** 谁在线就用谁，谁的账号额度更合适就用谁——这是覆盖网络 + 多个网关组合出来的弹性，不是某台机器算力更强。

**There is no centre.** Use whoever is online, whichever account quota fits better — elasticity from an overlay plus multiple gateways, not from one machine being more powerful.

---

## 和桌面端 agent 协同：躺床上蹬模型 / Cooperating with a desktop agent

上一节是「手机能碰到别的机器」。这一节更进一步：**两边的 agent 互相说话，一起干活。**

The previous section was about the phone reaching other machines. This one goes further: **agents on both ends talk to each other and work together.**

### 为什么要协同，而不是全放一边 / Why split, instead of doing it all on one side

手机能跑 agent，但不该跑所有东西。两边各有所长：

The phone can run an agent, but it should not run everything. Each side is good at different things:

| 维度 / Dimension | 手机 / Phone | 桌面 / Desktop |
|---|---|---|
| 算力 / compute | 够用但有限，重活会烫 | 多核、大内存、独显 |
| 常驻 / uptime | 随身，永远在线（贴着身） | 待机耗电，可能关机 |
| 输入 / input | 躺着能用，单手可操作 | 需要坐到桌前 |
| 存储 / storage | 几百 GB | 几个 TB |
| 适合 / good at | 指挥、确认、轻量任务、随时看 | 编译、索引、长任务、批量处理 |

**结论不是「谁替代谁」，而是各干各的：手机负责判断和下令，桌面负责出力气。**

**The conclusion is not "one replaces the other" but a division of labour: the phone decides and instructs, the desktop supplies the muscle.**

### 三种协同方式 / Three ways to cooperate

| 方式 / Mode | 链路 / Link | 适合 / Use when |
|---|---|---|
| **SSH 直连** | 手机 SSH 到桌面，跑命令 | 一次性任务、不需要对话 |
| **agent 到 agent** | 手机 agent 通过远程控制协议驱动桌面 DSH | 需要来回确认、多轮任务 |
| **双 agent 接力** | 手机 agent 拆任务 → 桌面 agent 执行 → 结果回传 | 长任务、夜间跑 |

| **SSH direct** | phone SSHes into the desktop and runs commands | one-shot tasks, no dialogue needed |
| **agent to agent** | the phone's agent drives a desktop DSH over a remote-control protocol | back-and-forth confirmation, multi-turn work |
| **relay between two agents** | phone agent splits the task → desktop agent executes → results come back | long jobs, overnight runs |

**第二种是这套形态的关键。** 桌面端跑一个 DSH 实例出来，手机端通过远程控制连过去——发消息、读回复、看状态，和在本机操作没有区别。这时候你躺在床上用手机，实际执行的是桌面的十几核。

**The second one is the crux.** Run a DSH instance on the desktop, connect to it from the phone over a remote-control channel — send messages, read replies, check state, with no difference from operating locally. You are lying in bed on the phone; the work runs on the desktop's dozen cores.

### 一个真实的用法 / One real pattern

```
你（躺着，手机）：「把这批图片按内容分类，重复的挑出来」
  ↓
手机 agent：先看有多少张 → 800 张，手机上跑要很久
  ↓
手机 agent → 桌面 agent：「800 张图在 <路径>，按内容聚类，输出重复清单」
  ↓
桌面 agent：跑 20 分钟，分批返回进度
  ↓
手机 agent：收结果，整理成一份清单发给你
  ↓
你：「第 3、7、12 组留着，其余删掉」
  ↓
手机 agent → 桌面 agent：执行删除，回执
```

**全程你只做了两次判断。** 中间那 20 分钟你在睡觉，或者在刷视频。**这才是「蹬模型」的实际含义——不是你在用力，是任务在跑，你只在关键节点点头。**

**You made two judgments in the whole loop.** The twenty minutes in between you were asleep, or watching videos. **That is what "kicking the model along" actually means — not you exerting effort, but the task running while you nod at the key points.**

### 会话记忆也跟着走 / Memory follows you

协同的一个副作用很有价值：**手机端的记忆层里存着「上次桌面做了什么」**。第二天你在手机上问「昨天那个分类跑完了吗」，它答得出来，因为结果已经写进记忆。

A valuable side effect: **the phone's memory tier holds "what the desktop did last time".** Ask the next day whether yesterday's classification finished, and it answers — the result is already in memory.

这也是为什么记忆层比模型选择更重要（见前文）：**模型换了不影响连续性，记忆断了就全断了。**

Which is why memory matters more than model choice: **swapping models does not break continuity; breaking memory breaks everything.**

### 代价与边界 / Costs and boundaries

| 项 / Item | 说明 / Note |
|---|---|
| 链路质量 / link quality | 两边都要在线；桌面休眠了就连不上，得先唤醒 |
| 延迟 / latency | 跨网时每轮对话有几百毫秒到几秒，不适合毫秒级交互 |
| 双份上下文 / doubled context | 两边各自维护会话，重要结论要显式写回记忆，否则会分叉 |
| 权限 / permissions | 桌面端的 agent 有桌面的全部权限，**确认动作要留给人** |

**最容易出问题的是第四项。** 桌面 agent 能删文件、能跑脚本、能改配置。手机端发出的指令如果一路自动执行到底，一个理解偏差就是一次事故。**所以协同设计里必须有一个「停下来问」的环节**——不是每次，但关键动作必须有。

**The fourth one is where things go wrong.** A desktop agent can delete files, run scripts, change config. If a phone-side instruction executes end-to-end unattended, one misunderstanding is one incident. **So the design must include a "stop and ask" step** — not every time, but for anything consequential.

### 和上一节的关系 / How it relates to the previous section

远程控制讲的是**人**够得着设备；这一节讲的是**agent** 够得着 agent。两者用的是同一层网络——EasyTier 打通网络，SSH 负责认证，agent 协议跑在上面。

Remote control was about **you** reaching devices; this is about **agents** reaching agents. Both ride the same layer: EasyTier provides the network, SSH provides authentication, and the agent protocol runs on top.

所以搭一次，三样都有：人能登进去、agent 能连过去、文件能互相传。

Set it up once and you get all three: you can log in, agents can connect, files move both ways.

---
## 宿主共存设计 / Host coexistence design

双重形态的难点不是「跑起来」，而是「跑起来之后宿主侧还能当普通手机用」。三项工程决策：

The hard part of this dual form factor isn't getting it running — it's keeping the host usable as a normal phone afterwards. Three engineering decisions:

1. **路径与模块解耦 / Data decoupled from the module dir** — 运行时数据不放在模块目录里，可独立备份、可多实例、升级不丢数据
   Runtime data lives outside the module directory — independently backupable, multi-instance capable, survives upgrades
2. **授权面收敛 / Narrowed authorization surface** — root 授权经专用桥接组件完成，宿主层不留通用 su 二进制，每次提权可审计
   Root authorization flows through a dedicated bridge; no generic su binary on the host, every elevation auditable
3. **服务化自启 / Service-mode autostart** — 宿主侧组件以系统服务形态常驻，开机自动拉起，不依赖任何用户手动操作
   Host-side components run as persistent system services, auto-started at boot, with zero manual user action

三项都先在工程上站得住：可备份、可审计、可复现。副作用是「环境基线不再是所有人默认的那一套」——部分以默认基线为锚点的应用，在这个环境下不再产生误判，于是日常应用与工作站**并存于同一台设备**，支付、扫码与 Ghidra 编译互不干扰。

**这三项的意义在于「成品形态」**：做完之后，它不再是一台「装了奇怪东西的测试机」，而是一台日常主力——该付的款能付、该扫的码能扫、该跑的编译能跑，同一台设备上同时成立。这才是这套形态的终点，不是折腾本身。

**What these three decisions are really for is the finished form**: afterwards it is no longer "a test phone with odd things installed" but an everyday primary device — payments go through, codes scan, builds compile, all on the same phone at the same time. That is the end state, not the tinkering.

Each of the three stands on its own engineering merit: backupable, auditable, reproducible. The side effect is that the environment baseline is no longer the one everyone gets by default — apps that anchor on that baseline stop misjudging the device, so everyday apps and the workstation **share one phone**: payments, QR scans and Ghidra builds without interfering.

详细做法见下文「组装流程细化」§4。

See **Build notes §4** below for the procedures.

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

- **未经共存调优时**，部分金融类应用可能无法正常启动。第 4 节的三项决策正是为了解决这一点；完成之后这类应用可以正常使用，但具体效果随机型、系统版本和应用版本而异，**需自行验证**，不要在没验证过的设备上直接替代日常所用
- **Before coexistence tuning**, some finance apps may refuse to start. The three decisions in §4 exist to address exactly this; once done, they work normally — but results vary by model, OS version and app version. **Verify yourself** before relying on it for daily use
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
   Tune the three coexistence levers (separated data path, dedicated auth bridge, service autostart — see above) so everyday apps and the workstation coexist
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

## 完整部署流程 / Full deployment walkthrough

这一节是零到一的可执行步骤，从刷入第一个模块到最后一条验收命令。每一步都给验证命令——**上一步没通过就不要往下走**。卡在中间半成品状态，比从头重来更费时间。

> **先说清楚这份文档的边界。** 下面写的是**大致流程**，不是逐字符可复制的安装脚本。模块名、包名、端口、路径、自启方式都是本文这台设备的取值——换机型、换系统版本、换个人偏好，都要自己改。**这份流程足够让你复刻出同一种形态，但不会替你做每一个决定。** 哪些地方需要自己定，每节都标了「可替换」。
>
> **Read this first.** What follows is a **rough flow**, not a character-for-character install script. Module names, package names, ports, paths and the autostart mechanism are this device's choices — a different phone, a different OS build, or a different preference all change them. **The flow is enough to reproduce the same form factor; it will not make every decision for you.** Each section marks what is yours to decide.

This section is the zero-to-one executable path: from flashing the first module to the final acceptance command. Every step has a verification command — **do not move on until the previous one passes.** Being stuck half-built costs more time than starting over.

### 安装顺序 / The order matters

```
第 0 步    备用机 + 救砖链路演练
第 0.5 步  网络可达性自测（不通就先换源或走离线）
第 1 步    宿主模块：chroot 容器
第 2 步    chroot 内：Node.js 22
第 3 步    chroot 内：DSH 本体
第 4 步    DSH 插件：本地免鉴权 → 记忆
第 5 步    宿主模块：AI Mobile Use（磁贴 + 胶囊 + 虚拟屏）
第 6 步    自启：把上面的东西串成开机自动
第 7 步    共存调优（见 §4）
第 8 步    验收清单
```

**为什么是这个顺序**：第 1–4 步只动 chroot 内部，出错不影响宿主，随时可整个删掉重来。第 5 步开始动宿主侧的服务与入口，出错影响整机。**把风险分层，先做能轻松撤销的部分。**

**Why this order**: steps 1–4 touch only the inside of the chroot — mistakes there leave the host untouched and can be wiped wholesale. From step 5 you start touching host-side services and entry points, where mistakes affect the whole device. **Layer the risk: do the easily-reversible part first.**

---

### 前置 · 网络与依赖获取 / Prerequisite · network and dependency sources

**这一节必须放在第一步之前读。** 部署过程要从三类地址取东西，而这三类地址在不同网络环境下的可达性差别很大——同一条命令，在一台机器上十秒跑完，在另一台上可能几分钟超时。先确认能不能取到，再谈装。

**Read this before step 1.** Deployment pulls from three kinds of hosts, and reachability varies enormously between networks — the same command that takes ten seconds on one machine can time out on another. Establish that you can fetch before you install.

| 要取的东西 / What | 默认地址 / Default | 用途 / Used for |
|---|---|---|
| Node.js 二进制 / Node.js binary | `nodejs.org/dist` | 第 2 步 / step 2 |
| DSH 及其插件 / DSH and plugins | `registry.npmjs.org` | 第 3–4 步 / steps 3–4 |
| 模块仓库与 Releases / module repos and Releases | `github.com` | 第 1、5 步 / steps 1, 5 |

**先自测，别猜 / Test first, don't guess**

```sh
for u in https://nodejs.org/dist/ https://registry.npmjs.org/ https://github.com; do
  printf "%-32s " "$u"
  curl -s -o /dev/null -m 10 -w "%{http_code} %{time_total}s\n" "$u"
done
```

读数怎么理解 / How to read it:

- **`200` 且时间 < 2s** — 直连可用，按默认地址走
- **`200` 但时间 > 10s** — 能通但很慢，建议换镜像，否则装到一半容易超时中断
- **`000` 或超时** — 该地址在此网络下不可达，必须换源
- 三者**不必同时可达**，哪个不通就单独换那个

- `200` under 2 s — direct is fine, use default
- `200` over 10 s — works but slow; switch mirrors or you will hit timeouts mid-install
- `000` or timeout — unreachable here, switch that source
- They do **not** need to all work; swap only the ones that fail

---

#### Node.js：镜像源 / Node.js mirrors

官方地址不通或很慢时，用同内容镜像。以下三个均为公开镜像站，托管的是 Node 官方发行文件的原样副本：

Official host unreachable or slow? Use a mirror. These are public mirrors carrying verbatim copies of the official Node release files:

| 镜像 / Mirror | 地址 / Base URL |
|---|---|
| 阿里云 / Aliyun | `https://mirrors.aliyun.com/nodejs-release/` |
| 华为云 / Huawei Cloud | `https://mirrors.huaweicloud.com/nodejs/` |
| 腾讯云 / Tencent Cloud | `https://mirrors.cloud.tencent.com/nodejs-release/` |
| 清华 TUNA | `https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/` |
| npmmirror | `https://npmmirror.com/mirrors/node/` |

用法：把官方 URL 的前缀整段替换成镜像基址，路径和文件名保持完全一致。

**`curl` 必须带 `-L`。** 部分镜像（如 npmmirror）会返回 302 跳转到实际文件地址，不带 `-L` 只会拿到一个几百字节的跳转页，后面解压时报「不是有效的 xz 文件」——这个错误不会指向真正的起因。

```sh
curl -fL -o node.tar.xz "https://<镜像基址>/v22.19.0/node-v22.19.0-linux-arm64.tar.xz"
```

**不同镜像的速度差距可达数倍**，不要默认用列表里第一个。同一时刻各测一次，取最快的：

```sh
for b in https://mirrors.aliyun.com/nodejs-release \
         https://mirrors.huaweicloud.com/nodejs \
         https://mirrors.cloud.tencent.com/nodejs-release \
         https://mirrors.tuna.tsinghua.edu.cn/nodejs-release; do
  printf "%-56s " "$b"
  curl -s -o /dev/null -m 8 -w "%{http_code} %{time_total}s\n" \
    "$b/v22.19.0/node-v22.19.0-linux-arm64.tar.xz" --range 0-100000
done
```

测试只取前 100 KB（`--range`），几秒出结果，不浪费流量。`--range` 请求的期望状态码是 **`206`**（部分内容），不是 `200`；看到 `206` 且耗时低就是好镜像。

同一时刻的参考值（本文写作时的实测）：四个镜像都在 0.2–0.5 s 内返回首个 100 KB，而完整下载 30 MB 需要 6–11 s——**首包快不代表整包快**，所以两个指标都要看。

Replace the whole prefix with the mirror base; keep the path and filename identical.

```sh
# 官方 / official
https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
# 镜像 / mirror（以清华为例 / TUNA example）
https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
```

**下载完必须校验。** 镜像站理论上可能滞后或被误同步，hash 是最省事的验证手段：

**Always verify after downloading.** Mirrors can lag or be mis-synced; the hash is the cheapest check:

```sh
# 取官方校验清单（或其镜像副本）
curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/SHASUMS256.txt -o SHASUMS256.txt

# 比对
grep "linux-arm64.tar.xz" SHASUMS256.txt
sha256sum node-v22.19.0-linux-arm64.tar.xz
```

两行哈希必须**逐字符相同**。不相同就重新下载；仍不同则换一个镜像源——不要带着不确定的二进制往下走。

The two hashes must match character for character. Mismatch: re-download; still mismatched: switch mirrors. Do not proceed with a binary you are unsure of.

---

#### npm：换 registry / npm: switching registry

`npm i -g @deepseek-ai/dsh` 默认走 `registry.npmjs.org`。慢或不通时，改用响应更快的公开 registry：

`npm i -g @deepseek-ai/dsh` uses `registry.npmjs.org`. If that is slow or blocked, point npm at a faster public registry:

```sh
# 临时使用（只作用于本条命令）/ one-off, this command only
npm i -g @deepseek-ai/dsh --registry=https://registry.npmmirror.com

# 或全局设置 / or set globally
npm config set registry https://registry.npmmirror.com
```

查看当前用的是哪个 / check what is in effect:

```sh
npm config get registry
```

**装完之后建议改回官方源**，否则以后所有 npm 操作都会走镜像，版本可能滞后于上游：

**Switch back to the official registry afterwards** — otherwise every later npm operation goes through the mirror and can lag upstream:

```sh
npm config set registry https://registry.npmjs.org
```

**用镜像时，`npx` 和 `dsh plugin add` 也要带同样的源**，否则会出现「包装好了但插件拉不下来」的半成品状态：

**Mirror mode must cover `npx` and `dsh plugin add` too**, or you get the half-installed state where the package is in place but plugins will not fetch:

```sh
export npm_config_registry=https://registry.npmmirror.com
dsh plugin add dsh-mnemon
unset npm_config_registry
```

---

#### GitHub：模块下载 / GitHub module downloads

模块 zip 在 Releases 页。GitHub 的下载速度在不同网络下差异很大，常见现象是**页面能开、文件下载卡在几十 KB/s**。

Module zips live under Releases. Download speed varies wildly by network; the usual symptom is **the page loads fine while the file crawls at tens of KB/s**.

处理顺序 / order of attempts:

1. **换时间** — 同一文件在不同时段速度差别很大，隔一会儿再试往往就好
2. **用仓库的 Release 直链**而非网页按钮 / use the direct Release asset URL rather than the web button
3. **在可达环境下载后传入设备** — 见下节 / fetch elsewhere, transfer to the device — see below
4. 仍然不行，说明该网络到 GitHub 的路径有持续问题，**先用离线方式装完再说**，不要卡在这一步

1. **Try another time** — speed varies a lot by hour; a retry later often just works
2. **Use the direct Release asset URL** rather than the web download button
3. **Fetch on a reachable machine, then transfer** — next section
4. Still failing means a persistent path problem; **finish the install offline** and move on

---

#### 离线部署 / Offline deployment

这是最稳的方式，也是**唯一不依赖手机网络的方式**。适合：手机没有可用的外网、流量受限、或反复超时。

The most reliable path, and the **only one that does not depend on the phone's network at all**. Use it when the phone has no usable internet, metered data, or repeated timeouts.

思路：在有网的机器上把三样东西下齐，一次性推进手机。

Approach: fetch all three on a connected machine, push them to the phone in one go.

**在可达的机器上 / On a connected machine:**

```sh
mkdir ai-host-offline && cd ai-host-offline

# 1) Node.js 二进制 + 校验清单
curl -fLO https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
curl -fLO https://nodejs.org/dist/v22.19.0/SHASUMS256.txt
sha256sum -c --ignore-missing SHASUMS256.txt

# 2) DSH 及其依赖（打成 tgz，免去在手机上再解析依赖树）
npm pack @deepseek-ai/dsh
# 两个插件同理，用各自的安装方式下载后一并带走
```

**推到手机 / push to the phone:**

```sh
adb push ai-host-offline /data/local/tmp/
```

或者走文件管理器复制到 `/sdcard/Download/`，再从 chroot 内访问——本机 chroot 把 `/sdcard` 绑定到了内部路径，两边都能读写。

Or copy via a file manager to `/sdcard/Download/` and reach it from inside the chroot — this setup bind-mounts `/sdcard` into the chroot, so both sides see it.

**在手机上安装 / install on the phone:**

```sh
# 解压 Node（路径与在线安装一致，便于后续脚本复用）
mkdir -p /opt && tar -xJf /data/local/tmp/ai-host-offline/node-v22.19.0-linux-arm64.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm

# 离线安装 DSH
npm i -g --offline /data/local/tmp/ai-host-offline/deepseek-ai-dsh-*.tgz
```

**离线方式的两个注意点：**

- `npm pack` 打出的 tgz **只含该包本身**，不含它的依赖。依赖需要在可达环境里一并 `npm pack`，或干脆把整个 `node_modules` 目录拷过来。
- 离线装的版本是**你打包那天的版本**。以后要升级，必须重新走一次下载流程。这正是「在线装」更省心的原因——能联网时优先在线。

**Two caveats for the offline path:**

- `npm pack` produces a tarball of **that package only**, not its dependency tree. Pack the dependencies too, or copy the whole `node_modules` over.
- The offline install is **the version you packed that day**. Upgrading means repeating the download. That is exactly why online is preferable when it works.

---

#### 其他容易卡住的细节 / Other things that stall

**时间不同步会让 HTTPS 直接失败。** 证书校验依赖系统时间，chroot 刚起来时时钟可能还没对齐，表现为「所有 https 请求莫名失败」。先对一次时：

**Clock skew breaks HTTPS outright.** Certificate validation depends on system time; a freshly booted chroot can be off, and the symptom is "every https request fails for no reason":

```sh
date -u                          # 看当前 UTC 时间
# 若偏差明显（几分钟以上），在宿主侧开启自动对时后再进 chroot
```

**磁盘空间按倍数预留，不要贴着余量装。** rootfs 解压 + Node + npm 缓存 + DSH 依赖，实际占用会显著超过各文件的下载体积。装之前先看：

**Plan for multiples, not for the download sizes.** rootfs extraction + Node + npm cache + DSH dependencies use far more than the file sizes suggest:

```sh
df -h /data /opt
```

留出至少 **2 GB 余量**。空间不足时的典型症状是「解压到一半失败」，且失败信息未必指向磁盘。

Keep **at least 2 GB** free. The usual symptom of a full disk is a mid-extraction failure whose message does not mention the disk.

**编译类操作要插电。** 装依赖、解压大文件、跑首次索引都会持续吃电，中途掉电可能留下半损坏的目录。这类操作几十分钟就完，插着电做。

**Plug in for anything compile-like.** Installing dependencies, extracting large trees and first-run indexing all draw sustained power; a mid-way power loss can leave a half-written directory.

**SELinux 与挂载权限**：chroot 内的 `/sdcard` 绑定目录权限可能与预期不同，表现为「文件在但读不了」。检查：

**SELinux and mount permissions**: the bind-mounted `/sdcard` inside a chroot can have unexpected permissions, showing up as "the file is there but unreadable":

```sh
ls -ld /sdcard /data/local/tmp
id
```

必要时把临时文件放到 `/data/local/tmp`（宿主侧可写、chroot 也能访问），而不是依赖 `/sdcard`。

When in doubt, stage temporary files in `/data/local/tmp` (writable on the host and reachable from the chroot) rather than relying on `/sdcard`.

**npm 缓存会悄悄吃掉几个 GB。** 空间紧张时清它，但**不要**在安装过程中清：

**npm's cache quietly eats gigabytes.** Clear it when space is tight — but **never mid-install**:

```sh
npm cache clean --force          # 仅在安装全部完成后
du -sh ~/.npm
```

---

#### 三句话总结 / Three-line summary

1. **先跑一遍可达性自测**，哪个地址不通就只换那个，不要整体换方案
2. **换源必须校验哈希**，镜像的便利不值得用一个不确定的二进制来换
3. **装不进去就走离线**，把下载和安装拆成两步，比在超时里反复挣扎快得多

1. **Run the reachability test first**; swap only the source that fails
2. **Verify hashes whenever you switch mirrors** — convenience is not worth an unverified binary
3. **Go offline when installs keep failing** — splitting download from install beats fighting timeouts

### 第 1 步 · chroot 容器模块 / Step 1 · the chroot container module

**用什么**：ARM64 Android 上的 Magisk/KernelSU 模块形式的 Ubuntu chroot 部署器。本文这台设备用的是 [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android)（`Ubuntu For Android`，模块 id `auto_ubuntu`，随包附带 Ubuntu 26.04 的 ARM64 rootfs）。

> 注意：该仓库**未声明开源许可证**（GitHub 显示 no license）。无许可证默认保留全部权利，严格来说只便于自用，二次分发前请先联系作者。
>
> Note: this repository **declares no license** (GitHub shows none). No license means all rights reserved by default — fine for personal use, but contact the author before redistributing anything.

**What**: a Magisk/KernelSU module that unpacks and boots a full Ubuntu chroot on ARM64 Android. This device uses [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android) (module id `auto_ubuntu`, ships an Ubuntu 26.04 ARM64 rootfs).

**安装**：

1. 到仓库 Releases 下载模块 zip（或自行 `git clone` 后 `zip` 打包目录）。
2. 在模块管理器里「从本地安装」，选中 zip。
3. **不要重启。** 安装脚本只做一件事：解压 rootfs 到模块里写死的路径。
4. 打开终端，`su` 提权，输入启动命令（该模块为 `Ubuntu`），首次显示 `Login:` —— 用 `root` 登录。

```sh
su
Ubuntu
# Login: root
```

**验证**：

```sh
mount | grep -c "chroot\|Ubuntu"
cat /proc/mounts | grep -E "(dev|proc|sys).*(Ubuntu|chroot)"
```

看到 `/dev`、`/proc`、`/sys` 被 bind 进 chroot 目录，就算起来了。没看到就是没起。

**Verify**: `mount` output should show `/dev`, `/proc` and `/sys` bind-mounted into the chroot directory. If they are missing, it did not start.

**这一步最容易踩的坑 / The trap on this step**

该模块的启动脚本会把 rootfs 路径**写死在脚本内部**（`/data/Ubuntu`），模块目录里的 `PATH` 文件只是安装时用的。也就是说：

- 想换存放位置，改 `PATH` 文件没用，得直接改启动脚本里的变量，或者按 §4.1 做软链/迁移
- 改之前先 `grep -rn` 把**所有**硬编码该路径的文件列出来

The launcher script hardcodes the rootfs path internally (`/data/Ubuntu`); the `PATH` file in the module directory is only used at install time. Changing location means editing the launcher, not that file — and `grep -rn` the whole module first.

```sh
# 先看清楚有谁写死了路径
grep -rn "/data/Ubuntu" /data/adb/modules/*/system/bin/ /data/adb/service.d/ 2>/dev/null
```

**先跑起来，再谈迁移。** 第一次部署不要同时改路径——「跑不起来」和「路径改了」两个变量同时存在，排查会疯。

**Get it running before you relocate it.** Never change the path during the first deployment — having "won't start" and "path changed" as simultaneous variables makes debugging miserable.

---

### 第 2 步 · chroot 内装 Node.js / Step 2 · Node.js inside the chroot

DSH 要求 Node.js 22。chroot 里的系统 Node 往往太老，别用 `apt install nodejs` 赌版本。

DSH requires Node.js 22. The distro package inside a chroot is usually far older — do not gamble on `apt install nodejs`.

```sh
# 进 chroot 后
uname -m                       # 必须是 aarch64
apt update && apt install -y curl xz-utils
curl -fsSL https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz -o /tmp/node.tar.xz
mkdir -p /opt && tar -xJf /tmp/node.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm
```

**验证**：

```sh
node -v     # 必须打印 v22.x
npm -v
```

**为老版本 glibc 调整 / If the chroot's glibc is old**

Node 22 的官方二进制要求较新的 glibc。若 `node -v` 报 `GLIBC_2.xx not found`：

```sh
ldd --version | head -1        # 看当前 glibc 版本
```

低于二进制要求时，二选一：换用官方提供的 `glibc` 兼容构建，或升级 chroot 内的发行版到较新版本（本文用的是 Ubuntu 26.04，其 glibc 足够新）。**不要用三方预编译包乱试**——版本对不上时乱装比不装更难排查。

If `node -v` fails with `GLIBC_2.xx not found`, check `ldd --version`. Either use a glibc-compatible Node build or upgrade the distro inside the chroot (this setup uses Ubuntu 26.04, whose glibc is recent enough). Do not paper over it with random third-party builds.

---

### 第 3 步 · 部署 DSH / Step 3 · deploy DSH

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

三个参数都不能省：

- `--profile web` — 加载 Web 界面那一套插件组合
- `--port 3080` — 固定端口，后面的磁贴/胶囊/看门狗都按 3080 找它
- `--no-open` — 手机 chroot 里没有默认浏览器可拉。**不加这个，启动会卡在尝试打开浏览器那一步，进程活着但永远不监听**

All three flags are required. Without `--no-open` the startup blocks trying to launch a browser that does not exist inside the chroot; the process stays alive and never binds.

**先手动跑，不要急着做自启。** 手动跑能看到所有输出，出问题一眼就知道在哪一步。等第 6 步再交给服务托管。

**Run it by hand first.** Manual runs print everything; you see exactly which step fails. Hand it to a service only at step 6.

**验证**（另开一个 chroot 终端）：

```sh
ss -ltnp | grep 3080
# 期望：LISTEN 127.0.0.1:3080  users:(("node",...))
```

能连上再继续：

```sh
curl -sI http://127.0.0.1:3080 | head -1
```

**默认只监听 `127.0.0.1`，这是对的，保持这样。** 不要为了「手机外面也能访问」去改 `--host 0.0.0.0`——那等于把整台设备的 AI 控制权放到局域网里，任何同网段设备都能驱动你的 agent。

**Leave it on `127.0.0.1`.** Do not add `--host 0.0.0.0` to "reach it from elsewhere" — that puts control of your device's agent on the LAN, where any host on the subnet can drive it.

---

### 第 4 步 · 两个插件 / Step 4 · two plugins

Web 控制台里打开插件市场，按顺序装：

In the web console, open the plugin market and install in this order:

**① 本地免鉴权 / local no-auth**

```sh
dsh plugin add github:zhj9709/dsh-local-no-auth
```

作用：绑定在 `127.0.0.1` 时免去每次进控制台都要走一遍登录。

Effect: while bound to `127.0.0.1`, skip the login round-trip on every console visit.

**它有且只有一个安全前提：只在回环地址上监听时使用。** 一旦哪天改成公网或局域网监听，第一个动作就是把它卸掉——否则任何人访问 3080 都不需要凭据。

**Its one and only precondition: loopback only.** The day you bind anything other than `127.0.0.1`, remove it first — otherwise 3080 needs no credentials from anyone.

**② 记忆托管 / memory**

```sh
dsh plugin add dsh-mnemon
```

作用：三层记忆——每轮注入的运行时层（约 10 KB 上限）、按需检索的文档层、语义召回的长期层。

Effect: three-tier memory — a runtime tier injected every turn (around a 10 KB cap), a document tier retrieved on demand, a long-term tier with semantic recall.

**装完重启 DSH**，两层插件都要重新加载才生效。

**Restart DSH after installing** — both need a fresh load.

**验证两件事**：

```sh
dsh plugin list | grep -E "no-auth|mnemon"
```

第二件事无法用命令验证，得看现象：**新开一个会话，问它上周做过的某个决定**。答得出来 = 记忆层在工作；答不出来 = 没加载或没有历史。

The second one cannot be checked by command — check behavior: open a new session and ask it about a decision made last week. Correct answer means the memory tier works.

**为什么第二个比第一个重要得多。** 免鉴权只省你十秒；记忆层决定的是「这个 agent 有没有连续性」。没有记忆的 agent 每次都从零开始，永远是个更聪明的聊天框。这也是为什么它排在「选什么模型」之前。

**The second matters far more than the first.** No-auth saves ten seconds; memory decides whether the agent has continuity at all. Without it you get a smarter chat box that starts from zero every time. That is why it comes before "which model".

---

### 第 5 步 · AI Mobile Use 模块 / Step 5 · the AI Mobile Use module

**用什么**：`agent_mobile_use_0.8.6_fluidcloud`（包名 `com.agent.mobileuse`）。上游是 [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android)。

**What**: module `agent_mobile_use_0.8.6_fluidcloud` (package `com.agent.mobileuse`), upstream [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android).

它做三件事，缺一件形态就不完整：

It does three things; miss one and the form factor is incomplete:

| 能力 / Capability | 组件 / Component | 表现 / What you see |
|---|---|---|
| 磁贴入口 / tile entry | 快捷设置磁贴 | 下拉控制中心点一下进控制台 |
| 状态胶囊 / status capsule | `GlowService` + 胶囊渲染 | 状态栏常驻，点开展成可翻页卡片 |
| 虚拟屏 / virtual display | `vd_server` | agent 在副屏操作，主屏不被占用 |

**安装**：

1. 模块管理器「从本地安装」选中模块 zip。
2. **装完不要立刻重启。** 先用 adb 或终端手动起一次服务，确认能跑：

```sh
su -c 'am start-service com.agent.mobileuse/.GlowService' 2>&1 | head -3
```

3. 看到服务处于 running 状态后，再去设置里把磁贴加上。

**这里的坑：装完直接重启，模块首次初始化可能还没完成。** 顺序是「装 → 手动起一次 → 验证 → 再重启」，不是「装 → 重启 → 祈祷」。

**The trap: rebooting immediately after install can hit an unfinished first-run init.** Order is install → start once by hand → verify → then reboot.

**验证**：

```sh
dumpsys activity services com.agent.mobileuse | grep -c "ServiceRecord"
```

大于 0 说明服务注册成功。

---

### 第 6 步 · 串成开机自启 / Step 6 · wire it into boot

到这里三块都能手动跑起来了，但**重启一次全没了**。这一步把它们串起来。

All three pieces run by hand now — but **one reboot clears all of it**. This step chains them.

**写在宿主侧，不要写在 chroot 里。** 原因：chroot 里的守护进程会随 mount namespace 一起死，还会把 `/dev` 带走（详见 §5）。

**It goes on the host side, never inside the chroot.** A daemon inside the chroot dies with the mount namespace and takes `/dev` with it (see §5).

```sh
# /data/adb/service.d/start-ai-host.sh
#!/system/bin/sh

ROOTFS="/data/Ubuntu"          # 与第 1 步实际路径一致
DSH_PORT=3080

log() { echo "[$(date '+%F %T')] $*" >> /data/local/tmp/ai-host.log; }

# chroot 还没挂好就等——不要 sleep 赌时间
i=0
while [ $i -lt 60 ]; do
  [ -d "$ROOTFS/usr/bin" ] && grep -q "$ROOTFS/proc" /proc/mounts && break
  i=$((i+1)); sleep 2
done

# 幂等：已经有 dsh 在跑就不要再来一份
if ! ps -A 2>/dev/null | grep -q "[d]sh --profile"; then
  nsenter -t 1 -m -- chroot "$ROOTFS" /usr/bin/env \
    PATH=/usr/local/bin:/usr/bin:/bin \
    /bin/sh -c "cd /root && setsid dsh --profile web --port $DSH_PORT --no-open >> /data/local/tmp/dsh.log 2>&1 < /dev/null &"
  log "dsh started"
else
  log "dsh already running"
fi
```

```sh
chmod 755 /data/adb/service.d/start-ai-host.sh
```

**三条硬要求**（§5 展开过，这里复述，因为这段脚本随时会被人改坏）：

1. **幂等** — 先判活再启动，否则出现两份 dsh 抢 3080
2. **自己等** — 开机瞬间 chroot 还没挂好，`sleep 5` 是赌博
3. **自己写日志并轮转** — 无人值守一个月，日志能写满分区

**验证（这一步必须重启一次）**：

```sh
reboot
# 等一分钟，重新连上后：
ss -ltnp | grep 3080
cat /data/local/tmp/ai-host.log
```

日志里有 `dsh started` 且端口在监听，自启就通了。

**关键细节：`service.d` 只执行顶层的 `*.sh`，子目录里的脚本永远不会运行。** 放在 `service.d/.gw99/watchdog.sh` 这种子目录里，看起来整齐，实际上一次都没跑过——本机踩过这个坑。

**Critical: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run.** A tidy subdirectory is a tidy way to never start.

---

### 第 7–8 步 / Steps 7–8

共存调优见 §4，验收清单见 §6。两者都做完，这台设备才算能当日常机用。

Coexistence tuning is §4, the acceptance checklist is §6. Both done, and the device is ready to be a daily phone.

---

### 一键检查脚本 / One-shot check

全部装完，跑这个看整体是否成形：

Once everything is installed, run this to see whether the whole thing hangs together:

```sh
echo "=== chroot ==="        ; grep -c "$ROOTFS" /proc/mounts
echo "=== node ==="          ; nsenter -t 1 -m -- chroot "$ROOTFS" /usr/local/bin/node -v 2>/dev/null
echo "=== dsh 监听 ==="       ; ss -ltnp 2>/dev/null | grep 3080
echo "=== dsh 进程 ==="       ; ps -A 2>/dev/null | grep -c "[d]sh --profile"
echo "=== mobileuse 服务 ===" ; dumpsys activity services com.agent.mobileuse 2>/dev/null | grep -c ServiceRecord
echo "=== 自启脚本 ==="       ; ls -l /data/adb/service.d/*.sh 2>/dev/null
```

六行全有输出且数字合理，说明整条链路接上了。任何一行空着，回到对应步骤。

Six lines, all with sensible output, means the chain is wired. Any empty line sends you back to that step.

---

## 组装流程细化 / Build notes

上面八步是骨架，这一节是每一步真正会卡住人的地方。**动手之前先读第 0 节。**

The eight steps above are the skeleton. This section covers where people actually get stuck — and section 0 comes before all of it.

> **上面那份是手册，这一节是理由。** 流程里哪一步会翻车、以及为什么那些取舍是这样。
>
> **The walkthrough above is the manual; this section is the reasoning.** Where the flow breaks, and why the trade-offs are what they are.

### 0. 先在备用机上搭，稳定后它就是日用机 / Build on a spare — then it becomes the daily phone

先说清楚目标：**这套形态做成了，最终就是一台稳定、安全、可以当主用机使的日常设备。** 支付、扫码、银行、通讯录、聊天，一样不少地跑在它上面。本文记录的这台一加 Ace 6T，做完全部调优、验收清单逐条通过之后，就替代了原来的主力机——现在它是这台设备唯一的手机。

The goal, stated up front: **done properly, this ends as a stable, safe, daily-driver device** — payments, QR scans, banking, contacts, chat, all of it, on the phone you actually carry. The OnePlus Ace 6T documented here replaced its predecessor once the tuning in §4 and the acceptance checklist were both done. It is now the only phone in use.

The goal, stated up front: **done properly, this ends as a stable, safe, daily-driver device.** Payments, QR scans, banking, contacts, chat — all of it on the same phone. The OnePlus Ace 6T documented here is used exactly that way after the full tuning in §4.

但**搭建过程**和**运行结果**是两件事，得分清楚：

- **搭建阶段**：root、装模块、改挂载、跑看门狗，这是一台会砖的设备在做实验。误操作一次，代价是通讯录和聊天记录。所以搭建阶段放在备用机上做，主用机全程不碰。
- **运行阶段**：第 4 节的三项共存调优做完、验收清单逐条过之后，设备回到「日常主力」状态。这时候它才该进你的口袋。

The **build phase** and the **run phase** are different things:

- **Build phase**: root, modules, mount changes, watchdog — this is experimenting on a device that can brick. One wrong move costs you your contacts and chat history. So build on a spare; leave the daily driver untouched.
- **Run phase**: once the three coexistence decisions in §4 are done and the acceptance checklist passes, the device is back to being a normal daily phone. That is when it belongs in your pocket.

**本文记录的这台**：一加 Ace 6T，先当备用机做搭建与调优，完成后按日用机标准使用。

**The device documented here**: a OnePlus Ace 6T, used as the spare during build and tuning, then used as a daily phone afterwards.

Rules before anything else: **build on a spare; ship to daily only after the checklist passes.**

If the build phase involves root, kernel modules, mount tampering, and a resident watchdog process, you are experimenting on a device that can brick. One bad agent action, one misaimed mount repair, one killed zygote, and what you lose is the only phone carrying your contacts, banking apps, and chat history.

**Build on a spare phone.** The OnePlus Ace 6T here was the test unit during build. The daily driver was never touched — during the build.

具体来说 / Concretely:

- 备用机从刷机、进 fastboot、救砖这一整套链路必须自己走过一次——砖了能自己救回来，才叫备用机
- 不要在备用机上做你输不起的事：不要登主账号、不要当唯一的两步验证载体
- 装机前把「怎么救回来」写在纸上（救砖包、fastboot 命令、需要哪些按键），砖机的时候你没心情搜索

- Walk the whole recovery chain on the spare phone once — flashing, fastboot, unbrick. A phone you can un-brick yourself is a spare phone; anything less is your daily driver with extra steps.
- Never put anything you cannot lose on it: no primary account, not the sole second-factor device.
- Write the recovery steps down before you start (unbrick package, fastboot commands, key combos). You will not be in the mood to search for them while staring at a black screen.

**本文记录的机型 / The device documented here**

| 项 / Item | 值 / Value |
|---|---|
| 型号 / Model | **一加 Ace 6T**（OnePlus Ace 6T） |
| 定位 / Role | **备用机 / spare unit，专用测试机**，不承担日常通讯与支付 |
| 系统 / OS | ColorOS（OPPO 系） |
| root / Root | KernelSU 系（SukiSU 分支），内核级 |

OnePlus Ace 6T, running ColorOS, rooted at kernel level via a KernelSU-derived manager. Kept strictly as a test unit — it carries no daily comms and no payment apps.

**别的品牌要自己变通 / Other brands: adapt, don't copy**

本文的实现细节绑定了 OPPO 系的三样东西。换牌子这三样都得换，不能照抄：

The specifics here bind to three things that are OPPO-family. On another brand all three change — do not copy blind:

| 能力 / Capability | OPPO 系（本文）/ OPPO family | 其他品牌 / Other brands |
|---|---|---|
| 状态栏胶囊 / status capsule | 流体云 / Fluid Cloud | 小米·红米＝焦点通知；vivo·iQOO＝原子通知；华为·荣耀＝实况窗；三星＝Now Bar。**API 各不相同，没有通用层** |
| 模块管理器 / module manager | KernelSU 系（SukiSU / ReSukiSU / APatch 兼容） | Magisk 系命令相同但路径与 SELinux 策略有别；部分定制 ROM 禁用 `service.d` |
| 自启时机 / autostart timing | 内核 `service.d` 早期执行 | 部分机型有额外的供应商服务覆盖顺序，需实测确认执行点 |

Capsule APIs differ per vendor with no common layer (Xiaomi Focus Notifications, vivo Atomic Notifications, Honor Live Window, Samsung Now Bar). Root managers differ in path and SELinux policy. Some customized ROMs disable `service.d` entirely.

**变通的基本方法 / How to adapt**

不要找「通用教程」——不存在。按这个顺序自己在目标机上摸：

1. **先确认能 root**：机型的内核是否开源、有没有现成的 GKI 或第三方内核。没有就别开始。
2. **再确认胶囊能不能接管**：抓一次系统胶囊的通知结构，看目标 App 能否以第三方身份注册胶囊。接管不了就退回「磁贴 + Web 控制台」，少一个入口不影响主体。
3. **最后确认自启**：`service.d` 不生效就换 `init.d` 等价物，或者用一个前台服务 App 兜底（代价是耗电与保活难度上升）。

Do not hunt for a generic guide — there is none. Probe in this order on the target device: (1) can it be rooted at all (kernel source, existing GKI build); (2) can the capsule be taken over (inspect one capsule notification, test third-party registration — if not, drop to tile + web console, you lose one entry point, not the system); (3) does autostart work (`service.d` → `init.d` equivalent → foreground-service fallback, at the cost of battery and keep-alive complexity).

**别为了「和本文一样」去折腾。** 磁贴能进控制台、浏览器能开 3080、关掉再开记得住上一次的决策——这三件成立，形态就成立了。胶囊是不是流体云、apk 叫什么名字，都不影响主体。

**Do not contort the device to match this document.** Tile opens the console, browser reaches 3080, a new session remembers last week's decisions — those three working is the form factor. Whether the capsule is called Fluid Cloud, and what the APK is named, does not affect the core.

### 1. 宿主侧两个模块 / Two host-side modules

这一层要两个组件，职责不重叠：

This layer needs two components, with non-overlapping jobs:

| 组件 / Component | 来源 / Upstream | 职责 / Role |
|---|---|---|
| **Ubuntu Chroot** v4.x | 模块管理器内安装 / module manager | 完整 ARM64 Linux 用户态，启停/备份/开机自启 / full ARM64 userspace, start-stop-backup-autostart |
| **AI Mobile Use**（`agent_mobile_use_0.8.6_fluidcloud`） | 上游 `guzhou079-arch/deepseek-harness-android`（内含 vd_server、GlowService、ToolMain） | Web 控制台服务化 + 磁贴入口 + 状态栏胶囊 + 虚拟屏 / console-as-service, tile entry, status capsule, virtual display |

包名是 `com.agent.mobileuse`，模块文件名是 `agent_mobile_use_0.8.6_fluidcloud`。你在模块管理器里看到的目录名取决于打包者——本机被改成 `harness_fluid_cloud_unified`；看门狗脚本里的 `MODDIR` 要跟着改，否则模板回填会失效。

The package name is `com.agent.mobileuse`; the module file is `agent_mobile_use_0.8.6_fluidcloud`. The directory name you see in the manager depends on whoever packaged it — on this device it was renamed to `harness_fluid_cloud_unified`, so `MODDIR` in the watchdog script must follow it or template restoration silently fails.

三条入口 / Three entry points:

- **快捷磁贴 / Quick-setting tile** — 下拉控制中心点一下直接进控制台 / one tap in the control centre opens the console
- **状态栏胶囊 / Status-bar capsule** — 常驻显示服务状态，点开即进；AI 干活时浮出可翻页的回复卡 / persistent status, tap to open; a paged reply card surfaces while the agent works
- **虚拟屏 / Virtual display** — AI 在隔离副屏上操作目标 App，主屏不被占用 / the agent drives target apps on an isolated secondary display; your main screen stays yours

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

### 4. 宿主共存：部署层三项工程决策 / Coexistence tuning

这是整套形态里最先撞到的墙。

原版 Ubuntu Chroot 按「干净安装」设计：一个固定路径、一套通用挂载、一个标准授权方式。这在单机实验里没问题，但在**当主力工作站用**的手机上会撞到两类冲突：

- **模块升级与数据归属**：数据压在模块目录里，模块一升级就被覆盖，备份也拎不出来
- **完整性校验的商品应用**：不少应用把「已知路径 / 已知挂载特征 / 已知授权产物」当作环境基线，一旦发现基线之外的东西，直接拒绝启动

冲突的另一半也不是「应用在找麻烦」——它们只是按自己那套基线判断环境。能改的只有自己这边。

The stock Ubuntu Chroot module is built for a clean install: one fixed path, one generic mount set, one standard authorization route. Fine for a single-machine experiment. Once the phone is a **working station**, two conflicts appear:

- **Module upgrades vs. data ownership** — data sits inside the module directory and gets overwritten on upgrade; backups cannot be separated out
- **Commodity apps with integrity baselines** — many apps treat "known path / known mount signature / known authorization artifact" as the environment baseline, and refuse to start when the baseline does not match

The other half is not "apps being hostile" — they judge by their own baseline. The only side you can change is yours.

三项决策，每项都先讲工程理由，再讲怎么做。

Three decisions. Each starts with the engineering reason, then the procedure.

#### 4.1 部署路径与模块目录解耦 / Decouple data from the module directory

**理由**：模块目录属于「代码」，`rootfs` 属于「数据」。两者放一起，升级即丢数据，备份必须整包拷贝，多实例更不可能。把它拆开是可维护性的基本要求。

**The reason**: the module directory is code; `rootfs` is data. Bundling them means upgrades destroy data, backups require whole-module copies, and multiple instances become impossible. Separating them is baseline maintainability.

```sh
# 1) 停服务（先停 chroot，再停守护，避免守护把 chroot 拉回来）
#    stop chroot first, then the watchdog, or it will restart the chroot
<module-manager> stop            # 或面板里点停止
kill -TERM "$(cat /data/adb/service.d/.gw99/../../../run/watchdog.pid 2>/dev/null)" 2>/dev/null

# 2) 迁移 rootfs（保留权限与属主）
mkdir -p /data/ws
mv /data/adb/ubuntu-chroot/rootfs /data/ws/rootfs

# 3) 改所有硬编码该路径的地方——这一步最容易漏
grep -rn "ubuntu-chroot/rootfs" /data/adb/service.d /data/adb/modules 2>/dev/null

# 4) 起服务，确认挂载点指向新路径
<module-manager> start
mount | grep /data/ws/rootfs
```

**最容易漏的是第 3 步。** 路径不只在模块自己的 `chroot.sh` 里，看门狗、自启脚本、备份脚本可能各自硬编码了一份。改之前先 `grep -rn` 全量扫一遍，一处不改就是「服务起得来但一半功能是死的」。

**Step 3 is the one people skip.** The path is not only in the module's own `chroot.sh` — watchdogs, autostart scripts and backup scripts each hardcode their own copy. `grep -rn` the whole thing before moving. Miss one and the service comes up with half its features dead.

**顺带的结果**：迁移之后，运行时数据不再位于「所有人都会装在那里」的默认位置。这不是额外手段，是路径解耦的自然产物——你本来就要挪，副作用是顺带的。

**A side effect, not a technique**: after the move, runtime data no longer sits at the one location everyone installs to. You were moving it anyway for maintainability; the baseline mismatch simply stops happening as a consequence.

**回滚**：`mv` 回去，改回路径，重启。整个过程无状态，随时可逆。

**Rollback**: `mv` it back, restore the paths, restart. Stateless, reversible at any point.

#### 4.2 授权面收敛 / Narrow the authorization surface

**理由**：宿主层放一个通用 `su` 二进制，等于给全机任意进程开了一个无审计的 root 入口——任何拿到该二进制的 App 都能提权，你事后也查不到是谁提的。换成专用桥接组件后，授权面收敛到单一通道，每次提权可落日志、可限调用方、可随时关闭。这是最小权限原则的标准做法。

**The reason**: a generic `su` binary on the host is an unaudited root entry point for every process on the device — any app that finds it can elevate, and you cannot reconstruct who did. Replace it with a dedicated bridge and the authorization surface collapses to one channel: loggable, attributable, and switchable. This is ordinary least-privilege.

设计要点 / Design points:

| 要点 / Point | 做法 / How |
|---|---|
| 单一入口 / single entry | 只有桥接服务能提权，PATH 里不存在通用 `su` / only the bridge elevates; no generic `su` on PATH |
| 调用方可信 / caller trust | 桥接按包名/签名白名单校验调用方 / bridge validates caller by package name + signature |
| 全量审计 / full audit | 每条提权记录时间、调用方、命令、结果 / timestamp, caller, command, result per call |
| 可关闭 / kill switch | 一个开关立刻切断全部提权，不需要卸载 / one switch cuts all elevation, no uninstall needed |
| 能力最小 / least capability | 只暴露需要的动作（执行命令 / 读写文件），不暴露完整 shell / expose only needed actions, not a full shell |

实现上通常是：一个常驻服务持有 root，通过本地 socket 或 HTTP 只监听 `127.0.0.1`，客户端用它替代 `su -c`。桥接服务本身由 §4.3 的服务注册方式常驻。

In practice: a resident service holds root and listens on a local socket or `127.0.0.1` only; clients call it instead of `su -c`. The bridge itself is kept alive the same way as §4.3.

**注意**：桥接服务的白名单是安全边界，不是便利设置。别为了方便把「任何调用方都放行」打开——那等于把刚收窄的授权面又还回去了。

**Note**: the bridge's allowlist is a security boundary, not a convenience setting. Opening it to "any caller" hands back the entire surface you just narrowed.

#### 4.3 服务化自启 / Service-mode autostart

**理由**：靠用户手动点、靠 App 前台保活、靠「定时重启」都不算自启——重启一次就全没了。内核的 service 目录是最早执行且不依赖任何 App 的机制。

**The reason**: manual taps, foreground keep-alive and "restart every N minutes" are not autostart — one reboot clears all of it. The kernel's service directory runs earliest and depends on no app.

```sh
# 脚本放这里，开机由 init 直接执行，不需要任何 App 参与
/data/adb/service.d/<your-name>.sh
chmod 755 /data/adb/service.d/<your-name>.sh
```

三条硬要求 / Three hard requirements:

1. **必须幂等**——先判活再启动。开机时可能已经有一份在跑（用户手动起的、上次没退干净的），无脑再拉一份就是双实例互抢端口。
2. **必须能自己等**——开机瞬间 chroot 还没挂好，脚本要轮询等就绪，不能 `sleep 5` 赌时间。
3. **必须自己写日志并轮转**——无人值守跑一个月，日志能把分区写满。

1. **Idempotent** — check liveness, then start. Something may already be running (started by hand, or a survivor from last boot); blindly starting another gives you two instances fighting for the port.
2. **Self-waiting** — the chroot is not mounted yet at boot. Poll for readiness; never `sleep 5` and hope.
3. **Self-logging with rotation** — a month unattended will fill the partition.

**服务目录的坑**：`service.d` 只执行**顶层**的 `*.sh`，子目录里的脚本不会被执行。把脚本放在子目录里，看起来整整齐齐，实际一次都没跑过。要么放顶层，要么在顶层留一个转发脚本。

**Directory gotcha**: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run. A tidy subdirectory layout is a tidy way to never start. Put it at the top level, or leave a forwarder there.

**三项的先后顺序**：先做 4.1（路径），再做 4.3（自启），最后做 4.2（授权）。顺序反了会很痛苦——授权面收窄之后，你会发现自己没有一条可用通道去改前两项。

**Order matters**: 4.1 (path), then 4.3 (autostart), finally 4.2 (authorization). Reverse it and you will find yourself with no usable channel to edit the first two.

**后果自负。** 这三项改的是系统启动链路和授权链路，出错的表现是「开不了机」或「什么都起不来」。改之前备份、改之后逐项验证，别三项一起上。

**You own the consequences.** These three touch the boot chain and the authorization chain; the failure mode is "does not boot" or "nothing starts". Back up first, verify each step, and do not change all three at once.

### 5. 守护进程的真实写法 / Writing the watchdog

保活不能靠「定时重启」。本机这套看门狗（`bin/watchdog.sh`，host-side guard）踩过的坑，值得提前知道：

Keep-alive cannot be "restart it every N minutes". The watchdog in this setup (`bin/watchdog.sh`, host-side guard) has already paid for these lessons:

**架构铁律：chroot 内零守护。** 所有自启、保活、判活、挂载修复都只在 Android 侧执行，用 `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s` 进去跑。在 chroot 里挂守护进程，一旦 mount namespace 被卸载，守护跟着一起死，还会把 `/dev` 弄没。

**Architectural rule: zero daemons inside the chroot.** All autostart, keep-alive, liveness checks and mount repairs run on the Android side, entering via `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s`. A daemon living inside the chroot dies with the mount namespace — and takes `/dev` with it.

**单实例锁用 `mkdir`，不用 pidfile。** pidfile 跨重启残留、pid 被系统复用后 `kill -0` 成功，于是新实例误判「已在运行」直接退出——全环境无人守护。`mkdir` 的原子性保证同一时刻只有一个进程能建成功。抢占过期的锁时，退出要 `trap` 只删自己的锁，否则旧实例会把新实例的锁删掉，第三个实例又能进来，实测出过三份同时巡检、各拉一份服务。

**Single-instance lock via `mkdir`, never a pidfile.** A stale pidfile survives reboot; the PID gets reused; `kill -0` succeeds; the next instance concludes "already running" and exits — leaving nothing watching anything. `mkdir` is atomic: exactly one process can create it. When seizing an expired lock, the `trap` must remove only your own lock, or the old instance deletes the new instance's lock and a third one walks in. Three concurrent watchdogs have actually happened, each spawning its own services.

**判活不要裸跑 `pgrep -f`。** 命令行会匹配到自己的 `pgrep` 进程。读 `/proc/$pid/cmdline` 判断，或用 `[b]in/watchdog.sh` 这种方括号写法避免自匹配。

**Never run bare `pgrep -f` for liveness.** The pattern matches its own process. Read `/proc/$pid/cmdline`, or use the `[b]in/watchdog.sh` bracket trick to dodge self-matching.

**挂载修复要遍历多个 namespace。** 用户从终端手动起的 DSH 不在 holder 的 namespace 里，只修 holder 等于没修。对 holder、监听 3080 的 node、所有 `dsh --profile` 进程逐个检查，谁不健康修谁。每条 `mount` 加 `timeout 5`，否则某个 namespace 挂起会把整轮巡检卡死。

**Mount repair must walk every namespace.** A DSH started manually from a terminal lives outside the holder's namespace; repairing only the holder repairs nothing. Check the holder, the node listening on 3080, and every `dsh --profile` process — fix whichever is unhealthy. Wrap each `mount` in `timeout 5`, or one hung namespace freezes the whole sweep.

**日志自己轮转。** 超过 512 KB 留尾部 500 行。无人值守跑一个月，日志能把分区写满。

**Rotate your own logs.** Above 512 KB keep the last 500 lines. A month of unattended running will fill the partition otherwise.

### 6. 验收清单 / Acceptance checklist

- 快捷磁贴一键进控制台，胶囊显示服务状态 / the tile opens the console in one tap; the capsule shows service state
- 手机浏览器开 `127.0.0.1:3080` 能进，不反复鉴权 / the phone browser reaches `127.0.0.1:3080` without re-authenticating
- 关掉再开新会话，能取回上一次的决定 / close it, open a new session, and last week's decisions come back
- 日常应用与 chroot 内编译任务同机共存，互不打断 / everyday apps and in-chroot builds coexist without interrupting each other
- 日常要用的金融类应用能正常启动与使用（自行逐项验证，不通过就继续调 §4）/ the finance apps you actually use start and work normally (verify each one yourself; if not, go back to §4)
- 合屏十分钟，待机回到毫瓦级 / ten minutes screen-off drops back to milliwatt idle
- 拔电重启，全链路自己起来，不需要手动点任何东西 / unplug, reboot, and the whole chain comes up with no manual taps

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

## 实测证据 / Live evidence

文档全是文字，所以这里放本机此刻的运行读数——不是示意图，是可复现的命令输出。

This is documentation, so here are live readings taken from the machine itself — not diagrams, but reproducible command output.

**采集时间 / Captured**: `2026-12-08T00:32:27+08:00` (Asia/Shanghai)

| 项 / Item | 读数 / Reading | 命令 / Command |
|---|---|---|
| 内核 / Kernel | `6.12.38-android16-5-g8c67d4274c0a-ab14275539-4k` | `uname -r` |
| 控制台监听 / Console listener | `LISTEN 127.0.0.1:3080  pid=22906 (node)` | `ss -ltnp \| grep 3080` |
| Agent 进程存活 / Agent uptime | `PID 22906  ELAPSED 02:55:38  RSS 726884 KB` | `ps -o pid,etime,rss,comm -p 22906` |
| 宿主内存 / Host memory | `total 15141 MB  used 10336 MB  available 4804 MB` | `free -m` |
| 电池 / Battery | `current_now=406  voltage_now=4250000 µV  capacity=86%  health=Good` | `cat /sys/class/power_supply/battery/*` |
| 存储 / Storage | `218G total  102G avail  54% used` | `df -h /` |

几点读法 / How to read this:

- **控制台只在 `127.0.0.1` 上监听。** 这不是配置示例，是此刻的 `ss` 输出。局域网里其他设备扫不到 3080。
- **Agent 进程 RSS 约 710 MB**，`ELAPSED 02:55:38` 是它连续运行的时长——没有中途重启，说明保活链路是通的。
- **电池读数 `current_now=406`** 是接口原值，单位随内核实现（µA 或 mA）而异，本文不换算成功率，避免给你一个编造的数字。你可以在自己机器上跑同一条命令对照。
- **`capacity=86% / health=Good`** 是电池健康度接口，与本文「代价」一节说的「root 不损伤硬件」不是一回事——它只说明电池本身状态。

- The console listens on **loopback only**. That is the live `ss` output, not a config example — no other device on the LAN can reach 3080.
- Agent RSS is roughly 710 MB with **02:55:38 of continuous elapsed time** — no mid-run restart, so the keep-alive chain works.
- `current_now=406` is a raw interface value; its unit (µA or mA) varies by kernel implementation. This document does **not** convert it to watts, because a fabricated wattage is worse than no number. Run the same command on your own device and compare.
- `capacity=86% / health=Good` describes battery health only; it says nothing about software state.

**自己复现 / Reproducing this**

上面每一条都能在你自己的机器上跑。跑出来的数字不会和这里一样——型号、负载、电池老化程度都不同——但**形状**应该一样：3080 只绑回环、agent 进程常驻、电池读数连续、存储有余量。形状对不上，就是某个环节没接好。

Every row above runs on your own device. Your numbers will differ — model, load, battery age — but the **shape** should match: 3080 bound to loopback only, a resident agent process, continuous battery readings, storage headroom. If the shape is wrong, something in the chain is not wired.

**关于「这是不是真的」/ On whether this is real**

我不打算用截图证明什么——截图可以 P，文字可以编。这套东西的验证方式只有一种：**你在自己的机器上把它跑起来。** 上面那张表唯一的作用是给你一个对照基线：如果一台一加 Ace 6T 上真的跑着这套形态，它的读数应该长这样。

I am not going to prove anything with screenshots — screenshots can be edited, text can be invented. There is exactly one way to verify this stack: **build it on your own device.** The table above exists only as a reference baseline — if this form factor really runs on a OnePlus Ace 6T, its readings look like this.

---

## 关于链接与分享 / On links and sharing

这一节回答「为什么链接给得这么克制」。

This section explains why links are handed out sparingly.

**给的是仓库主页，不是安装包直链。** 每个模块都指向 GitHub 仓库，读者自己从 Releases 下载。原因有两个：一是直链会随版本失效，二是让人自己走一遍 Releases 页，能顺便看到版本号和更新记录——装模块前看一眼发布日期，比装完再排错划算。

**Repository home pages, not direct package links.** Every module points at its GitHub repo and the reader downloads from Releases themselves. Two reasons: direct links rot with every version, and walking through the Releases page shows the version and update history — checking the publish date before installing beats debugging after.

**只链作者本人的仓库。** 所有链接都指向原作者或上游项目的主页，不转存、不镜像、不做「整合包」，也不提供任何形式的再分发。

**Only the author's own repositories.** Every link points at the original author's or upstream project's home page. No re-hosting, no mirrors, no "all-in-one packs", no redistribution in any form.

**本文不含可执行工具。** 仓库里只有文档和截图——命令都在正文里，读者复制到自己的机器上执行。这样每个读者拿到的都是上游作者发布的最新版本，而不是我某天打包的一份快照。

**This repository ships no executable tools.** Only documentation and screenshots — the commands are in the prose, and readers run them on their own devices. Every reader therefore gets the author's current release rather than a snapshot I happened to pack on some day.

**安装前请自行确认：**

- 仓库的许可证是否允许你以这种方式使用
- 最近一次提交的时间（超过一年没动的项目，先在备用机上验证）
- 模块的安装脚本做了什么（`cat` 一遍 `customize.sh` / `service.sh`，两分钟的事）

**Before installing, check for yourself:**

- whether the repository's license permits the use you have in mind
- the date of the last commit (untouched for a year? verify on the spare first)
- what the install script actually does (`cat customize.sh` / `service.sh` — takes two minutes)

**最后一句：这套流程里没有一步是必须照抄的。** 模块可以换、端口可以换、自启方式可以换。真正需要保住的只有三件事：chroot 跑得动、3080 在回环上监听、关掉再开还认得你今天做过什么。其余的细节，换成更适合你设备的做法，反而更稳。

**Last thing: none of this is mandatory to copy.** Swap the module, swap the port, swap the autostart mechanism. Only three things must survive: the chroot runs, 3080 listens on loopback, and reopening a session still remembers what you did today. Everything else is better adapted to your own device than copied verbatim.

---
## 交流 / Contact

**优先用 Issues。** 提问、报错、改进建议都提到 [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues)——公开可检索，别人遇到同样问题时能搜到答案，你也不用重复回答。

**Use Issues first.** Questions, errors and suggestions belong in [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues) — publicly searchable, so the next person with the same problem finds the answer and nobody answers twice.

即时沟通 / Direct contact:

| 渠道 / Channel | 值 / Value |
|---|---|
| QQ 群 / QQ group | `1080174640` |

进群请直接说明问题，别只发「在吗」。群里只聊这套形态本身，广告和拉人一律清退。

State your question when you join — "you there?" gets ignored. The group is for this form factor only; ads and recruiting get removed.

**范围 / Scope**：只讨论这套形态本身的技术问题——模块选择、chroot 挂载、看门狗写法、DSH 配置、跨品牌适配。

Technical discussion of this form factor only: module choices, chroot mounts, watchdog design, DSH configuration, cross-brand adaptation.

**不做的事 / Not offered**：不代做、不接定制、不出售成品设备、不提供账号或订阅。要装什么、买什么、用什么账号，自己去官方渠道办。

No commissioned builds, no custom work, no finished devices for sale, no accounts or subscriptions. Whatever you install, buy, or subscribe to, get it through official channels.

**一句忠告 / One warning**：搭建阶段别在主用机上做，做完验收再换上。这套形态的终点就是一台可日用的主力机，但**「能用」是调出来的，不是装出来的**——中间任何一步出了问题，代价都是你手上唯一那台设备里的东西。先在备用机上把验收清单走完，再谈替换。

**Do not build on your daily phone — build first, verify, then switch over.** The end state is a daily-driver device, but **usability is tuned, not installed**. Any step going wrong mid-way costs whatever is on the only phone you have. Finish the checklist on the spare first, then talk about replacing.

---

## License

CC BY-NC-SA 4.0（文档 / documentation）

全文见 [LICENSE](LICENSE)。

Full text in [LICENSE](LICENSE).
