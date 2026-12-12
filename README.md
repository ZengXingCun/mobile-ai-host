# 手机 AI 主机形态 / Mobile AI Host

**把一台一加改成了能跑 AI 的 Linux 工作站 —— 现在它是我唯一的手机。**

> 一台 root 过的 Android 手机，跑着完整的 Ubuntu chroot、AI Agent 运行时与本地记忆体系。
> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

**简体中文** | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

本仓库记录这套自建形态的架构与判据——**两个核心**：一台手机把自己变成完整的 AI 主机；以及**多台常驻实例之间的分布式 agent 互联**（远程算力、网关互联、MCP 与互相修复）。纯文档，不含任何可执行工具。

---

## 目录 / Contents

文章很长，按「是什么 → 怎么用 → 怎么搭 → 参考」四段组织。**只看前两段也能读懂这套东西是什么。**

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
| 7 | [远程控制：手机就是随身的运维终端](#远程控制手机就是随身的运维终端--remote-control-the-phone-as-a-pocket-ops-terminal) | 把自己散落的设备拉进一张网 |
| 8 | [和桌面端 agent 协同](#和桌面端-agent-协同躺床上蹬模型--cooperating-with-a-desktop-agent) | 躺床上蹬模型 |
| 9 | [多设备 harness 协同：互相派活](#多设备-harness-协同互相派活--multi-device-harness-cooperation-dispatching-work-to-each-other) | 不在同一局域网也能派活 |
| 10 | [分布式 agent 互联：远程算力、四条通道与 MCP 工具桥](#分布式-agent-互联远程算力四条通道与-mcp-工具桥--distributed-agent-interlink-remote-compute-four-channels-and-an-mcp-bridge) | 两台常驻实例的双向互联、四条通道与工具桥 |

### 三 · 怎么搭与代价 / How to build it

| # | 章节 / Section | 一句话 / In one line |
|---|---|---|
| 11 | [宿主共存设计](#宿主共存设计--host-coexistence-design) | 让它能当主力机 |
| 12 | [功耗实测](#功耗实测--measured-power-profile) | 几种场景的电流 |
| 13 | [代价](#代价--the-costs-honest) | 诚实的那一面 |
| 14 | [组装流程](#组装流程--build-walkthrough) | 八步骨架 |
| 15 | [完整部署流程](#完整部署流程--full-deployment-walkthrough) | 带验证命令的零到一 |
| 16 | [组装流程细化](#组装流程细化--build-notes) | 每步会卡在哪 |

### 四 · 参考 / Reference

| # | 章节 / Section | 一句话 / In one line |
|---|---|---|
| 17 | [FAQ](#faq) | 四个常见问题 |
| 18 | [实测证据](#实测证据--live-evidence) | 本机实时读数 |
| 19 | [一段实测视频](#一段实测视频--a-recorded-run) | 动的证据：检测环境 + 虚拟屏跑 App |
| 20 | [关于链接与分享](#关于链接与分享--on-links-and-sharing) | 为什么链接给得克制 |
| 21 | [交流](#交流--contact) | Issues 优先 |

---

## 什么才算「真正的 AI 手机」？/ What makes a phone a *real* AI phone?

不看营销词，看四条可验证判据：

| # | 判据 / Criterion | 说明 / Description |
|---|---|---|
| 1 | **系统级行动权 / System-level agency** | AI 通过 root shell 直接操作文件、进程、服务，而不是模拟点击 UI / The AI acts via root shell — files, processes, services — not UI automation |
| 2 | **可导出的持久记忆 / Exportable persistent memory** | 记忆存本地磁盘、可打包迁移，而不是厂商云端黑盒 / Memory lives on local disk, portable, not a vendor-cloud black box |
| 3 | **自我修复 / Self-repair** | AI 能定位并修复自己运行环境的故障（依赖、补丁、服务重启）/ The AI can diagnose and patch its own runtime |
| 4 | **厂商无关 / Vendor independence** | 体系不依赖任何单一厂商的存续，换硬件可整体迁移 / The stack survives any single vendor's shutdown |

本仓库记录的这台手机通过了全部四条。

---

## 架构总览 / Architecture Overview

两张图分开看：**先看一台手机里有什么，再看多台设备怎么连。**

### 图一 · 单机 / Diagram 1 · one phone

```
                           你                           
               主屏 · 快捷磁贴 · 状态胶囊               
                           │                            
                           ▼                            
┌──────────────────────────────────────────────────────┐
│  Android (rooted)                                    │
│                                                      │
│  虚拟屏  ← agent 在此操作目标 App                    │
│  磁贴 / 胶囊  ← 进入控制台的入口                     │
│  service.d + 看门狗  ← 保持 chroot 存活              │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │  Ubuntu chroot (ARM64)                         │  │
│  │                                                │  │
│  │    感知 Perception                             │  │
│  │     控件树 → OCR → 视觉模型                    │  │
│  │                                                │  │
│  │    DSH Web :3080                               │  │
│  │     ├── 记忆 Memory    运行时 / 文档 / 长期    │  │
│  │     ├── 工具链  Ghidra·jadx·frida              │  │
│  │     └── 模型网关 :<gw-a> :<gw-b>               │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**这张图回答「一台手机能干什么」。** 三段式：宿主提供权限、chroot 提供完整 Linux、DSH 在 chroot 里干活。虚拟屏让 agent 有独立工作台，不占你的主屏。

### 图二 · 多设备 / Diagram 2 · several machines

```
                   手机                   
        ┌────────────────────────────────┐
        │ DSH      :3080                 │
        │ 模型网关 :<gw-a> :<gw-b>       │
        └────────────┬───────────────────┘
                     │
            EasyTier 覆盖网络             
             10.<a>.<b>.0/24              
             双向：谁都能调谁             
                     │
   ┌─────────┬─────────┬──────────┬──────┐
   │         │         │          │      │
     路由器    服务器    桌面 DSH    NAS
      :网关                :网关   未实测
             (还可继续加节点)             
```

**这张图回答「这些设备怎么协作」。** 三个要点：

1. **画的是手机视角，实际拓扑是 mesh。** 任意两个节点都能直达，不是必须以手机为中心——画成星型只是为了好读。
2. **双向。** 手机能调路由器、服务器、桌面；桌面也能调手机的模型网关。方向取决于那一刻谁需要什么，没有「主机 / 从机」之分。
3. **模型走另一条路。** 设备之间走覆盖网络，模型请求各自走公网 API，两条路互不干扰。

> **图里的 `:<gw-a>` `:<gw-b>` `10.<a>.<b>` 是占位符。** 端口和网段都由你在配置里自己定，写什么都可以，只要两端一致。本文一律打码——真实端口和网段是环境指纹，写出来既没有参考价值，又可能被拿去比对。

### 图三 · 两台常驻实例的四条通道 / Diagram 3 · four channels between two resident instances

```
C · 手机（常驻，随身）
├─ 工具  本机操作 · 虚拟屏 · 截图
├─ 模型  网关 :<gw-a> :<gw-b>
└─ 记忆  运行时 / 文档 / 长期库
        │
        │  ① 覆盖网络（加密 · 穿透 · 固定地址）
        │  ② SSH + 端口转发（人进得去，控制台互投）
        │  ③ 任务通道（token 头 · 线程复用 · 结果回传）
        │  ④ MCP 工具桥（能力变 tools · 大文件走文件端点）
        │
        │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
        │
W · 桌面（常驻，算力）
├─ 工具  编译 · GPU · 大文件 · 转码
├─ 模型  本地模型（可选）
└─ 记忆  三层（与 C 各自独立）
```

**这张图回答「两台机器之间到底有什么」。** **C = 手机侧常驻实例，W = 桌面侧常驻实例**；①②③④ 是同一条链路上的四层能力，不是四套并列方案——细节在「分布式 agent 互联」一章展开。

**图里 W 侧的「本地模型（可选）」表示桌面自己也能跑一个模型服务（是否带端口记号取决于你怎么配）；C 侧的两个网关沿用前文记号。** 两侧都可能有网关，这正是「谁的额度合适就用谁」的意思。

### 三张图连起来看 / Joining the three

| 想要 / You want | 看哪张 / Which diagram | 涉及组件 / Components |
|---|---|---|
| 手机自己干活（点外卖、跑脚本） | 图一 | 虚拟屏 + DSH + 感知栈 |
| 手机调别的机器（运维、下发任务） | 图二，往外出 | EasyTier + SSH / agent 协议 |
| 别的机器用手机的模型额度 | 图二，往里进 | EasyTier + 网关 :<gw-a> / :<gw-b> |
| 手机 + 桌面一起跑一个长任务 | 两张都要 | 图一提供判断与确认，图二提供算力 |
| 两台常驻实例互相调用工具（互联与 MCP） | 图三 | 覆盖网络 + SSH + 任务通道 + MCP 桥 |

| **Phone works alone** (order food, run scripts) | Diagram 1 | virtual display + DSH + perception |
| **Phone drives another machine** (ops, dispatch) | Diagram 2, outbound | EasyTier + SSH / agent protocol |
| **Another machine uses the phone's model quota** | Diagram 2, inbound | EasyTier + gateway :<gw-a> / :<gw-b> |
| **Phone and desktop on one long job** | both | Diagram 1 for judgment, Diagram 2 for compute |
| **Two resident instances calling each other's tools** | Diagram 3 | overlay + SSH + task channel + MCP bridge |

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

### 为什么用覆盖网络，而不是端口映射 / Why an overlay, not port forwarding

传统远程管理是在路由器上开端口、把公网流量导进内网。这套做法在家庭宽带上有三个硬伤：**没有固定公网地址**、**运营商可能做多层地址转换**、**每开一个端口就多一个暴露面**。

覆盖网络把这三个问题一起消掉：每个设备拿到一个**永远不变的虚拟地址**，不需要任何公网端口，节点之间直连打洞，打不通才走中继。代价是多一层软件、多一份配置，但换来的是「不管设备在哪个网络里，地址永远是这个」。

### 为什么手机能同时当终端和控制器 / Why one phone can be both terminal and controller

因为分工是**按延迟需求切的**，不是按算力切的。你手上要做的判断是秒级的（要不要付款、这份结果对不对），重活是分钟到小时级的（编译、分类、扫描）。前者必须在你手里，后者可以交给任何一台在网的机器。

这也是为什么架构图里「你」在那个位置：**判断留在人这里，执行才往下走。**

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
- **多设备 harness 互派任务**：几台机器各自跑 agent，任务直接派过去、结果派回来——**不在同一局域网也能协同**
- **Multi-device harness dispatch**: several machines each run an agent; a job is handed over and the result comes back — **without requiring the same LAN**
- **远程算力**：手机跑不动的编译与构建派给桌面，产物拉回手机验证——手机管判断，桌面管出力
- **Remote compute**: builds the phone cannot hold go to the desktop, and the artefacts come back for verification — the phone judges, the desktop produces
- **分布式 agent 互联与 MCP**：两台常驻实例互相调用工具（GPU、编译、截图），链路断了自己回来
- **Distributed agent interlink and MCP**: two resident instances call each other's tools (GPU, builds, captures); a broken link comes back by itself

## 虚拟屏：你刷视频，它在副屏点外卖 / The virtual display: you watch videos, it orders food

这是这套形态里最容易被误解、也最值钱的一个能力。**它不是「agent 抢了你的屏幕帮你干活」，而是「另一边屏幕上多了一个操作者」。**

### 两块屏为什么互不干扰 / Why two screens do not interfere

Android 的虚拟屏是一个**独立的 Display 实例**，有自己的一套合成、自己的触摸注入通道。关键在两点：

| 环节 / Stage | 主屏 / Main display | 虚拟屏 / Virtual display |
|---|---|---|
| 画面合成 / composition | 主屏 SurfaceFlinger 输出 | 独立 displayId，合成到缓冲区，不上屏 |
| 触摸注入 / touch injection | `input -d 0` | `input -d <displayId>`，事件只投递给该屏 |
| 前台应用感知 / app awareness | 正常 | 应用只知道自己在另一块屏上，看不到主屏 |

所以你在主屏刷视频、打游戏时，agent 在副屏点击，**触摸事件根本不会进入主屏的输入队列**。主屏那个前台应用连「有别人在点东西」都不知道。

```sh
# 看一眼当前有几块屏，各自的 displayId
dumpsys display | grep -E "mDisplayId|DisplayDeviceInfo" | head
```

### 感知怎么做：四层，从便宜到贵 / Perception: four tiers, cheap to expensive

agent 要「看见」并点击，靠的不是模型直接看图，而是四级递进——**能用便宜的就绝不用贵的**：

| 层 / Tier | 手段 / Method | 体积 / Size | 覆盖 / Coverage |
|---|---|---|---|
| 1 | **控件树 / UI tree** — `dump_ui` 拿 text / resource-id / content-desc / bounds，按规则匹配 | 0 | 标准控件，最快最准 |
| 2 | **OCR** — rapidocr（PaddleOCR 的 ONNX 版），中文整行识别强 | ~3.5 MB | 自绘界面、图片里的文字 |
| 3 | **图标检测** — OmniParser int8，只给 bbox 不给语义 | 按需 | 无文字的纯图标按钮 |
| 4 | **语义定位** — Florence-2 int8，英文语义理解 | ~262 MB | 前三层都定不下来时的兜底 |

**前三层合计约 3.5 MB，能覆盖 90% 以上的界面操作。** 第四层默认根本不加载——只在真的需要时载入，单次任务单次加载，任务结束立刻卸载。

这就是为什么它能跑在手机上：**大部分时候它根本没在跑模型，只是在读控件树。**

### 模型的生命周期：为什么它不常驻内存 / Model lifecycle: why nothing stays resident

上一段说第四层默认不加载。**这一点是这套方案能在手机上成立的真正原因**，值得单独讲清楚。

#### 加载前四道闸 / Four gates before loading

模型不是「点一下就能用」的东西。每次加载前依次校验，任一不过就直接返回 `model_unavailable`，**回落走规则和 OCR 路径**，不阻塞任务：

| 闸 / Gate | 校验 / Check | 不过怎么办 / On failure |
|---|---|---|
| 1 | 清单哈希 / manifest hash | 拒绝加载，报文件损坏 |
| 2 | 动态库可解析 / shared libs resolve | 拒绝加载，报缺依赖 |
| 3 | 可用内存 ≥ 1800 MB / free memory ≥ 1800 MB | 拒绝加载，避免触发系统 OOM |
| 4 | 模型目录只读 / model dir read-only | 拒绝加载，防止运行期被改写 |

第三道闸是硬门槛：**内存不够就不加载，而不是加载了再被系统杀掉。** 后者会在你主屏上随机杀进程，前者只是一个降级返回。

#### 卸载六步，一步不能跳 / Six unload steps, none skippable

每次视觉调用结束——不管成功、失败、中止还是超时——都走同一套卸载序列：

1. 释放权重映射（`munmap` / 后端 release）
2. 清空 KV Cache
3. 销毁推理进程/线程组（`SIGTERM` → 3 秒 → `SIGKILL`）
4. 关闭 GPU / OpenCL / NPU / HTP 句柄
5. `malloc_trim(0)` 把堆还回去
6. 比对 `/proc/meminfo` 前后的可用内存

**为什么必须六步都做。** 只 kill 进程，GPU/OpenCL 句柄可能还挂着；只 munmap 权重，推理线程还活着；不清 KV Cache，下一次加载会从脏状态开始。**任何一步跳过，表现都是「卸载了但内存没回来」**，而这种泄漏在手机上是致命的——你只有十几 GB，不是六十四。

#### 泄漏怎么判定、怎么止损 / How leaks are detected and contained

| 判据 / Criterion | 阈值 / Threshold | 动作 / Action |
|---|---|---|
| 卸载前后可用内存差 / delta after unload | ≤ 8%（约 110 MB） | 正常 / normal |
| 超过 / exceeded | > 8% | 标记 `backend_leak` 写审计日志 / flag and audit-log |
| 连续 / consecutive | 3 次 | 该后端直接禁用，直到手工修复 / backend disabled until fixed manually |

**连续三次就熔断，不是「再试一次看看」。** 熔断状态写到 `state/audit/backend_disabled.json`，此后该后端的 `load` 直接返回 `model_unavailable`，直到你手工删掉这个文件。一个会泄漏的后端持续被调用，最终会把整台设备的可用内存吃光——那时候出问题的不是 agent，是你正在用的其他应用。

#### 那个 30 秒的兜底，不是系统看门狗 / The 30-second backstop is not the system watchdog

异常情况下没主动卸载，技能自己会拉起一个 Python 子进程，**空闲 30 秒就强制卸载**：

```bash
$SK/scripts/runner.py watchdog --idle-timeout 30   # load 时自动拉起，unload 后自动退出
```

它不依赖系统的低内存终止机制（LMK），也不指望用户手动清后台——**空闲了就自己还回去，这是契约的一部分，不是优化项。**

**命名上必须分清，否则会查错地方：**

| 组件 / Component | 是什么 / What | 管什么 / Scope |
|---|---|---|
| **idle-reaper**（本项目） | 技能自己拉的 Python 子进程，PID 记在 `state/lock/watchdog.pid` | 只管「模型闲着就卸载」 |
| **`bin/watchdog.sh`**（模块） | Android 模块的系统看门狗，管 chroot 自启 | 和模型内存毫无关系 |

两者**互不调用、互不修改**。技能不碰系统看门狗，系统看门狗也不知道技能的存在。把它们混为一谈，排查内存问题时就会翻错日志。

#### 模型没装也能用 / It still works with no model at all

这是最容易被忽略的一条：**模型未装、未加载、加载失败，技能依然完整可用**——回落规则与 OCR，任务照常完成，只是复杂图标可能点不中。

所以「装模型」是**增强项，不是前置条件**。这也解释了为什么前面说前三层覆盖 90%：剩下那 10%，值得为它装 262 MB 吗？多数人的答案是不值得，这也是默认配置的样子。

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

### 性能与代价（诚实）/ Performance and cost (honest)

| 项 / Item | 实测 / Measured | 说明 / Note |
|---|---|---|
| 单步耗时 / per action | 0.5–3 秒 | 截图 + 识别 + 注入；控件树命中时最快，上模型时最慢 |
| 额外功耗 / extra power | 明显上升 | 两块屏同时在合成，GPU 负担翻倍 |
| 内存 / memory | 常驻约 3.5 MB；加载 tier 4 时峰值 +262 MB | 卸载后需回落至 8% 以内，否则记一次泄漏；连续 3 次熔断 |
| 发热 / heat | 连续操作十几分钟会明显变热 | 这是双屏合成的物理代价，不是软件缺陷 |

**它不快。** 一次点外卖从搜索到结算大概半分钟到一分半，取决于页面复杂度和图片加载。这适合「我现在没空，你帮我搞定」，不适合「三秒内抢到」。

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

1. **`target_display` 由调用方指定，技能只读。** 不指定就不做事，不会自己去猜哪块屏。
2. **禁止常驻无障碍服务。** 控件树只做一次性 dump，用完即释放——不会留一个后台进程持续监听你的全部界面。

这两条合起来的意思是：**它能看见的，只有你明确让它看的那块屏、那个应用。** 主屏上的聊天、银行、相册，不在它的取景框里。

#### 一个必须知道的坑：启动会静默回落到主屏 / The trap: a launch can silently fall back to the main screen

这是本机踩过、并且**真的弹到过用户手机上**的一次事故，值得单独写。

**现象**：`am start --display <id>` 在 display id 失效时不报错。它不返回错误码、不打印警告，**直接把 Activity 启动到主屏**。你以为它在副屏跑着，实际上它已经在用户面前弹出。

**为什么危险**：这条命令通常在无人值守时执行。用户可能在开会、在付钱、在打游戏，屏幕突然被一个 App 顶掉。

**唯一可靠的做法**是**启动前后都校验**，把「命令成功」和「真的在目标屏上」当成两件不同的事：

```sh
# ① 启动前：确认目标 display 存在，且不是 0（主屏）
dumpsys SurfaceFlinger --display-id | grep -E "Display [0-9]+"
#    display id 必须是已存在的、且 ≥1

# ② 启动
am start --display <id> -n <pkg>/.<Activity>

# ③ 启动后：双源校验
dumpsys activity activities | grep -A3 "Display #<id>"
#    目标屏的 top activity 必须是目标包
dumpsys activity activities | grep -A3 "Display #0"
#    主屏的 top activity 必须 **不是** 目标包

# ④ 一旦发现目标包跑到 display 0：
am force-stop <pkg>        # 立刻收回
```

**四条判据，缺一条都不算成功：**

| # | 检查 / Check | 失败含义 / What failure means |
|---|---|---|
| 1 | display id 存在且 ≥1 | id 失效，`am start` 会回落主屏 |
| 2 | 目标屏 top == 目标包 | 根本没起来，或起在别处 |
| 3 | 主屏 top ≠ 目标包 | **已泄漏到用户面前**，立即 force-stop |
| 4 | 目标包进程存活 | 起来后立刻崩了 |

| 1 | display id exists and ≥1 | stale id → `am start` falls back to the main screen |
| 2 | target display top == target package | did not start, or started elsewhere |
| 3 | main display top ≠ target package | **leaked in front of the user** — force-stop now |
| 4 | target process alive | started, then crashed |

**所以不要把 `am start --display` 直接写进脚本。** 本机的做法是包一层启动器（`vdctl.sh launch`），把上面四步封在同一个函数里，任何一步不通过就回滚并报错。手打命令时人是清醒的，写进脚本后没有人再看输出。

---
## 虚拟屏当调试沙箱：hook 与抓包，主屏照常 / The virtual display as a debug sandbox

点外卖只是入门示例。这套形态真正的用处在于：**把「调试一个 App」和「用手机」这两件事彻底分开**。

**边界先写清：本章所有操作只在自己拥有、或已明确获授权的设备与应用上进行——自己的构建、自己的账号。**

### 为什么必须用虚拟屏 / Why the virtual display is the right place

传统调试的麻烦不是技术难，而是**互相打断**：你要盯着目标 App 的界面，就不能同时干别的；App 崩溃重启，你的主屏跟着闪；hook 到一半来了电话，会话就断了。

放到虚拟屏之后，这些冲突全部消失：

| 冲突 / Conflict | 主屏调试 / Debugging on main | 虚拟屏调试 / On virtual display |
|---|---|---|
| 界面占用 / screen occupancy | 目标 App 占满屏幕 | 副屏输出，主屏完全自由 |
| 崩溃影响 / crash impact | 主屏闪退、回到桌面 | 副屏重建，主屏无感 |
| 你的操作 / your input | 不能碰，一碰就干扰 | 主屏可以刷视频、打游戏、回消息 |
| 触摸注入 / touch injection | 与你的操作抢输入队列 | `-d <id>` 独立通道，互不抢 |

**根本原因和点外卖那节相同**：虚拟屏是独立 Display，输入事件带 displayId，走两条互不相交的队列。你在主屏玩《王者》，agent 在副屏上点 Frida 脚本的按钮，两边都不知道对方存在。

### hook 链路 / The hook chain

Frida 附着的是**进程**，不是屏幕——所以这两件事天然解耦：进程跑在虚拟屏上，hook 就从主屏这边下。

```sh
# ① 设备侧起 frida-server（版本必须与客户端一致，否则 attach 直接失败）
#    server 与 python 客户端的 major.minor 必须相同
su -c '/data/local/tmp/frida-server -l 127.0.0.1:27042 &'

# ② 版本核对，不一致先统一，别急着往下走
frida --version
su -c '/data/local/tmp/frida-server --version'
```

**这几样工具多半不是预装的，先确认再写脚本：**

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

**早挂 hook 的时机问题。** attach 模式下，进程到你能挂上去之间有一段空窗，App 最早的初始化逻辑（加固壳、证书校验、风控 SDK）可能已经跑完了。要抓这些，只能 spawn——那就得接受它在主屏启动，或者用模块把默认 display 改掉。

### 抓包链路 / The capture chain

两条路，按「要不要在运行时看」选：

**路线 A · pcap 离线分析（最省事，不影响 App 代理设置）**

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

**路线 B · chroot 内跑代理，在线看明文**

chroot 与 Android **共享网络命名空间**，所以 chroot 里监听 8080，设备上的 App 设代理为 `127.0.0.1:8080` 就能直接连上——不需要任何端口转发。

```sh
# chroot 内
mitmproxy -p 8080 --set confdir=/root/.mitmproxy
```

然后两件事：

1. **把 CA 装进系统信任区。** Android 7 起默认不信任用户证书，只信 `/system/etc/security/cacerts`。以 `<hash>.0` 命名（`openssl x509 -inform PEM -subject_hash_old -in ca.pem` 得到的哈希），走模块方式放进去比直接 remount `/system` 安全。
2. **证书固定（pinning）需要额外处理。** 多数正经 App 都会做 pinning，代理一上就报证书错误——这不是配置错了，是它按设计工作。要看明文，得针对它的校验点写 hook（OkHttp 的 `CertificatePinner`、`TrustManager`、或自研的 native 校验），这部分属于逆向工作，具体脚本取决于目标 App 的实现。

### 三样一起跑时的资源账 / Running all three at once

主屏游戏 + 虚拟屏目标 App + Frida + 抓包，这不是白给的：

| 资源 / Resource | 增量 / Extra | 说明 / Note |
|---|---|---|
| CPU | 明显 | 游戏本身已吃多核，hook 与解密再叠加 |
| 内存 / memory | 数百 MB 起 | 游戏 + 目标 App + frida-server + 分析工具 |
| 发热 / heat | 会很快变烫 | 三份负载同时跑，散热是硬约束 |
| 电量 / battery | 掉得很快 | 这种用法建议插电 |

**能同时做，但不建议长时间同时做。** 真实用法是：把目标 App 放在虚拟屏跑着（它是静态的，只占内存），你在主屏干自己的事；需要看 hook 输出时切过去看一眼，看完切回来。**不是让 agent 全程满负荷跑，而是让它在你不在的时候慢慢跑。**

### agent 能自动做到什么程度 / How far the agent can automate this

| 能 / Can | 不能 / Cannot |
|---|---|
| 拉起目标 App 到指定 display | 替你判断「这个校验该不该 patch」 |
| 按需起停 frida-server、核对版本 | 在加固壳尚未解开时自动还原可分析代码（那是独立课题） |
| 挂上预设脚本、收集输出、整理成报告 | 一次没挂上就自己发明新思路 |
| 抓包、过滤、把可疑域名列出来 | 判断哪个域名是「不该外传的」 |
| 崩溃后重新拉起、重跑同一套脚本 | 保证每次都能复现（时序类问题本来就不保证） |

**边界在「判断」上，不在「操作」上。** 操作可以自动化，判断不能——它不知道你这次到底想找什么。

### 一条硬约束 / One hard rule

**`target_display` 由你指定。** agent 不会自己去猜「哪块屏是目标」，也不会在你没让它看的时候读取任何界面。这是实现里的硬约束，不是建议。

---
## 远程控制：手机就是随身的运维终端 / Remote control: the phone as a pocket ops terminal

前面讲的都是「手机上做什么」。这一节往外走一步：**手机不再只是终端，它是你所有自建设备的入口。**

### 为什么需要一层组网 / Why you need a network layer first

要远程管理自己的路由器、服务器、NAS，绕不开一个现实：**它们不在同一个网络里。** 家里的宽带没有固定公网地址，运营商还可能做多层地址转换；手机又常年在外面的蜂窝网和别人的 Wi-Fi 之间跳。

传统做法是在路由器上做端口映射——但你没有固定地址，映射到哪去？所以需要一层**覆盖网络**：把散落在不同网络里的设备，拉到同一个虚拟网段里，各自有一个固定不变的地址。

### EasyTier：去中心化组网 / EasyTier: decentralised overlay

本文用的是 [EasyTier](https://github.com/EasyTier/EasyTier)（Rust 实现，**LGPL-3.0**，15k+ star，近期仍在活跃更新）。选它的理由有三条：**没有中心节点**——节点之间直连打洞，打不通才走中继，不存在「服务商关掉就全网瘫痪」；**单二进制**——`easytier-core` 一个文件就能跑，适合塞进手机 chroot；**跨平台**——路由器、服务器、桌面、手机是同一套协议。

**许可提醒**：LGPL-3.0 允许你自由使用和修改，但如果修改后**再分发**，需要按 LGPL 提供相应源码。自己用不受影响；打包分发给别人前先读一遍条款。

本机实测的组网状态（虚拟地址已脱敏为网段）：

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

配置文件在 `/etc/easytier/config.toml`，结构很简单：

```toml
instance_name = "<node-name>"
hostname      = "<node-name>"
dhcp = false                     # 用固定虚拟地址，不用 DHCP 分配

[[peer]]
uri = "tcp://<other-node>:11010"   # 至少一个已知对端，其余靠发现
```

**为什么关掉 DHCP。** 你要的是一个永远不变的地址，用来写进 `~/.ssh/config`。DHCP 分出来的地址会变，每次变都要改配置。

### 私钥放在哪里、怎么用 / Where the key lives, how it is used

组网只解决「能通」，不解决「能进」。进入靠 SSH 密钥：

```sh
# 私钥放在 chroot 内，权限必须 600，否则 ssh 直接拒绝使用
chmod 600 ~/.ssh/id_ed25519

# 按别名连，不在命令行里写地址
ssh <router-alias>
ssh <server-alias>
```

`~/.ssh/config` 里每个别名固定指向虚拟地址：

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

### 实际用到的场景（脱敏） / What it is actually used for (redacted)

下面每条都是本机的真实用途，地址与设备标识已脱敏：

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

### 家庭 NAS / Home NAS

**这一项本文没有实测。** 写在这里是因为它是同一套方法的自然延伸，不是因为它被验证过。

按前几节的方法推，路径应该是：NAS 上装 EasyTier 客户端 → 加入同一张网 → 拿到固定虚拟地址 → 手机用 `ssh` 或 Web 面板访问。难点不在组网，在**NAS 的权限模型**：多数家用 NAS 的 SSH 默认关闭，开启后也常限制到管理账号，而管理账号通常不适合给自动化用。

如果你要试：**先在备用设备或虚拟机里验证完再碰生产 NAS**，并且**不要给 agent 管理账号**，另建一个只读或限定目录的账号。


> **同一条路也能用来派活，而不只是运维。** 下一节讲 agent 之间怎么互相把任务派过去——局域网之外同样成立。
### EasyTier on boot: what actually has to happen

组网最容易出问题的不是「连不上」，而是「重启之后它没起来，而你三天后才发现」。这一节是本机的实际自启配置。

#### 谁负责拉起 / Who starts it

**chroot 内的服务清单，不是 systemd，也不是手机侧的看门狗。** 本机所有 chroot 内部服务（EasyTier、DSH、网关……）都由同一份清单统一负责：

```sh
# /root/chroot-startup.sh 中的对应条目（结构示意）
pidof easytier-core >/dev/null 2>&1 \
  || ip -4 addr show tun0 2>/dev/null | grep -q "<virtual-ip>"
```

判活用的是**双判据**：进程在，或者 TUN 接口拿到了预期地址。只判进程会被「进程活着但隧道断了」骗过去。

#### 拉起前必须做的两件事 / Two things before starting

```sh
# ① TUN 设备权限——不给权限，easytier 起不来且报错含糊
chmod 666 /dev/tun /dev/net/tun 2>/dev/null

# ② 补一条策略路由（关键，见下）
ip rule add to <virtual-subnet> lookup main pref 1000 2>/dev/null
```

**第二条是这套配置里最容易被忽略的一条。** Android 的网络管理（netd）会给虚拟网段套上默认路由，导致「包发往虚拟地址，却走了 Wi-Fi 默认网关」，表现为**隧道通了但连不上任何节点**。

这条规则**重启即失效**，所以每次拉起前都要补。判重是幂等的：

```sh
ip rule show | grep -q "to <virtual-subnet> lookup main" || ip rule add ...
```

#### 日志上限 / Log cap

客户端默认会写日志，长期无人值守能把分区写满。本机的做法是固定上限：

```sh
easytier-core -c <config> \
  --console-log-level off \
  --file-log-level info \
  --file-log-dir <logdir> \
  --file-log-size 5 \
  --file-log-count 1
```

效果：`easytier.log`（≤5 MB）+ `easytier.log.1`（≤5 MB），总量硬顶 10 MB。

**三个实测踩过的坑 / Three measured traps**

| 坑 / Trap | 现象 / Symptom | 正解 / Fix |
|---|---|---|
| 同名 TOML 字段写进配置文件 | 不生效，静默忽略 | **只认 CLI 参数**，日志相关全部写在命令行 |
| `file-log-count = 0` | 以为是「不保留」，实际是「不轮转」 | 用 `1`：保留一份轮转文件 |
| 拉起命令写成 `( nohup ... & )` 未重定向 stdin | 清单卡住或超时 | 必须 `< /dev/null`，否则会继承父进程的读端 |

| Same-named TOML field in the config file | silently ignored | **CLI flags only** for these |
| `file-log-count = 0` | looks like "keep nothing", actually "no rotation" | use `1` |
| `( nohup ... & )` without stdin redirect | the list hangs or times out | must be `< /dev/null` |

第三条尤其隐蔽：清单如果是以「把脚本喂给 `sh -s`」的方式执行的，后台进程会继承那个管道的读端，导致外层永远等不到 EOF。表现是「开机自启看起来没跑」，实际是卡在了半路。

#### 一个开关，不用卸载 / A single switch, no uninstall

```sh
touch ~/.easytier_autostart.off    # 关掉自启
rm ~/.easytier_autostart.off       # 恢复
```

留一个文件开关，比「去配置文件里注释掉一行」可靠——排查问题时不需要记得改回来。

---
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

反过来也一样：路由器上的网关常年开着、功耗低，适合当「全家共用的一本账」；手机在外面时直接连它就完事。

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

### 网关放哪儿：路由器还是手机 / Where the gateway lives: router or phone

前文说「哪个节点在线，谁的网关就能被用」。那**第一台网关**该落在哪？两个候选都成立——路由器和手机，通常是家里仅有的两台 24 小时开机的设备。选择不靠偏好，靠四个约束。

The previous section said "whichever node is online, its gateway is usable". So where should the **first gateway** live? Both candidates work — the router and the phone are usually the only two boxes in a home that stay on around the clock. The choice is not taste; it is four constraints.

#### 四条判据 / Four constraints

| # | 判据 / Constraint | 路由器 / Router | 手机 / Phone |
|---|---|---|---|
| 1 | **常开与供电 / uptime and power** | 全年不断电，整机 5–15 W；always on, 5–15 W for the whole box | 常年插电或大电池撑着，待机毫瓦级；always charging or carried by a big battery, milliwatts at idle |
| 2 | **内存与算力余量 / headroom** | 老机型 128–256 MB、单核 MIPS/ARM，装不下 Node 运行时；近几年 ARM64 + 512 MB 以上可跑容器；older units: 128–256 MB, single-core MIPS/ARM — no room for a Node runtime; recent units with ARM64 and 512 MB+ run containers | 8–16 GB，日常占用后还剩几个 GB；8–16 GB, several GB free after daily use |
| 3 | **可维护性 / maintainability** | 运行时与依赖受固件限制，Node/Python 常年落后；runtime and dependencies capped by vendor firmware, Node/Python years behind | chroot 里 apt/npm 完整，想装什么装什么；full apt/npm inside the chroot |
| 4 | **断电恢复 / power-loss recovery** | 来电后自启，但要自己配；self-starts on power return, if you configure it | 重启或升级后由自启清单拉起，慢几十秒；brought up by the boot list, tens of seconds slower |

#### 本方案为什么放在手机 / Why this setup hosts it on the phone

诚实说：**不是因为手机更适合当网关，而是因为这台路由器太老。** 它剩下的内存连一个几十 MB 的常驻进程都容不下——拉起即被回收，或者干脆没有能跑起来的运行时。放手机是**受硬件约束的选择**，不是形态优势。

To be honest: **not because a phone makes a better gateway, but because this router is too old.** Its remaining memory cannot hold a resident process of a few tens of MB — it gets reclaimed on start, or there is no runtime that runs at all. Hosting on the phone is a **choice forced by hardware**, not a virtue of the form factor.

手机侧的实际开销（本机实测）：

| 项 / Item | 读数 / Reading |
|---|---|
| 网关进程常驻内存 / gateway RSS | 几十 MB 量级 / tens of MB |
| 空转 CPU / idle CPU | < 1%，请求到来才唤醒 / < 1%, wakes per request |
| 整机待机 / whole-device idle | 毫瓦级（见「功耗实测」）/ milliwatts (see the power section) |
| 电池的角色 / role of the battery | 相当于内置 UPS：短时断电不断服 / a built-in UPS: short outages do not drop the service |

代价同样要写清：

| 代价 / Cost | 说明 / Note |
|---|---|
| 维护窗口即中断 / downtime while maintaining | 手机重启、系统升级、chroot 更新期间网关不可用，调用方要能重试；reboots and upgrades take it offline — callers must retry |
| 电池长期浮充 / battery at full charge | 长期插电加速老化，日常主力机要有散热与充电策略；permanent charging ages the cell; plan cooling and charging policy |
| 维护面耦合 / coupled maintenance | 网关与手机系统共用一套升级节奏，出问题一起出；one upgrade cadence, they break together |
| 高并发发热 / heat under load | 持续多路并发时明显升温，需要限制并发与日志量；sustained concurrency warms it up — cap concurrency and log volume |

#### 什么时候该搬到路由器 / When to move it to the router

- 家里设备变多，网关从「一台机器的附属」变成「全家共用的一本账」/ more devices at home: the gateway turns from an accessory of one machine into a shared account for the household
- 手机要长时间离线（出差、进抽屉、换机）/ the phone will be offline for long stretches
- 换到近几年的路由或软路由：ARM64、512 MB–2 GB 内存、能跑容器或原生二进制 / a recent router or soft-router: ARM64, 512 MB–2 GB, runs containers or native binaries

**搬迁清单（客户端零改动）：**

1. 新宿主沿用**同一虚拟地址与同一端口**——这是客户端不用改配置的前提
2. 装运行时，导入账号与配置文件（导出前先脱敏备份）
3. 双跑 24 小时：新旧两条入口同时服务，对比成功率与延迟
4. 切客户端 DNS/地址记录，旧宿主保留一周作为回滚
5. 回滚判据提前写死：错误率上升或首字延迟翻倍即切回

**Migration checklist, zero client changes:**

1. keep the **same virtual address and the same port** on the new host — that is what spares every client a config edit
2. install the runtime, import accounts and config (back up redacted copies first)
3. run both for 24 hours, comparing success rate and latency
4. switch client DNS/records, keep the old host for a week as rollback
5. fix the rollback trigger in advance: rising error rate or doubled first-token latency means switch back

#### 结论 / The conclusion

「路由器还是手机」不是价值判断，是四个约束的函数：**路由器赢在常开与网络位置，手机赢在余量与工具链。** 这台老路由器两项都输，所以本方案的网关放在手机；换掉路由器之后，同一套配置可以整段平移，客户端一行不改。

"Router or phone" is not a matter of taste — it is a function of four constraints. **The router wins on uptime and network position; the phone wins on headroom and tooling.** This particular router loses both, so the gateway lives on the phone here; replace the router and the same configuration moves over wholesale, with no client edits.


---

## 和桌面端 agent 协同：躺床上蹬模型 / Cooperating with a desktop agent

上一节是「手机能碰到别的机器」。这一节更进一步：**两边的 agent 互相说话，一起干活。**

### 为什么要协同，而不是全放一边 / Why split, instead of doing it all on one side

手机能跑 agent，但不该跑所有东西。两边各有所长：

| 维度 / Dimension | 手机 / Phone | 桌面 / Desktop |
|---|---|---|
| 算力 / compute | 够用但有限，重活会烫 | 多核、大内存、独显 |
| 常驻 / uptime | 随身，永远在线（贴着身） | 待机耗电，可能关机 |
| 输入 / input | 躺着能用，单手可操作 | 需要坐到桌前 |
| 存储 / storage | 几百 GB | 几个 TB |
| 适合 / good at | 指挥、确认、轻量任务、随时看 | 编译、索引、长任务、批量处理 |

**结论不是「谁替代谁」，而是各干各的：手机负责判断和下令，桌面负责出力气。**

### 三种协同方式 / Three ways to cooperate

| 方式 / Mode | 链路 / Link | 适合 / Use when |
|---|---|---|
| **SSH 直连** | 手机 SSH 到桌面，跑命令 | 一次性任务、不需要对话 |
| **agent 到 agent** | 手机 agent 通过远程控制协议驱动桌面 DSH | 需要来回确认、多轮任务 |
| **双 agent 接力** | 手机 agent 拆任务 → 桌面 agent 执行 → 结果回传 | 长任务、夜间跑 |

| **SSH direct** | phone SSHes into the desktop and runs commands | one-shot tasks, no dialogue needed |
| **agent to agent** | the phone's agent drives a desktop DSH over a remote-control protocol | back-and-forth confirmation, multi-turn work |
| **relay between two agents** | phone agent splits the task → desktop agent executes → results come back | long jobs, overnight runs |

> **三种方式都不要求同一局域网。** 它们都跑在前文那条覆盖网络上：同网段直连，跨网段走打洞或中继。

**第二种是这套形态的关键。** 桌面端跑一个 DSH 实例出来，手机端通过远程控制连过去——发消息、读回复、看状态，和在本机操作没有区别。这时候你躺在床上用手机，实际执行的是桌面的十几核。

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

### 会话记忆也跟着走 / Memory follows you

协同的一个副作用很有价值：**手机端的记忆层里存着「上次桌面做了什么」**。第二天你在手机上问「昨天那个分类跑完了吗」，它答得出来，因为结果已经写进记忆。

这也是为什么记忆层比模型选择更重要（见前文）：**模型换了不影响连续性，记忆断了就全断了。**

### 代价与边界 / Costs and boundaries

| 项 / Item | 说明 / Note |
|---|---|
| 链路质量 / link quality | 两边都要在线；桌面休眠了就连不上，得先唤醒 |
| 延迟 / latency | 跨网时每轮对话有几百毫秒到几秒，不适合毫秒级交互 |
| 双份上下文 / doubled context | 两边各自维护会话，重要结论要显式写回记忆，否则会分叉 |
| 权限 / permissions | 桌面端的 agent 有桌面的全部权限，**确认动作要留给人** |

**最容易出问题的是第四项。** 桌面 agent 能删文件、能跑脚本、能改配置。手机端发出的指令如果一路自动执行到底，一个理解偏差就是一次事故。**所以协同设计里必须有一个「停下来问」的环节**——不是每次，但关键动作必须有。

### 和上一节的关系 / How it relates to the previous section

远程控制讲的是**人**够得着设备；这一节讲的是**agent** 够得着 agent。两者用的是同一层网络——EasyTier 打通网络，SSH 负责认证，agent 协议跑在上面。

所以搭一次，三样都有：人能登进去、agent 能连过去、文件能互相传。

---
### 同一套形态的另一台实例：桌面端的孪生 / The other instance of the same form factor: the desktop twin

前文的架构图里有一个「桌面 DSH」节点。这里展开它：**它不是一台普通开发机，而是同一套形态在 x86 上的第二个实例。**

**这一节的部分内容来自记忆而非当前实测**——写作时那台机器处于关机状态。凡未验证处均标注。

#### 硬件与系统形态 / Hardware and OS form

| 项 / Item | 值 / Value |
|---|---|
| 宿主 / Host | Windows PC |
| 虚拟化 / Virtualization | WSL2（真 Linux 内核 / a real Linux kernel） |
| 架构 / Arch | x86_64 |
| 发行版 / Distro | Ubuntu 26.04 |
| 网络 / Network | WSL mirrored 模式（与宿主共享 IP）+ EasyTier 节点 |

**与手机的分工**：x86_64 上的 Ghidra 与编译工具链跑起来比 arm64 快得多——重活给这台；判断与随时在场给手机。

#### 里面的东西 / What lives inside

- **DSH（同样的 Harness）**：同样的 `--profile web`，同插件组合（记忆 + 免鉴权），记忆系统也是同样的三层结构——**两个实例的记忆各自独立**，重要的结论显式写回，否则会分叉。
- **EasyTier 节点**：加入同一张覆盖网络，虚拟地址固定。两台机器可以互 SSH（`ssh -p <port> root@<virtual-ip>`，各自持有对方的专用密钥），agent 与 agent 之间也可以互相驱动。
- **逆向工具链**：x86_64 版的 Ghidra、jadx 一整套。arm64 上也能跑，但大文件分析交给这台更快。
- **编译能力**：完整的目标工具链。手机侧重验证，桌面侧重产出。

#### 自启与保活：与手机侧同形不同法 / Autostart and keep-alive: same shape, different means

**问题同源**：WSL 实例不是常开的——Windows 会把闲置的 VM 挂起，挂起时网络全断，覆盖网络上这台节点就「消失」了。手机侧防的是「终端关闭拖垮 mount ns」，这里防的是「宿主闲置回收整个 VM」。

两道防线（均为配置层面的常规做法）：

1. **`.wslconfig` 里关掉闲置挂起**（`vmIdleTimeout` 设为不挂起）。VM 常驻，网络不断。
2. **mirrored 网络模式**（`networkingMode=mirrored`）：WSL 与宿主共享网络接口，EasyTier 与 SSH 的端口直接暴露在宿主上，不需要端口转发。

WSL 侧本身有 systemd，服务自启用常规的 systemd unit 即可——**与手机侧的 `service.d` 不同，这里不需要自造守护机制**，因为 mount ns 问题不存在：WSL 的文件系统由 hypervisor 持有，不挂在任何终端上。

**免终端保活的对照**：手机需要 `setsid + sleep infinity` 的 holder；桌面端不需要等价物，但**双端都需要同样的鉴权纪律**——互 SSH 的专用密钥不出各自的机器，`authorized_keys` 限定来源地址。

#### 与手机端的协作模式 / How it cooperates with the phone

| 方向 / Direction | 内容 / What |
|---|---|
| 手机 → 桌面 | 下发长任务：大文件逆向、批量编译、索引构建 |
| 桌面 → 手机 | 用手机网关的模型额度写代码（账号在手机侧维护） |
| 双向 | 文件互传（scp，不经过第三方）；agent 协议互驱 |

#### 状态透明 / Status transparency

**写作这台机器的状态：关机，不可达。** 这本身就是「多实例形态」的一个真实写照——节点会上下线，覆盖网络的意义正是在于**节点在线时自动回来，不在线时不影响别人**。手机侧的记忆里存着这台机器的地址与角色；它开机入网后，一切照旧。


> 下一节把「互派任务」这条链路完整展开：怎么发现对方、不在同一局域网怎么通、结果落在哪里。
---
## 多设备 harness 协同：互相派活 / Multi-device harness cooperation: dispatching work to each other

上一节讲的是「两边 agent 可以一起干活」，但没说清**怎么连、谁先开口、结果落在哪**。这一节把机制讲透：几台装了同一套 harness 的机器，各自能看见对方，能直接把活派过去，对端自己开会话去做，做完把结果派回来。**不需要 SSH 登录，也不需要你当人肉中转。**

### 从「连过去」到「派过去」 / From logging in to handing over

同样是让另一台机器干活，三种做法的差别在**谁维护上下文**：

| 做法 / Approach | 谁在操作 / Who acts | 上下文成本 / Context cost | 适合 / Use when |
|---|---|---|---|
| **SSH 直连** | 你或本机 agent 敲命令 | 全部压在本机：命令、输出、报错都要回传 | 一条命令能解决的事 |
| **远程控制会话** | 本机 agent 驱动对端会话 | 本机要维持对端的会话状态，轮次越多越重 | 需要多轮追问、逐句确认 |
| **互派任务** | 对端 agent 自己决定怎么做 | 本机只留任务与结果，中间过程不占本机上下文 | 目标清楚、过程可以让对端自主 |

**第三种的差别是「交出去」。** 你说的是要什么结果，不是怎么一步步做；对端用什么命令、跑多久、中间失败几次重试，都不进你的上下文。

### 拓扑：一张网里的对等节点 / A mesh of peers, not a star

```
        <node-a> ──┐
                   ├── mesh · 任意两节点直达 · 双向 · 无主从
        <node-b> ──┤
                   │
        <node-c> ──┘
```

三个要点：

1. **没有中心节点。** 手机不是调度器，它只是碰巧最常在线的那个。桌面派给服务器、服务器派回手机，同样成立。
2. **每个节点既是派发方也是执行方。** 装的是同一个 harness，角色由那一刻谁需要什么决定。
3. **可以链式。** A 派给 B 编译，B 做完再派给 C 部署验证，结果沿链路回到 A——**中间每一跳都是对端自己发起的**，不需要 A 认识 C。

### 发现：不填 IP，不填端口 / Discovery without addresses

配对只需要一个名字：

- **同一局域网**：节点之间组播广播，几秒内互相出现，不用填任何地址。
- **组播被挡住**（不少路由器默认拦）：点「局域网探测」，直接扫本网段，只要端口通就能发现，**不依赖组播**。
- **跨网段/跨地域**：见下一节，走覆盖网络或内建互联网组网。
- **端口冲突**：同一台机器跑多个实例时自动退回随机端口，组播仍可发现——所以不要靠记端口来找机器。

**这一点很关键：地址是实现的细节，不是配置项。** 你给机器起名，之后都用名字。

### 不在同一局域网也能协同 / It does not require the same LAN

这是最容易被误解的一条，单独说清：**「同一局域网」只是最短路径，不是前提条件。**

| 路径 / Path | 怎么通 / How it connects | 前提 / Prerequisite |
|---|---|---|
| 同一局域网 | 组播发现，直连 | 无——装上就能用 |
| 覆盖网络 | 前文的 EasyTier 把两台拉进同一虚拟网段 | 两端都加入同一张网 |
| 内建互联网组网 | 面板里填一次授权码，插件自动拉起一个用户态节点 | 一次授权，不用装客户端、不用装 Go |
| 手动名片（配置层） | 在配置里列出对端地址与端口 | 对端可达（端口放行或有中继） |

**跨网之后功能同级。** 发现、派发、结果回传、任务记录，和局域网里完全一样——**不是「局域网全功能、跨网只能凑合」**。差别只在延迟与带宽：局域网是毫秒级，跨网每轮几百毫秒到几秒。

**NAT 后面也能通。** 打洞成功就直连，打不通走中继——所以「家里宽带没有固定公网地址」「手机在蜂窝网」都不构成障碍。真正的前提只有一条：**两端都能建立起一条可寻址的通道。**

**这条链路和远程控制共用同一层网络。** 前文说的 EasyTier、SSH、agent 协议，在这里是三样东西跑在同一条路上：人能登进去、agent 能连过去、任务能互相派。

### 一次派活的完整链路 / One dispatch, end to end

```
你（手机，躺着）：「把这批图片按内容分类，重复的挑出来」
  ↓
本机 agent：先数一下 → 800 张，本机跑太慢
  ↓
派发 → <node-b>（带上：要什么结果、在哪个目录干、这件事的线程标识）
  ↓
对端 agent：收到 → 开一个会话 → 自己决定怎么分类 → 跑 20 分钟
  ↓
对端把结果派回：清单 + 退出码 + 产物路径
  ↓
本机：结果落进任务记录 → 整理成一份清单给你
  ↓
你：「第 3、7、12 组留着，其余删掉」
  ↓
再派一次（同一线程）→ 对端执行 → 回执
```

**关键语义：送达不等于完成。** 派发成功的返回值只代表对端**收下了**；跑完的结果由对端**再派一次**回来，落在任务记录里。中间对端可能失败、可能重试、可能反问你——这些都是它的会话里发生的事，你只看到最终回执。

### 任务是一等公民 / Tasks are first-class

| 概念 / Concept | 作用 / What it does |
|---|---|
| **线程标识** | 同一件事的多轮消息复用同一个会话，对端记得前几轮的结论，不用每次重述背景 |
| **工作目录** | 指定对端在哪个目录下干活，避免它在你不知道的地方改文件 |
| **新会话开关** | 同一件事但想把上下文清干净重开时用；线程不变，历史清空 |
| **任务记录** | 派出去的、收到的都留档：谁派的、什么时候、结果是什么、失败原因 |
| **链式派发** | 对端可以继续往下一台派，A 不需要预先认识 C |

**为什么线程要复用。** 不复用就是每次都从零讲一遍需求——这和「省上下文」的初衷正好相反。复用之后，第二轮只说「第 3、7、12 组留着」就够了。

### 权限与安全边界 / Permissions and boundaries

| 项 / Item | 默认 / Default | 说明 / Note |
|---|---|---|
| 对端任务的写权限 | 受限写入 | 不给全盘权限；局域网与互联网可各配一套，放宽的代价自己认 |
| 配对 | 关闭 | 打开后两端同码，码不符的请求直接拒绝 |
| 配对码的强度 | — | 头是明文，挡的是误连上来的陌生设备；链路走覆盖网络时整段已加密，**只有裸网段直连时才挡不住同网段抓包** |
| 状态文件损坏 | 强制开配对 | 读不出来就收紧，不会因为文件坏了悄悄放开 |
| 一键关闭 | — | 局域网 / 互联网组网可分别停掉，立即生效并持久化 |

**三条硬规矩：**

1. **只放自己的设备。** 这张网里应该只有你的手机、你的桌面、你的服务器。不要把别人的机器加进来，也不要桥接你不拥有的网络。
2. **控制台不出网。** 本机 harness 的 Web 控制台只监听回环——它能驱动整个 agent，没有理由暴露在网段上。
3. **危险动作留给人。** 派发方可以按传输方式放宽对端权限，但**删数据、改系统配置、动生产服务**这类动作，应该在派发指令里明确要求「先停下来问」，而不是让它一路跑到底。

### 什么时候不该派 / When not to dispatch

| 情况 / Situation | 为什么 / Why | 改用什么 / Instead |
|---|---|---|
| 对端离线 | 派发只是排队，不会替你叫醒机器 | 先唤醒，或换一台在线节点 |
| 毫秒级来回 | 跨网每轮几百毫秒到几秒 | 本机做，或 SSH 一次性执行 |
| 大文件搬运 | 任务通道是给指令和结果用的，不是给 GB 级产物用的 | `scp` / `rsync` 走同一张网 |
| 需要你逐步判断 | 对端自主执行，中间不问你 | 远程控制会话，一轮一轮确认 |
| 一次性的单条命令 | 派发的开销大于收益 | SSH 直连 |

**最后一条最容易忽略：不是所有跨机操作都值得走任务通道。** 判据是「对端需不需要自己决定过程」——需要，就派；不需要，就 SSH。

### 和前后两节的关系 / How it fits

- **上上节（远程控制）**：人够得着设备——网络层 + SSH。
- **上一节（和桌面端 agent 协同）**：提出「agent 对 agent」，但停在思路。
- **本节**：把那条思路落成机制——发现、跨网、派发、回传、留档。
- **下一节（分布式 agent 互联）**：把两台常驻实例之间的四条通道摊开——覆盖网络、SSH 与转发、任务通道、MCP 工具桥。

搭一次网络，三样都有：**人能登进去、agent 能连过去、任务能互相派。** 这也解释了为什么「多设备」不是把几台机器拼起来，而是**让它们各自保留判断力，只在需要的时候交换结果**。

---

## 分布式 agent 互联：远程算力、四条通道与 MCP 工具桥 / Distributed agent interlink: remote compute, four channels and an MCP bridge

前两章分别讲了「人怎么连到别的机器」和「任务怎么派过去」。这一章把中间那层补齐：**两台都常驻的实例之间到底架了什么。** 手机侧的实例记作 **C**，桌面侧的实例记作 **W**。两者不是主从——C 赢在「一直在场、能看能点、能做判断」，W 赢在算力、GPU 与大文件。谁都可以调用对方的工具，方向由那一刻的任务决定。

The last two sections covered how a human reaches another machine and how tasks get dispatched. This section fills in the layer underneath: **what is actually strung between two instances that both stay resident.** Call the phone-side instance **C** and the desktop-side one **W**. Neither is the master — C wins on being present, seeing, tapping and judging; W wins on compute, GPU and large files. Either can call the other's tools, and direction is decided by the task at hand.

### 为什么「都常驻」改变了性质 / Why "both resident" changes the nature of it

| 形态 / Setup | 失败的处理 / How failure is handled | 结果 / Consequence |
|---|---|---|
| 临时连一下 / connect occasionally | 连不上就下次再说 / retry some other time | 通道是「可用资源」，不是基础设施 / the link is a resource, not infrastructure |
| 两端都常驻 / both resident | 连不上必须自己回来，且回来之后语义不变 / it must come back by itself, semantics unchanged | 通道变成基础设施：要稳定地址、要自愈、要状态可见 / the link becomes infrastructure: stable addresses, self-healing, observable |

**设计目标因此从「能连上」变成「断了能自己回来」。** 下面四条通道，每一条都自带重连与判活，不依赖人去点一下。

**The design goal therefore shifts from "it connects" to "it comes back by itself".** Each of the four channels below carries its own reconnect and liveness checks; none needs a human to poke it.

**文中记号 / A note on the placeholders.** `:<fwd-a>` 与 `:<fwd-b>` 是两个方向的本地转发端口，都只绑各自机器的回环；`:<ssh-port>`、`:<mesh-port>`、`:<mcp-port>` 才是对端可达的服务端口。把这两类端口混为一谈，是这类配置最常见的一次「本来能用却连不上」。

**A note on the placeholders.** `:<fwd-a>` and `:<fwd-b>` are local forward ports, each bound to its own machine's loopback; `:<ssh-port>`, `:<mesh-port>` and `:<mcp-port>` are the service ports the far side can reach. Confusing the two classes is the most common "it should work and it does not" in this kind of setup.

### 分层详图 · 图三展开 / Layered detail: Diagram 3 expanded

```
C · 手机（Android + Ubuntu chroot）
├─ 入口  本机 DSH :3080（主屏/磁贴/胶囊）；想看 W 面板 → 本机 :<fwd-b>（只绑回环，转发到 W:3080）
├─ 工具  MCP server :<mcp-port>（只绑 tun）· 截图 / 输入 / 文件 / shell / 传感器
├─ 任务  mesh 通道 :<mesh-port>（token 头）· 派活 / 线程 / 回传 / 留档
├─ 模型  网关 :<gw-a> :<gw-b>
├─ 记忆  运行时 / 文档 / 长期库
└─ 守护  boot list → 看门狗 60s → 转发守护（flock + 退避）
                 │
                 │  EasyTier 覆盖网络（节点间加密 · 打洞/中继）
                 │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
                 │
W · 桌面（Windows + WSL2）
├─ 入口  本机 DSH :3080；想看 C 面板 → 本机 :<fwd-a>（只绑回环，转发到 C:3080）
├─ 工具  MCP server :<mcp-port>（只绑 tun）· 编译 / GPU / 大文件 / 转码 / 索引
├─ 任务  mesh 通道 :<mesh-port>（token 头）
├─ 接入  sshd :<ssh-port>（密钥认证 · 限来源地址）
├─ 记忆  三层（与 C 各自独立）
└─ 守护  systemd · WSL 不闲置挂起 · mirrored 网络
```

**四条通道不是四套并列方案，是同一条链路上的四层能力。** 没有 ①，后面三条都没有地址可谈；没有 ②，出问题时人进不去，只能干等自愈；没有 ③，任务就得由人一步步敲；没有 ④，凡是「需要对方某个具体能力」的事，都得为它单独写一段脚本。

**These are not four competing designs but four capabilities on one link.** Without ①, the other three have no addresses to speak of. Without ②, a human cannot get in when something breaks and can only wait for self-healing. Without ③, every task has to be typed step by step. Without ④, anything that needs one specific capability on the far side turns into a bespoke script.

### 四条通道各解决什么 / What each channel is for

| # | 通道 / Channel | 承载 / Carrier | 典型端口 / Typical port | 鉴权 / Auth | 断开时 / On loss |
|---|---|---|---|---|---|
| ① | 覆盖网络 / overlay | L3 虚拟网段 / an L3 virtual subnet | — | 网络自身的节点密钥 / the overlay's own node keys | 守护重连，指数退避 / keeper reconnects with backoff |
| ② | SSH + 端口转发 / SSH and forwards | 人类登录、控制台互投 / human login, console forwarding | `:<ssh-port>` · `:<fwd-a>` · `:<fwd-b>` | 每端一把公钥，限来源地址 / one key per side, source-restricted | 转发守护重连 / forward keeper reconnects |
| ③ | 任务通道 / task channel | 派活、线程、回传、留档 / dispatch, threads, results, logs | `:<mesh-port>` | `X-Dsh-Mesh-Token` | 排队或明确失败 / queue or fail explicitly |
| ④ | MCP 工具桥 / MCP bridge | `tools/list` · `tools/call` · 文件下载 / file download | `:<mcp-port>` | 同一把 token / the same token | 明确失败，不静默降级 / fail loudly, never silently downgrade |

### 通道一 · 先有稳定地址 / Channel 1 · a stable address first

跨机设计里最先死掉的不是服务，是**地址**。WiFi 切换、DHCP 续租、WSL 重启，都会让「上次那个 IP」失效。做法只有一条：**地址由覆盖网络给，不由局域网给。**

- 每个节点加入同一张网，拿到**固定的虚拟 IPv4**，换个物理网络也不变
- 节点用**名字**互相称呼，配置里不写死 IP
- 节点上下线互不影响：W 关机，C 照常工作，只是那条通道断开
- 判定在线只看「虚拟地址可达 + 端口应答」，不看「上次见过」

**The first thing to die in cross-machine designs is not a service but an address.** WiFi switches, DHCP renewals and WSL restarts all invalidate "the IP from last time". There is exactly one fix: **let the overlay hand out the address, not the LAN.** Every node joins one network and gets a fixed virtual IPv4 that survives physical network changes; nodes address each other by name, never by hard-coded IP; nodes come and go without affecting the others; liveness means "virtual address reachable and port answering", not "I saw it earlier".

**地址漂移的兜底 / When the address drifts anyway.** 进程启动时从指定网卡**现取** IPv4，取到就绑，取不到退回回环——宁可这一轮不可用，也不绑到 `0.0.0.0` 上碰运气。这条规则在第四通道里会再出现一次，因为它是暴露面的总闸。

**Fallback for drift.** On start, the process reads the IPv4 **fresh** from a named interface, binds it if found, and falls back to loopback otherwise — better a round that is unavailable than binding `0.0.0.0` and hoping. This rule returns in channel four, because it is the master switch for exposure.

### 通道二 · SSH：人进得去，控制台互投 / Channel 2 · SSH and console forwarding

**SSH 在这套东西里不是「远程登录」那么简单，它是三个用途：**

1. **人的后门**：出问题时，不依赖 agent 自愈，直接进去看进程、看端口、看日志
2. **控制台互投**：两端的 Web 控制台都只绑回环，想看对方的面板，用**端口转发**把它投到本机回环，而不是把它绑到网卡上
3. **文件与命令通道**：一次性操作、小文件搬运，不必占用任务通道

| 项 / Item | 做法 / Practice |
|---|---|
| 监听 / listen | 对端只监听虚拟网段可达的地址，不监听公网 / bind only where the virtual subnet can reach it, never the public side |
| 认证 / auth | 每端一把**专用**密钥（不是日常那把），`authorized_keys` 限来源虚拟地址 / a dedicated key per direction, `authorized_keys` restricted by source |
| 转发端口 / forward ports | `:<fwd-a>` 与 `:<fwd-b>` 都只绑 `127.0.0.1`，不绑虚拟地址 / both bind `127.0.0.1` only, never the virtual address |
| 控制台 / console | 两端都只绑 `127.0.0.1`；需要看对端时用 `-L` 转发 / both bind loopback only; reach the far console with `-L` |
| 保活 / keep-alive | 守护进程持锁运行，断线退避重连；不挂终端 / a keeper holds a lock, reconnects with backoff, never tied to a terminal |
| 判活 / liveness | 读 `/proc/<pid>/cmdline` 与 `comm`，不用 `pgrep -f` / read `/proc/<pid>/cmdline` and `comm`, not `pgrep -f` |

**为什么控制台不能直接绑网卡。** 那个端口能驱动整个 agent——它等同于「这台机器的完整操作权」。把它绑到网段上，等于把操作权交给任何能到达该网段的东西；绑回环 + 转发，则**操作权只交给握有密钥、并主动发起连接的人**。这是本方案里最不肯让步的一条。

**Why the console must not bind a real interface.** That port drives the whole agent — it is equivalent to full control of the machine. Binding it to a subnet hands that control to anything that can reach the subnet; loopback plus a forward hands it **only to whoever holds a key and initiates the connection**. This is the least negotiable rule in the whole design.

**转发方向是双向的。** C 需要看 W 的面板，W 也需要看 C 的：两个方向各一条隧道、各一把密钥、各一个守护。任何一端重启，只有那一条隧道断，另一条照常——**双向不等于对称，两条腿各自独立**。

**Forwards run both ways.** C needs W's panel and W needs C's: one tunnel, one key and one keeper per direction. A reboot on either side kills only that one tunnel while the other keeps running — **bidirectional is not symmetric; the two legs are independent**.

### 通道三 · 任务通道：派活，不占上下文 / Channel 3 · dispatching without burning context

第 9 章讲了机制，这里只补「常驻」带来的三条纪律：

| # | 纪律 / Rule | 原因 / Why |
|---|---|---|
| 1 | **同一个任务复用同一个线程标识** / reuse one thread id per job | 对端记得前几轮结论，第二轮不必重述背景 / the far side remembers earlier rounds |
| 2 | **修正、作废、止损必须开新线程** / corrections, cancellations and stop-losses open a new thread | 旧线程里的指令会被当成「仍在进行」，晚到的作废单可能让对端照旧执行 / a late cancellation inside an old thread gets read as "still valid" |
| 3 | **单条载荷有上限（约两千字符）** / payloads are capped (roughly two thousand characters) | 超长任务描述会被截断，表现为「对端只做了前半句」/ long descriptions get truncated and the far side executes half of it |

**第二条是最容易踩的。** 本机实测过一次：作废单发在旧线程里，对端按原指令继续跑了半个多小时，直到有人发现。**结论：更正类消息一律新线程，且新线程第一句就写「作废上一线程，不要再执行」。**

**Rule two is the one people trip on.** A measured case here: a cancellation sent inside the old thread, and the far side kept running the original job for over half an hour before anyone noticed. **Conclusion: corrections always open a new thread, whose first line is "the previous thread is void, stop executing it".**

**大载荷不要挤进任务通道。** 任务通道是给指令和结果用的；GB 级产物走文件端点（第四通道）或 `rsync`，否则要么被截断，要么把对端的内存吃光。

**Do not squeeze large payloads through the task channel.** It is for instructions and results; gigabyte artefacts go through the file endpoint (channel four) or `rsync`, otherwise they are either truncated or they eat the far side's memory.

### 手机跑不动的时候：远程算力 / When the phone cannot hold the build

这不是「顺便用一下台式机」，是这套形态最硬的需求：**手机能判断、能验证，但大型编译与构建天生不属于它。** 内存峰值、多核吞吐、散热上限、存储写入量——四项里手机最少输三项。

| 任务 / Task | 手机能不能 / Feasible on the phone | 真正的瓶颈 / Real bottleneck | 桌面耗时 / On the desktop |
|---|---|---|---|
| 大型 C/C++（内核、原生库、AOSP 模块）/ large C/C++ (kernel, native libs, AOSP modules) | 不能 / no | 20 GB 级内存峰值、长时间多核 / 20 GB-class peaks, hours of all-core work | 30–90 min |
| 多模块 JVM（Gradle）/ multi-module JVM builds | 勉强，但会热节流 / barely, and it throttles | 构建守护进程本身吃 3 GB 以上 / the build daemon alone eats 3 GB+ | 5–15 min |
| Rust / 交叉编译 / Rust and cross builds | 能跑但慢 / runs, slowly | 依赖下载与编译缓存大 / dependency downloads and caches | 2–10 min |
| 大文件逆向（多核 JVM）/ large-file reverse engineering | 1.5 小时量级并明显发热 / ~1.5 h and it gets hot | 堆内存与 CPU 时长 / heap size and CPU time | 明显更快 / much faster |
| 视频转码、批量图片 / transcoding, batch images | 能跑但吃力 / runs, struggles | 缺少可用的硬件编码路径 / no usable hardware encode path | GPU 加速 / GPU-accelerated |
| 产物写入（GB 级）/ GB-scale artefacts | 存储与写入寿命都要算 / storage and write endurance both count | 连续写放大 / sustained write amplification | 磁盘随便用 / disks are cheap |

**三条判据，满足任意一条就该派出去：**

1. **内存峰值超过手机可用余量**——不是「跑起来慢」，是「根本跑不完」
2. **预计超过十分钟且期间你要用手机**——热节流会把 10 分钟变成 40 分钟
3. **产物超过手机剩余存储**——写不下就是写不下

**Three triggers — any one of them means dispatch:**

1. **peak memory above what the phone has free** — not "slow", but "it never finishes"
2. **longer than ten minutes while you need the phone** — thermal throttling turns ten minutes into forty
3. **artefacts larger than free storage** — if it does not fit, it does not fit

#### 派活模板 / The dispatch template

```
目标：构建什么，产物落在哪个目录
环境：需要哪套工具链、哪个版本、哪些环境变量
约束：只允许写 /work/<job>，不要动既有工程与全局缓存
验收：必须回传 退出码 + 产物清单（路径、大小、哈希）+ 日志尾部 100 行
失败：把错误原文前 200 行贴回，不要自行改依赖或降版本
```

四行里最容易被省掉的是**验收**和**失败**。省掉的后果很具体：对端「跑完了」但你没拿到产物路径；或者对端失败后自己改了依赖，第二次跑出来的东西和你以为的不是一个版本。**派活不是许愿，是带着验收标准的委托。**

The two lines people drop are **acceptance** and **failure**. The consequences are concrete: the far side "finished" but you never got the artefact path; or it failed, changed a dependency on its own, and the second run is not the version you think it is. **Dispatch is not a wish — it is a commission with acceptance criteria.**

#### 完整链路：一次远程构建 / The full path: one remote build

```
C 判定：内存不够，派出去
  ↓  派发（线程 + 模板四段）
W 收到 → 自己开构建 → 失败一次 → 自己重试 → 成功
  ↓  回传：退出码 0 · 产物 /work/job-1203/out.tar · 12.4 MB · sha256:…
C 用文件端点分块下载 → 校验大小与哈希 → 与上次产物比对
  ↓  你：「装上试试」
C 把产物投到手机侧验证环境 → 跑一遍冒烟测试 → 通过
  ↓  结论进记忆：这次怎么构建的、哪一步踩过坑
```

**注意两处：** 产物**不走任务通道**（那是给指令的），走文件端点或 `rsync`；**验证留在手机侧**——手机是最贴近真实使用场景的那一端，桌面只负责产出。

**Note two things:** artefacts **never travel through the task channel** (that is for instructions) but through the file endpoint or `rsync`; and **verification stays on the phone** — the phone is closest to the real usage, the desktop only produces.

#### 为什么不是 SSH 直接跑 / Why not just SSH and run it

| 做法 / Approach | 适合 / Fits | 不适合 / Does not fit |
|---|---|---|
| SSH 直连 / direct SSH | 一条命令、结果就一行 / one command, one line of output | 多阶段构建、失败要重试、日志几百行 / multi-stage builds, retries, hundreds of log lines |
| 互派任务 / dispatch | 目标清楚、过程可以让对方自主 / clear goal, process can be autonomous | 毫秒级来回、需要你逐步确认 / millisecond turnarounds, step-by-step confirmation |

**编译天然是第二种。** 它会失败、会重试、会产生几百行日志、会有中间产物——这些过程压回手机上下文，等于把「省下来的算力」又换成「烧掉的上下文」。

**Builds are naturally the second kind.** They fail, retry, produce hundreds of lines and intermediate artefacts; pulling all of that back into the phone's context trades saved compute for burned context.

### 通道四 · MCP 工具桥：把能力变成工具 / Channel 4 · the MCP bridge: capability as tools

#### 为什么要这一层 / Why this layer exists

没有它，C 想用 W 的 GPU 就得为这件事写一段专用脚本；W 想用 C 的虚拟屏截图，又得写另一段。**两边能力一多，就是 N×M 段脚本。** MCP 把「对方有什么能力」统一成一张工具清单：列出、调用、返回结果，语义固定。

Without it, C wanting W's GPU means one bespoke script, and W wanting a screenshot from C means another. **With N capabilities on each side you get N×M scripts.** MCP collapses "what the far side can do" into one tool list: list, call, return — fixed semantics.

| 侧 / Side | 暴露什么 / What it exposes | 只读还是可写 / Read-only or writable |
|---|---|---|
| C（手机）/ C (phone) | 虚拟屏截图、控件树、点击与输入、文件读写、shell、通知与传感器 / screenshots, view tree, taps and input, file IO, shell, notifications, sensors | 截图与读取只读；点击与写入需显式工具 / capture and reads are read-only; taps and writes are separate tools |
| W（桌面）/ W (desktop) | 编译、GPU 推理、批量转码、大文件索引、OCR / builds, GPU inference, batch transcoding, large-file indexing, OCR | 产物写进约定目录，工具返回路径 / artefacts land in agreed directories, tools return paths |

**共同约定：工具名不暴露本机路径，参数里只出现「约定目录之内的相对路径」。** 这样对端换机器、换目录都不影响调用方。

**Shared rule: tool names never leak local paths, and arguments carry only relative paths inside agreed directories.** The far side can change machines or directories without breaking callers.

#### 绑定：只绑隧道接口 / Binding: the tunnel interface only

```
启动 ─▶ 从 MCP_BIND_IFACE 指定网卡读 IPv4
          ├─ 读到 ─▶ 绑该地址
          └─ 读不到 ─▶ 绑 127.0.0.1（本轮不可用，但不暴露）
```

三条禁令：

- **不绑 `0.0.0.0`**：那等于让物理网段、乃至同机的任何网络都能试
- **不绑公网地址**：这套方案的前提就是不开公网端口
- **不靠「上次那个 IP」**：地址漂移之后旧值会绑到不存在的网卡上，进程起不来却不报错

**Three prohibitions:** never `0.0.0.0` (that exposes it to the physical segment and anything on the host); never a public address (the premise is no public ports at all); never "the IP from last time" (after drift, the stale value binds a dead interface and the process fails to start while looking fine).

#### 鉴权：复用同一把 token / Auth: reuse the same token

| 项 / Item | 做法 / Practice |
|---|---|
| 头 / header | `X-Dsh-Mesh-Token: <secret>`，与任务通道同一把 / same secret as the task channel |
| 链路 / link | 头是明文，但整条链路在覆盖网络里已加密，不是裸奔 / the header is plaintext, but the link under it is encrypted by the overlay |
| 来源 / source | 只有持有 secret 的节点能调用；无匿名模式 / only nodes holding the secret; no anonymous mode |
| 轮换 / rotation | secret 改动后，两侧守护各重启一次，旧连接全部失效 / after rotation, restart both keepers; old connections die |
| 审计 / audit | 每次调用记来源地址、工具名、耗时、结果码 / per call: source, tool, duration, result code |

**为什么不给 MCP 单独一套凭证。** 多一套凭证就多一处会不同步的地方；任务通道和工具桥本来就只在同一张虚拟网段内互相调用，**同一把 secret + 同一张网** 已经是最小面。

**Why not a separate credential for MCP.** A second credential is a second thing to fall out of sync; the task channel and the bridge are only ever called from inside the same virtual subnet, so **one secret plus one network** is already the minimal surface.

#### 单实例：一把锁 / One instance, one lock

工具桥是**单实例**的：同一台机器上两个进程抢同一个端口，后者绑定失败却可能以「已启动」的样子留在后台，调用方就会连到一个不存在的服务上。做法是**文件锁**：

- 启动先 `flock` 拿锁，拿不到就直接退出并打印「已有实例在跑」
- 锁文件与进程绑生命周期，进程被强杀后锁自动释放
- **锁文件在运行期间不要删**：删了锁，第二个实例就能起来抢端口

**The bridge is single-instance.** Two processes racing for one port can leave the loser looking "started" while bound to nothing, and callers then talk to a service that does not exist. Hence a file lock: `flock` on start, exit with "an instance is already running" if it fails; the lock lives and dies with the process; **do not delete the lock file while running** — deleting it lets a second instance grab the port.

#### 大载荷：文件端点 / Large payloads: the file endpoint

JSON-RPC 里塞二进制是错的：base64 会膨胀三分之一，还会被单条消息上限截断。所以工具**只返回路径与摘要**，真正的产物走 HTTP：

```
GET /file?name=<相对路径>
  ├─ 路径必须在白名单目录内，禁绝对路径、禁 `..`
  ├─ 只读，不允许覆盖已有文件
  └─ 超限直接拒绝，并给出实际大小
```

**规则一句话：JSON 走指令，文件走端点，两者不混。**

**In one line: instructions over JSON, artefacts over the endpoint, never mixed.**

#### 失败语义 / Failure semantics

工具桥**不允许静默降级**：连不上就报「对端不可达」，不要假装「本机也能做」然后返回一个质量更差的结果。原因很实际——**降级的结果看起来是对的**，等发现时已经写进记忆、进了结论，清理成本远高于一次明确的失败。

**No silent degradation.** If the bridge cannot reach the far side, it reports "unreachable" instead of quietly doing a worse job locally. The reason is practical: **a degraded result still looks correct**, and by the time anyone notices it is already in memory and in the conclusions.

### 互相修复：两边都能从外面救对方 / Repairing each other from the outside

两端常驻最实际的收益不是算力，是**冗余**：一台的 agent 起不来时，另一台可以从外面把门打开。前提是三条——对方有可登录的入口（SSH）、有人知道怎么拉起服务（自启清单）、修复动作有留档（任务记录）。

| 故障 / Fault | 从哪边修 / Fixed from | 怎么修 / How | 边界 / Limit |
|---|---|---|---|
| chroot 起不来、依赖坏了 / chroot will not start, broken deps | W → C | SSH 进去看启动日志、补依赖、拉起服务 / log in, read the boot log, restore deps, start services | 不动 Android 分区 / never touch Android partitions |
| 网关不响应、上游全挂 / gateway dead | W → C | 查进程、端口、上游配置，重启网关 / check process, port, upstreams; restart | 需要 C 侧自启兜底 / needs the boot list on C |
| 端口转发断了、面板打不开 / forwards dead, panel unreachable | 任一侧 / either side | 杀守护、清锁、重起；先只读确认再动手 / kill keeper, clear lock, restart | 锁文件运行中不删 / do not delete a live lock |
| WSL 被挂起、节点消失 / WSL suspended, node gone | C → W | 派任务或 SSH 唤醒；查 systemd 单元 / wake by dispatch or SSH; check units | 唤醒需宿主配合 / the Windows host must cooperate |
| 编译环境依赖坏了 / broken build deps | C → W | 走 MCP 或任务通道跑修复脚本，回传日志 / run a repair script over MCP or the task channel | 不动宿主 Windows / never touch the Windows host |
| token 过期、时钟漂移 / expired token, clock drift | 任一侧 / either side | 同步时钟、轮换 token、两侧守护各重启一次 / sync clocks, rotate, restart both keepers | 轮换要记时间 / record the rotation time |

**四条修复纪律：**

1. **先只读诊断，再动手。** 三条命令能看清的事，不要直接重启。
2. **只修运行环境，不动对方的数据。** 修依赖可以，删工程不行。
3. **每次修复留档**：谁修的、改了哪个文件、验证命令是什么、结果如何。
4. **修复脚本走同一条加密通道。** 不引入第三方跳板，也不临时开公网端口——**救火的时候最容易破坏边界，所以边界必须提前写死。**

**Four rules for repair:**

1. **Read-only diagnosis first.** If three commands can tell you what is wrong, do not start by rebooting.
2. **Fix the runtime, never the other side's data.** Restoring a dependency is fine; deleting a project is not.
3. **Every repair leaves a record**: who, which file, which verification command, what result.
4. **Repair scripts travel the same encrypted channel.** No third-party jump host, no temporarily opened public port — **boundaries are easiest to break during a fire, so they must be fixed in advance.**

**一个真实的方向感：** 手机侧坏掉时，桌面侧是「备用控制台」；桌面侧坏掉时，手机侧是「备用控制台」。两边都坏的概率远低于单边坏，而两边的故障原因很少相同——一个是 Android 侧升级，一个是 Windows 侧休眠。**这就是为什么要两台常驻，而不是一台常驻 + 一堆被管设备。**

**A real sense of direction:** when the phone breaks, the desktop is the standby console; when the desktop breaks, the phone is. Both failing at once is far rarer than either, and the causes rarely match — one is an Android update, the other a Windows sleep. **That is why two resident instances beat one resident plus a pile of managed devices.**

### 一次跨机工具调用，端到端 / One cross-machine tool call, end to end

```
你（手机）：「用桌面的 GPU 把这一批图跑一遍识别」
  ↓
C 的 agent：判断本机不合适 → 选 W 侧的工具
  ↓
C ── tools/call(gpu_batch, {dir: "inbox/2026-12", out: "out/1203"}) ──▶ W:<mcp-port>
  ↓
W：校验 token 与目录 → 起独立进程跑 GPU → 写产物到约定目录
  ↓
W ── 返回 {count, out_dir, summary} ──▶ C
  ↓
C ── GET /file?name=out/1203/summary.json ──▶ W   （分块下载）
  ↓
C：结果进记忆 → 回你一句「跑完了，重复 37 组」
  ↓
W：进程退出，显存归还（按需拉起，不用即释放）
```

**注意最后一步。** 工具调用不是常驻服务：GPU 只在这一次调用里被占用，跑完就退。**能力是常驻的，占用不是**——两者混为一谈，桌面就会被一个「忘了退出的进程」长期吃住。

**Note the last step.** A tool call is not a resident service: the GPU is held for this call only and released on exit. **The capability is resident; the occupancy is not.** Confusing the two lets one forgotten process camp on the desktop indefinitely.

### 一条加密网上的五种用法 / Five uses of one encrypted overlay

把「穿透 + 加密」这层单独说清，因为它同时承载五件事，很多人以为要装五套东西。**实际是同一条链路上的五种用法：**

| # | 用法 / Use | 协议与形态 / Protocol and shape | 走哪条通道 / Channel | 鉴权 / Auth | 典型场景 / Typical case |
|---|---|---|---|---|---|
| 1 | **token 调用与数据传输** / token calls and data transfer | HTTP JSON + 分块下载 / HTTP JSON plus chunked download | 任务通道 · 文件端点 / task channel, file endpoint | `X-Dsh-Mesh-Token` | 派活、回传结果、拉取 GB 级产物 / dispatch, results, GB-scale artefacts |
| 2 | **网关互联** / gateway interlink | OpenAI 兼容 `/v1` / OpenAI-compatible `/v1` | 模型网关端口 / gateway port | 每调用方一把 API key / one key per caller | 桌面用手机的账号额度；手机用桌面的本地模型 / desktop uses the phone's quota; phone uses the desktop's local model |
| 3 | **MCP 互相调用** / MCP mutual calls | JSON-RPC `tools/list` · `tools/call` / JSON-RPC | MCP 端口 / MCP port | 同一把 token / same token | 调对方的 GPU、编译、截图、控件树 / GPU, builds, capture, view tree |
| 4 | **SSH 互相登录** / SSH both ways | SSH + 端口转发 / SSH and forwards | `:<ssh-port>` | 每方向一把公钥 / one key per direction | 人工排障、一次性命令、控制台互投 / troubleshooting, one-off commands, console forwarding |
| 5 | **环境互相修复** / mutual repair | 1 + 4 的组合 / a mix of 1 and 4 | SSH + 任务通道 / SSH and the task channel | 公钥 + token | 一端起不来，另一端从外面救 / one side down, the other fixes it |

#### 加密与穿透各管什么 / What encryption and traversal each cover

| 层 / Layer | 解决 / Solves | 不解决 / Does not solve |
|---|---|---|
| **覆盖网络** / overlay | NAT 穿透（打洞，失败走中继）、节点间链路加密、固定虚拟地址 / NAT traversal (hole punching, relay on failure), link encryption between nodes, fixed virtual addresses | 谁有权调用某个端口——那是应用层的事 / who may call a port — that is the application layer |
| **应用层** / application | token、公钥、来源限制、只绑隧道接口 / tokens, keys, source restriction, binding the tunnel interface only | 链路上的窃听与中间设备——那是网络层的事 / link-level interception — that is the network layer |

**两句话记住：加密不等于授权，打洞不等于开公网。** 覆盖网络把「能到达」这件事解决了；「能不能用」由 token 与公钥决定；「暴露多大面」由绑定策略决定（只绑隧道接口，不绑 `0.0.0.0`，不绑公网）。

**Two sentences worth keeping: encryption is not authorisation, and hole punching is not a public port.** The overlay solves reachability; token and keys decide permission; binding decides exposure (tunnel interface only — never `0.0.0.0`, never the public side).

#### 为什么不用端口映射 / Why not port forwarding

| 做法 / Approach | 暴露面 / Exposure | 失效方式 / Failure mode |
|---|---|---|
| 公网 IP + 端口映射 / public IP plus port forwarding | 全互联网可试，扫描器每天都在试 / the whole internet can try; scanners try daily | 一个弱口令就是一次入侵 / one weak credential is a breach |
| 第三方内网穿透 / third-party tunnel service | 流量过别人的机器 / traffic crosses someone else's box | 服务商停服、限速、被墙 / the vendor shuts down, throttles, or gets blocked |
| 覆盖网络 + 应用层鉴权 / overlay plus app-layer auth | 只有持密钥的节点能到达 / only nodes with keys can reach | 节点掉线，重连即恢复 / a node drops, reconnects, resumes |

**第三条不是「更安全的端口映射」，是换了一个前提：不再假设「网络边界可信」。** 每条连接都要过鉴权，每个服务只绑该绑的接口，随时可以一键关掉整张网——这三个动作在端口映射方案里都做不到。

**The third row is not a safer port forward; it changes the premise: the network boundary is no longer assumed trustworthy.** Every connection passes auth, every service binds only what it should, and the whole mesh can be switched off in one move — none of which port forwarding allows.

#### 一句总结 / In one line

**穿透负责「找得到」，加密负责「路上看不见」，token 与公钥负责「进门要对暗号」，绑定负责「门开在哪面墙」。** 四件事各管一段，缺一件这套互联就不成立。

**Traversal finds the way, encryption hides the road, tokens and keys check the password at the door, and binding decides which wall the door is on.** Four jobs, four owners; drop one and the interlink no longer holds.

### 断线、重启、地址漂移 / Disconnects, reboots, address drift

| 故障 / Fault | 表现 / Symptom | 恢复机制 / Recovery | 验证 / Verify |
|---|---|---|---|
| 覆盖网络断 / overlay down | 虚拟地址不可达 / virtual address unreachable | 守护重连，退避 5 s→5 min / keeper reconnects, backoff 5 s to 5 min | `ping <virtual-ip>`，再看节点列表 / then the node list |
| 隧道断 / tunnel down | 本机转发端口无响应 / local forward port dead | 转发守护重连；不重建密钥 / keeper reconnects; keys untouched | 本机端口 `curl` 得到对端页面 / local curl returns the far page |
| 工具桥退出 / bridge exited | `tools/call` 报连接拒绝 / connection refused | 监管拉起；flock 防双开 / supervisor restarts; flock prevents doubles | 端口绑在隧道地址上，不是 `0.0.0.0` / bound to the tunnel address |
| 对端重启 / far side reboots | 一段时间全断 / total outage for a while | 对端自启清单拉起服务；调用方重试 / boot list brings services up; callers retry | 重连后线程仍在，旧结果能取 / thread intact, old results fetchable |
| 地址漂移 / address drift | 进程起来但绑错 / process up, bound wrong | 启动现取接口地址，取不到退回环 / read interface address at start | `ss -lntp` 看绑定地址 / check bound address |

**双端重启的顺序不重要。** 谁先起来都可以：先起的一端等另一端，服务起来后自然可达。**顺序无关**是这套设计的硬指标——如果必须「先起谁再起谁」，那它就不是基础设施。

**Boot order does not matter.** Either side first: the early one waits, and once the other is up it becomes reachable. **Order independence is a hard requirement** — anything that needs "start this one first" is not infrastructure.

### 端口与自检 / Port map and self-check

```sh
# 1. 覆盖网络：节点在，地址对
easytier-cli node | grep -E '<c-name>|<w-name>'

# 2. 监听面：MCP 与任务通道只出现在隧道地址上
ss -lntp | grep -E ':(<mcp-port>|<mesh-port>)'
#    期望：10.<a>.<b>.<c>:<mcp-port>  ...  不是 0.0.0.0 或 *:<mcp-port>

# 3. 鉴权：无 token 必须被拒
curl -s -o /dev/null -w '%{http_code}\n' http://10.<a>.<b>.<w>:<mcp-port>/tools/list
#    期望：401

# 4. 工具清单：带 token 能列出
curl -s -H "X-Dsh-Mesh-Token: <secret>" http://10.<a>.<b>.<w>:<mcp-port>/tools/list | head

# 5. 单实例：只有一个进程持锁
ls -l /run/<bridge>.lock && ps -o pid,args -p "$(cat /run/<bridge>.lock)"
#    锁文件若只存锁、不存 pid，用 fuser 或 ss -lntp 反查占用者
```

**端点路径按你的实现而定**——上面用 `/tools/list` 作示意，换成你实际暴露的路径即可；判据是「无 token 401、有 token 200」，而不是路径名。

**自检的意义不在「跑一遍」，在「下次出问题时有据可查」。** 这五条覆盖了四通道的每一层，任何一条不对，故障范围就锁定了。

**The point of the checklist is not the run itself but having evidence next time something breaks.** These five lines cover every layer; whichever fails localises the fault.

### 边界与纪律 / Boundaries and discipline

| 项 / Item | 默认 / Default | 说明 / Note |
|---|---|---|
| 只连自有设备 / own devices only | 强制 / hard | 这张网里只有自己的手机、桌面、服务器 / only your own phone, desktop, server |
| 匿名调用 / anonymous calls | 不存在 / none | 两个通道共用一把 token，没有「免鉴权」开关 / one token, no no-auth switch |
| 写类工具 / writable tools | 显式命名 / explicit names | 截图与读取只读，写入是单独的工具，调用前看得见 / reads are separate from writes |
| 大载荷 / large payloads | 走文件端点 / file endpoint | 只读白名单目录，禁绝对路径与 `..` / whitelisted dirs, no absolute paths, no `..` |
| 危险动作 / consequential actions | 留给人 / left to the human | 删数据、改系统配置、动生产服务，要求在指令里写明「先停下来问」 / require "stop and ask" in the instruction |

**三条硬规矩：**

1. **能力可以共享，权限不共享。** 调用方拿到的是「这个工具能做什么」，不是「对端那台机器的 root」。
2. **任何一条通道断了，都必须是「明确失败」而不是「换个方式凑合」。** 凑合的结果会污染记忆与结论。
3. **工具桥不开公网、不绑 `0.0.0.0`、不设无鉴权模式。** 这三条没有例外，也没有「临时打开一下」的口子。

**Three hard rules:** capability is shared, authority is not; any broken channel must fail loudly rather than improvise; and the bridge never touches the public internet, never binds `0.0.0.0`, and never runs without auth — no exceptions, no "temporarily open" loophole.

### 和前后章的关系 / How it fits

- **上上章（远程控制）**：人够得着设备——网络层与 SSH。本章把它扩成「双向」。
- **上一章（多设备派活）**：任务怎么交出去。本章补上「任务之外，能力怎么被直接调用」。
- **本章**：四条通道各自的自愈、绑定、鉴权、失败语义——把「能连」变成「可依赖」。
- **下一章（宿主共存）**：回到单机，讲这些服务怎么和一台日常手机共存，不打架。

Set the link up once and you get four things: **stable addresses, a human back door, a task channel, and a tool bridge.** The difference between a demo and infrastructure is exactly the four columns above — binding, auth, single instance, and failure semantics.

## 宿主共存设计 / Host coexistence design

双重形态的难点不是「跑起来」，而是「跑起来之后宿主侧还能当普通手机用」。三项工程决策：

1. **路径与模块解耦 / Data decoupled from the module dir** — 运行时数据不放在模块目录里，可独立备份、可多实例、升级不丢数据
2. **授权面收敛 / Narrowed authorization surface** — root 授权经专用桥接组件完成，宿主层不留通用 su 二进制，每次提权可审计
3. **服务化自启 / Service-mode autostart** — 宿主侧组件以系统服务形态常驻，开机自动拉起，不依赖任何用户手动操作

三项都先在工程上站得住：可备份、可审计、可复现。副作用是「环境基线不再是所有人默认的那一套」——部分以默认基线为锚点的应用，在这个环境下不再产生误判，于是日常应用与工作站**并存于同一台设备**，支付、扫码与 Ghidra 编译互不干扰。

**这三项的意义在于「成品形态」**：做完之后，它不再是一台「装了奇怪东西的测试机」，而是一台日常主力——该付的款能付、该扫的码能扫、该跑的编译能跑，同一台设备上同时成立。这才是这套形态的终点，不是折腾本身。

详细做法见下文「组装流程细化」§4。

## 功耗实测 / Measured power profile

本节为实测数据（电池接口直读，8300 mAh，健康度 100%）：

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
- 多一台常驻实例 = 多一套升级、密钥与 token 轮换；跨机链路的故障面比单机大，自检与留档不是可选项
- A second resident instance means a second upgrade path, key set and token rotation; the cross-machine link adds failure surface, so self-checks and logs are not optional
- 全链路稀有 = 踩坑没有 StackOverflow 答案，一切自己排查
- Rarity means no StackOverflow answers — you debug everything yourself
- **这是台会砖的设备**。别拿主用机做，备用机先把救砖链路自己走一遍 / **It is a device that can brick.** Keep it off your daily driver, and rehearse the recovery chain on the spare unit first

---

## 组装流程 / Build walkthrough

零 → 一的完整路径（每步都是公开技术，难点在集成纪律）：

1. **宿主侧模块层 / Host-side module layer** — 在模块管理器中安装两个核心模块：chroot 生命周期管理器 + 本形态的宿主桥接模块
   ![Module manager showing chroot manager and bridge modules](docs/screenshots/01-module-manager.jpg)
2. **chroot 生命周期 / chroot lifecycle** — 独立 App 管理启动/停止/备份，控制台实时输出挂载与命名空间日志；开机自启开关在界面上一键启用
   ![Ubuntu chroot manager app](docs/screenshots/02-ubuntu-chroot-manager.jpg)
3. **宿主共存调优 / Host coexistence tuning** — 调整 chroot 存放路径、授权通道与自启方式三项（见上文「宿主共存设计」），使金融类完整性检测与工作站并存
4. **虚拟屏调试 / Virtual display for testing** — 通过桥接模块的虚拟屏能力，把被调试 App 拉起在隔离副屏上观察与操作，主屏不被占用、痕迹留在虚拟环境内
   ![Web UI with virtual display monitor panel](docs/screenshots/04-web-ui-virtual-display.jpg)
5. **宿主仍是日常手机 / The host stays a daily phone** — 组装完成后宿主照常使用：桌面、常用 App、系统监控一应俱全，AI 能力以状态栏胶囊形式常驻
   ![Host home screen with status capsule](docs/screenshots/11-host-home-a.jpg)
6. **浏览器内工作台 / Browser-based workbench** — 在手机浏览器打开 Agent 的 Web 控制台，指令、文件、会话全在一个页面
   ![Web UI start page](docs/screenshots/03-web-ui-start.jpg)
7. **模型接入 / Model onboarding** — 控制台内配置多家模型提供商（含本地聚合网关），任一模型可切换
   ![Model provider settings](docs/screenshots/08-model-providers.jpg)
8. **会话运行 / Sessions in flight** — 上下文统计、Agent 编队视图、命令面板、插件市场、按需工具加载，全部跑在手机浏览器里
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

---

### 前置 · 网络与依赖获取 / Prerequisite · network and dependency sources

**这一节必须放在第一步之前读。** 部署过程要从三类地址取东西，而这三类地址在不同网络环境下的可达性差别很大——同一条命令，在一台机器上十秒跑完，在另一台上可能几分钟超时。先确认能不能取到，再谈装。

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

```sh
# 官方 / official
https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
# 镜像 / mirror（以清华为例 / TUNA example）
https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
```

**下载完必须校验。** 镜像站理论上可能滞后或被误同步，hash 是最省事的验证手段：

```sh
# 取官方校验清单（或其镜像副本）
curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/SHASUMS256.txt -o SHASUMS256.txt

# 比对
grep "linux-arm64.tar.xz" SHASUMS256.txt
sha256sum node-v22.19.0-linux-arm64.tar.xz
```

两行哈希必须**逐字符相同**。不相同就重新下载；仍不同则换一个镜像源——不要带着不确定的二进制往下走。

---

#### npm：换 registry / npm: switching registry

`npm i -g @deepseek-ai/dsh` 默认走 `registry.npmjs.org`。慢或不通时，改用响应更快的公开 registry：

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

```sh
npm config set registry https://registry.npmjs.org
```

**用镜像时，`npx` 和 `dsh plugin add` 也要带同样的源**，否则会出现「包装好了但插件拉不下来」的半成品状态：

```sh
export npm_config_registry=https://registry.npmmirror.com
dsh plugin add dsh-mnemon
unset npm_config_registry
```

---

#### GitHub：模块下载 / GitHub module downloads

模块 zip 在 Releases 页。GitHub 的下载速度在不同网络下差异很大，常见现象是**页面能开、文件下载卡在几十 KB/s**。

处理顺序 / order of attempts:

1. **换时间** — 同一文件在不同时段速度差别很大，隔一会儿再试往往就好
2. **用仓库的 Release 直链**而非网页按钮 / use the direct Release asset URL rather than the web button
3. **在可达环境下载后传入设备** — 见下节 / fetch elsewhere, transfer to the device — see below
4. 仍然不行，说明该网络到 GitHub 的路径有持续问题，**先用离线方式装完再说**，不要卡在这一步

---

#### 离线部署 / Offline deployment

这是最稳的方式，也是**唯一不依赖手机网络的方式**。适合：手机没有可用的外网、流量受限、或反复超时。

思路：在有网的机器上把三样东西下齐，一次性推进手机。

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

- `npm pack` produces a tarball of **that package only**, not its dependency tree. Pack the dependencies too, or copy the whole `node_modules` over.
- The offline install is **the version you packed that day**. Upgrading means repeating the download. That is exactly why online is preferable when it works.

---

#### 其他容易卡住的细节 / Other things that stall

**时间不同步会让 HTTPS 直接失败。** 证书校验依赖系统时间，chroot 刚起来时时钟可能还没对齐，表现为「所有 https 请求莫名失败」。先对一次时：

```sh
date -u                          # 看当前 UTC 时间
# 若偏差明显（几分钟以上），在宿主侧开启自动对时后再进 chroot
```

**磁盘空间按倍数预留，不要贴着余量装。** rootfs 解压 + Node + npm 缓存 + DSH 依赖，实际占用会显著超过各文件的下载体积。装之前先看：

```sh
df -h /data /opt
```

留出至少 **2 GB 余量**。空间不足时的典型症状是「解压到一半失败」，且失败信息未必指向磁盘。

**编译类操作要插电。** 装依赖、解压大文件、跑首次索引都会持续吃电，中途掉电可能留下半损坏的目录。这类操作几十分钟就完，插着电做。

**SELinux 与挂载权限**：chroot 内的 `/sdcard` 绑定目录权限可能与预期不同，表现为「文件在但读不了」。检查：

```sh
ls -ld /sdcard /data/local/tmp
id
```

必要时把临时文件放到 `/data/local/tmp`（宿主侧可写、chroot 也能访问），而不是依赖 `/sdcard`。

**npm 缓存会悄悄吃掉几个 GB。** 空间紧张时清它，但**不要**在安装过程中清：

```sh
npm cache clean --force          # 仅在安装全部完成后
du -sh ~/.npm
```

---

#### 三句话总结 / Three-line summary

1. **先跑一遍可达性自测**，哪个地址不通就只换那个，不要整体换方案
2. **换源必须校验哈希**，镜像的便利不值得用一个不确定的二进制来换
3. **装不进去就走离线**，把下载和安装拆成两步，比在超时里反复挣扎快得多

### 第 1 步 · chroot 容器模块 / Step 1 · the chroot container module

**用什么**：ARM64 Android 上的 Magisk/KernelSU 模块形式的 Ubuntu chroot 部署器。本文这台设备用的是 [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android)（`Ubuntu For Android`，模块 id `auto_ubuntu`，随包附带 Ubuntu 26.04 的 ARM64 rootfs）。

> 注意：该仓库**未声明开源许可证**（GitHub 显示 no license）。无许可证默认保留全部权利，严格来说只便于自用，二次分发前请先联系作者。
>
> Note: this repository **declares no license** (GitHub shows none). No license means all rights reserved by default — fine for personal use, but contact the author before redistributing anything.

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

**这一步最容易踩的坑 / The trap on this step**

该模块的启动脚本会把 rootfs 路径**写死在脚本内部**（`/data/Ubuntu`），模块目录里的 `PATH` 文件只是安装时用的。也就是说：

- 想换存放位置，改 `PATH` 文件没用，得直接改启动脚本里的变量，或者按 §4.1 做软链/迁移
- 改之前先 `grep -rn` 把**所有**硬编码该路径的文件列出来

```sh
# 先看清楚有谁写死了路径
grep -rn "/data/Ubuntu" /data/adb/modules/*/system/bin/ /data/adb/service.d/ 2>/dev/null
```

**先跑起来，再谈迁移。** 第一次部署不要同时改路径——「跑不起来」和「路径改了」两个变量同时存在，排查会疯。

---

### 第 2 步 · chroot 内装 Node.js / Step 2 · Node.js inside the chroot

DSH 要求 Node.js 22。chroot 里的系统 Node 往往太老，别用 `apt install nodejs` 赌版本。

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

**先手动跑，不要急着做自启。** 手动跑能看到所有输出，出问题一眼就知道在哪一步。等第 6 步再交给服务托管。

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

---

### 第 4 步 · 两个插件 / Step 4 · two plugins

Web 控制台里打开插件市场，按顺序装：

**① 本地免鉴权 / local no-auth**

```sh
dsh plugin add github:zhj9709/dsh-local-no-auth
```

作用：绑定在 `127.0.0.1` 时免去每次进控制台都要走一遍登录。

**它有且只有一个安全前提：只在回环地址上监听时使用。** 一旦哪天改成公网或局域网监听，第一个动作就是把它卸掉——否则任何人访问 3080 都不需要凭据。

**② 记忆托管 / memory**

```sh
dsh plugin add dsh-mnemon
```

作用：三层记忆——每轮注入的运行时层（约 10 KB 上限）、按需检索的文档层、语义召回的长期层。

**装完重启 DSH**，两层插件都要重新加载才生效。

**验证两件事**：

```sh
dsh plugin list | grep -E "no-auth|mnemon"
```

第二件事无法用命令验证，得看现象：**新开一个会话，问它上周做过的某个决定**。答得出来 = 记忆层在工作；答不出来 = 没加载或没有历史。

**为什么第二个比第一个重要得多。** 免鉴权只省你十秒；记忆层决定的是「这个 agent 有没有连续性」。没有记忆的 agent 每次都从零开始，永远是个更聪明的聊天框。这也是为什么它排在「选什么模型」之前。

---

### 第 5 步 · AI Mobile Use 模块 / Step 5 · the AI Mobile Use module

**用什么**：`agent_mobile_use_0.8.6_fluidcloud`（包名 `com.agent.mobileuse`）。上游是 [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android)。

它做三件事，缺一件形态就不完整：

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

**验证**：

```sh
dumpsys activity services com.agent.mobileuse | grep -c "ServiceRecord"
```

大于 0 说明服务注册成功。

---

### 第 6 步 · 串成开机自启 / Step 6 · wire it into boot

到这里三块都能手动跑起来了，但**重启一次全没了**。这一步把它们串起来。

**写在宿主侧，不要写在 chroot 里。** 原因：chroot 里的守护进程会随 mount namespace 一起死，还会把 `/dev` 带走（详见 §5）。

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

---

### 第 7–8 步 / Steps 7–8

共存调优见 §4，验收清单见 §6。两者都做完，这台设备才算能当日常机用。

---

### 一键检查脚本 / One-shot check

全部装完，跑这个看整体是否成形：

```sh
echo "=== chroot ==="        ; grep -c "$ROOTFS" /proc/mounts
echo "=== node ==="          ; nsenter -t 1 -m -- chroot "$ROOTFS" /usr/local/bin/node -v 2>/dev/null
echo "=== dsh 监听 ==="       ; ss -ltnp 2>/dev/null | grep 3080
echo "=== dsh 进程 ==="       ; ps -A 2>/dev/null | grep -c "[d]sh --profile"
echo "=== mobileuse 服务 ===" ; dumpsys activity services com.agent.mobileuse 2>/dev/null | grep -c ServiceRecord
echo "=== 自启脚本 ==="       ; ls -l /data/adb/service.d/*.sh 2>/dev/null
```

六行全有输出且数字合理，说明整条链路接上了。任何一行空着，回到对应步骤。

---

## 组装流程细化 / Build notes

上面八步是骨架，这一节是每一步真正会卡住人的地方。**动手之前先读第 0 节。**

> **上面那份是手册，这一节是理由。** 流程里哪一步会翻车、以及为什么那些取舍是这样。
>
> **The walkthrough above is the manual; this section is the reasoning.** Where the flow breaks, and why the trade-offs are what they are.

### 0. 先在备用机上搭，稳定后它就是日用机 / Build on a spare — then it becomes the daily phone

先说清楚目标：**这套形态做成了，最终就是一台稳定、安全、可以当主用机使的日常设备。** 支付、扫码、银行、通讯录、聊天，一样不少地跑在它上面。本文记录的这台一加 Ace 6T，做完全部调优、验收清单逐条通过之后，就替代了原来的主力机——现在它是这台设备唯一的手机。

但**搭建过程**和**运行结果**是两件事，得分清楚：

- **搭建阶段**：root、装模块、改挂载、跑看门狗，这是一台会砖的设备在做实验。误操作一次，代价是通讯录和聊天记录。所以搭建阶段放在备用机上做，主用机全程不碰。
- **运行阶段**：第 4 节的三项共存调优做完、验收清单逐条过之后，设备回到「日常主力」状态。这时候它才该进你的口袋。

- **Build phase**: root, modules, mount changes, watchdog — this is experimenting on a device that can brick. One wrong move costs you your contacts and chat history. So build on a spare; leave the daily driver untouched.
- **Run phase**: once the three coexistence decisions in §4 are done and the acceptance checklist passes, the device is back to being a normal daily phone. That is when it belongs in your pocket.

**本文记录的这台**：一加 Ace 6T，先当备用机做搭建与调优，完成后按日用机标准使用。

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

**别的品牌要自己变通 / Other brands: adapt, don't copy**

本文的实现细节绑定了 OPPO 系的三样东西。换牌子这三样都得换，不能照抄：

| 能力 / Capability | OPPO 系（本文）/ OPPO family | 其他品牌 / Other brands |
|---|---|---|
| 状态栏胶囊 / status capsule | 流体云 / Fluid Cloud | 小米·红米＝焦点通知；vivo·iQOO＝原子通知；华为·荣耀＝实况窗；三星＝Now Bar。**API 各不相同，没有通用层** |
| 模块管理器 / module manager | KernelSU 系（SukiSU / ReSukiSU / APatch 兼容） | Magisk 系命令相同但路径与 SELinux 策略有别；部分定制 ROM 禁用 `service.d` |
| 自启时机 / autostart timing | 内核 `service.d` 早期执行 | 部分机型有额外的供应商服务覆盖顺序，需实测确认执行点 |

**变通的基本方法 / How to adapt**

不要找「通用教程」——不存在。按这个顺序自己在目标机上摸：

1. **先确认能 root**：机型的内核是否开源、有没有现成的 GKI 或第三方内核。没有就别开始。
2. **再确认胶囊能不能接管**：抓一次系统胶囊的通知结构，看目标 App 能否以第三方身份注册胶囊。接管不了就退回「磁贴 + Web 控制台」，少一个入口不影响主体。
3. **最后确认自启**：`service.d` 不生效就换 `init.d` 等价物，或者用一个前台服务 App 兜底（代价是耗电与保活难度上升）。

**别为了「和本文一样」去折腾。** 磁贴能进控制台、浏览器能开 3080、关掉再开记得住上一次的决策——这三件成立，形态就成立了。胶囊是不是流体云、apk 叫什么名字，都不影响主体。

### 1. 宿主侧两个模块 / Two host-side modules

这一层要两个组件，职责不重叠：

| 组件 / Component | 来源 / Upstream | 职责 / Role |
|---|---|---|
| **Ubuntu Chroot** v4.x | 模块管理器内安装 / module manager | 完整 ARM64 Linux 用户态，启停/备份/开机自启 / full ARM64 userspace, start-stop-backup-autostart |
| **AI Mobile Use**（`agent_mobile_use_0.8.6_fluidcloud`） | 上游 `guzhou079-arch/deepseek-harness-android`（内含 vd_server、GlowService、ToolMain） | Web 控制台服务化 + 磁贴入口 + 状态栏胶囊 + 虚拟屏 / console-as-service, tile entry, status capsule, virtual display |

包名是 `com.agent.mobileuse`，模块文件名是 `agent_mobile_use_0.8.6_fluidcloud`。你在模块管理器里看到的目录名取决于打包者——本机被改成 `harness_fluid_cloud_unified`；看门狗脚本里的 `MODDIR` 要跟着改，否则模板回填会失效。

三条入口 / Three entry points:

- **快捷磁贴 / Quick-setting tile** — 下拉控制中心点一下直接进控制台 / one tap in the control centre opens the console
- **状态栏胶囊 / Status-bar capsule** — 常驻显示服务状态，点开即进；AI 干活时浮出可翻页的回复卡 / persistent status, tap to open; a paged reply card surfaces while the agent works
- **虚拟屏 / Virtual display** — AI 在隔离副屏上操作目标 App，主屏不被占用 / the agent drives target apps on an isolated secondary display; your main screen stays yours

**两者必须一起装、一起开机自启。** chroot 管用户态，安卓壳管入口与拉起时序，谁缺了另一边都是残的。

本机对上游做过改动，`com.agent.mobileuse` 在这里承担的是**交互基础设施**：看门狗、su 桥、Web 窗口、胶囊、虚拟盘归它管，所以「它偶尔抢屏」是设计行为，不是 bug。但反过来说，**不能让 agent 用 adb 或无障碍去抢主屏**——这是两回事。前者是宿主组件自己的动作，后者是 agent 越界。

### 2. chroot 内装 DSH / Installing DSH inside the chroot

chroot 就绪后在内部装 Node.js 22，然后：

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

`--no-open` 不是可选项。手机 chroot 里没有可用的默认浏览器可拉，不加这个参数，启动会卡在「尝试打开浏览器」这一步。

默认只监听 `127.0.0.1`。入口是手机自己的浏览器打开 `http://127.0.0.1:3080`，或者用磁贴/胶囊直接进。

### 3. 两个先装的插件 / Two plugins to install first

控制台里打开插件市场，装这两个：

| 插件 / Plugin | 作用 / Purpose |
|---|---|
| **dsh-local-no-auth** | 本机回环地址免去重复登录 / skip repeated login on loopback only |
| **dsh-mnemon** | 三层记忆托管：运行时注入 → 文档 → 长期库 / three-tier memory: runtime → documents → long-term |

**dsh-local-no-auth 只在监听 `127.0.0.1` 时有意义。** 哪天开了公网监听，第一件事就是把它关掉——否则同网段任何人都能直接调用你的 agent。

第二个比选哪个模型重要得多。它决定的是「今天开的会话，还记不记得上周做过的决定」。这是整套形态里最容易被忽略、也最影响实际体验的一层。

装完重启 `dsh --profile web`。判活方法：新会话的系统提示里应当出现运行时记忆快照段。没有就是掉线了。

### 4. 宿主共存：部署层三项工程决策 / Coexistence tuning

这是整套形态里最先撞到的墙。

原版 Ubuntu Chroot 按「干净安装」设计：一个固定路径、一套通用挂载、一个标准授权方式。这在单机实验里没问题，但在**当主力工作站用**的手机上会撞到两类冲突：

- **模块升级与数据归属**：数据压在模块目录里，模块一升级就被覆盖，备份也拎不出来
- **完整性校验的商品应用**：不少应用把「已知路径 / 已知挂载特征 / 已知授权产物」当作环境基线，一旦发现基线之外的东西，直接拒绝启动

冲突的另一半也不是「应用在找麻烦」——它们只是按自己那套基线判断环境。能改的只有自己这边。

- **Module upgrades vs. data ownership** — data sits inside the module directory and gets overwritten on upgrade; backups cannot be separated out
- **Commodity apps with integrity baselines** — many apps treat "known path / known mount signature / known authorization artifact" as the environment baseline, and refuse to start when the baseline does not match

三项决策，每项都先讲工程理由，再讲怎么做。

#### 4.1 部署路径与模块目录解耦 / Decouple data from the module directory

**理由**：模块目录属于「代码」，`rootfs` 属于「数据」。两者放一起，升级即丢数据，备份必须整包拷贝，多实例更不可能。把它拆开是可维护性的基本要求。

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

**顺带的结果**：迁移之后，运行时数据不再位于「所有人都会装在那里」的默认位置。这不是额外手段，是路径解耦的自然产物——你本来就要挪，副作用是顺带的。

**回滚**：`mv` 回去，改回路径，重启。整个过程无状态，随时可逆。

#### 4.2 授权面收敛 / Narrow the authorization surface

**理由**：宿主层放一个通用 `su` 二进制，等于给全机任意进程开了一个无审计的 root 入口——任何拿到该二进制的 App 都能提权，你事后也查不到是谁提的。换成专用桥接组件后，授权面收敛到单一通道，每次提权可落日志、可限调用方、可随时关闭。这是最小权限原则的标准做法。

设计要点 / Design points:

| 要点 / Point | 做法 / How |
|---|---|
| 单一入口 / single entry | 只有桥接服务能提权，PATH 里不存在通用 `su` / only the bridge elevates; no generic `su` on PATH |
| 调用方可信 / caller trust | 桥接按包名/签名白名单校验调用方 / bridge validates caller by package name + signature |
| 全量审计 / full audit | 每条提权记录时间、调用方、命令、结果 / timestamp, caller, command, result per call |
| 可关闭 / kill switch | 一个开关立刻切断全部提权，不需要卸载 / one switch cuts all elevation, no uninstall needed |
| 能力最小 / least capability | 只暴露需要的动作（执行命令 / 读写文件），不暴露完整 shell / expose only needed actions, not a full shell |

实现上通常是：一个常驻服务持有 root，通过本地 socket 或 HTTP 只监听 `127.0.0.1`，客户端用它替代 `su -c`。桥接服务本身由 §4.3 的服务注册方式常驻。

**注意**：桥接服务的白名单是安全边界，不是便利设置。别为了方便把「任何调用方都放行」打开——那等于把刚收窄的授权面又还回去了。

#### 4.3 服务化自启 / Service-mode autostart

**理由**：靠用户手动点、靠 App 前台保活、靠「定时重启」都不算自启——重启一次就全没了。内核的 service 目录是最早执行且不依赖任何 App 的机制。

```sh
# 脚本放这里，开机由 init 直接执行，不需要任何 App 参与
/data/adb/service.d/<your-name>.sh
chmod 755 /data/adb/service.d/<your-name>.sh
```

三条硬要求 / Three hard requirements:

1. **必须幂等**——先判活再启动。开机时可能已经有一份在跑（用户手动起的、上次没退干净的），无脑再拉一份就是双实例互抢端口。
2. **必须能自己等**——开机瞬间 chroot 还没挂好，脚本要轮询等就绪，不能 `sleep 5` 赌时间。
3. **必须自己写日志并轮转**——无人值守跑一个月，日志能把分区写满。

**服务目录的坑**：`service.d` 只执行**顶层**的 `*.sh`，子目录里的脚本不会被执行。把脚本放在子目录里，看起来整整齐齐，实际一次都没跑过。要么放顶层，要么在顶层留一个转发脚本。

**三项的先后顺序**：先做 4.1（路径），再做 4.3（自启），最后做 4.2（授权）。顺序反了会很痛苦——授权面收窄之后，你会发现自己没有一条可用通道去改前两项。

**后果自负。** 这三项改的是系统启动链路和授权链路，出错的表现是「开不了机」或「什么都起不来」。改之前备份、改之后逐项验证，别三项一起上。

### 5. 守护进程的真实写法 / Writing the watchdog

保活不能靠「定时重启」。本机这套看门狗（`bin/watchdog.sh`，host-side guard）踩过的坑，值得提前知道：

**架构铁律：chroot 内零守护。** 所有自启、保活、判活、挂载修复都只在 Android 侧执行，用 `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s` 进去跑。在 chroot 里挂守护进程，一旦 mount namespace 被卸载，守护跟着一起死，还会把 `/dev` 弄没。

**单实例锁用 `mkdir`，不用 pidfile。** pidfile 跨重启残留、pid 被系统复用后 `kill -0` 成功，于是新实例误判「已在运行」直接退出——全环境无人守护。`mkdir` 的原子性保证同一时刻只有一个进程能建成功。抢占过期的锁时，退出要 `trap` 只删自己的锁，否则旧实例会把新实例的锁删掉，第三个实例又能进来，实测出过三份同时巡检、各拉一份服务。

**判活不要裸跑 `pgrep -f`。** 命令行会匹配到自己的 `pgrep` 进程。读 `/proc/$pid/cmdline` 判断，或用 `[b]in/watchdog.sh` 这种方括号写法避免自匹配。

**挂载修复要遍历多个 namespace。** 用户从终端手动起的 DSH 不在 holder 的 namespace 里，只修 holder 等于没修。对 holder、监听 3080 的 node、所有 `dsh --profile` 进程逐个检查，谁不健康修谁。每条 `mount` 加 `timeout 5`，否则某个 namespace 挂起会把整轮巡检卡死。

**日志自己轮转。** 超过 512 KB 留尾部 500 行。无人值守跑一个月，日志能把分区写满。

#### 免绑定终端：mount namespace 的专职持有者 / The holder: an unbound mount-namespace keeper

「系统杀 chroot」不是玄学，是一条 Linux 规则：**挂载命名空间由进程持有，最后一个引用消失，内核就卸载这套挂载。** 所以 chroot 是从哪个终端启动的、那个终端就是这套挂载的命脉——终端一关（用户退出 adb、终端模拟器被系统回收、SSH 断开），终端进程组连同子进程一起被杀，bind 进来的 `/proc` `/dev` `/sys` 当场全部消失。环境没死，但已经残了：进程还在跑，`/dev/null` 没了，什么都写不进去。

**解法是给挂载 ns 一个不依赖任何终端的专职持有者：**

```sh
# chroot 启动后，在其 mount ns 里放一个永久挂起、脱离会话的进程
setsid /data/adb/ubuntu-chroot/bin/busybox sleep infinity &
echo $! > /data/adb/ubuntu-chroot/holder.pid
```

这一行做到三件事：

1. **`sleep infinity` 永不返回**——进程无限期挂起，挂载 ns 由此获得一个不会自然退出的引用。
2. **`setsid` 脱离控制终端**——它不属于任何终端的进程组。终端关了、被回收了，与它无关。
3. **父进程是 init（ppid=1）**——不在 Android 的应用进程管理范畴。系统清理后台应用时按进程组批量杀，root 的、由 init 收养的 busybox 不在清理路径上。

**本机实测（运行中的 holder）：**

```sh
$ ps -A | grep busybox
 1971 ?    00:00:00 busybox          # ← holder：cmdline = "busybox sleep infinity"，ppid=1

$ cat /proc/1971/cmdline | tr '\0' ' '
/data/adb/ubuntu-chroot/bin/busybox sleep infinity

$ awk '{print "ppid:",$4}' /proc/1971/stat
ppid: 1

# 谁持有 chroot 的挂载？只有它：
$ grep -l "ubuntu-chroot/rootfs" /proc/*/mounts
/proc/1971/mounts
```

**判活要防 pid 复用。** holder 死了、pid 被系统回收给别的进程，如果只看 `holder.pid` 文件里的数字，`kill -0` 照样成功——你以为 holder 活着，实际那是个毫不相干的进程。本机的四项校验，缺一不算：

| # | 校验 / Check | 防什么 / What it prevents |
|---|---|---|
| 1 | `/proc/$pid` 存在 / exists | 进程已死 / process gone |
| 2 | `comm` = `busybox` | pid 已被复用成别的程序 / pid reused by another program |
| 3 | `cmdline` 含 `sleep infinity` | 是 busybox 但不是 holder / busybox, but not the holder |
| 4 | `readlink /proc/$pid/root` = `/` | 在 Android 全局根下，不是 chroot 内的进程 / in the Android root, not inside the chroot |

第四项最容易被忽略：holder 必须站在 **Android 全局 mount ns** 里持着 chroot 的挂载——如果候选 pid 其实是 chroot 内部的进程，`nsenter` 会进错 namespace，后续所有「修复」都打在错误的环境上。

**配套的两条纪律，都是从真实事故里来的：**

1. **守护进程自身也从 Android 全局 ns 起。** 看门狗用 `nsenter -t 1 -m -- setsid sh bin/watchdog.sh` 拉起——如果守护自己跑在 chroot 里，chroot 挂载一掉，守护跟着死，谁来拉起 chroot？
2. **挂载修复「只补不拆」。** 修复脚本绝不 `umount`——一旦进错 namespace，一条 `umount -l /dev` 就能把正常环境（乃至 Android 全局）的挂载换掉，运行中的 java/node 立刻拿不到 `/dev/null`。本机曾因此出现「不是网关不自启就是 DSH 不自启」的怪象，根因是修复打在了旧 chroot 的残留 ns 上。

**验证一条就够：关掉所有终端，chroot 还活着。**

```sh
# 起来后，退出/杀掉所有 adb shell 与终端模拟器
# 再看：
$ ps -A | grep "sleep infinity"     # holder 仍在
$ ss -ltnp | grep 3080              # DSH 仍在监听
```

如果 holder 不在而 3080 还在听——那说明你的 chroot 还挂在某个终端的进程组上，终端一死它就残。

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

不是二选一。手机管在场、判断与确认；**重活派给电脑**——编译、构建、GPU 推理、批量处理，产物拉回手机验证。两台常驻实例互相调用工具，见「分布式 agent 互联」。

**Q: 两台机器之间到底要架什么？/ What has to be strung between two machines?**

一条加密覆盖网络 + 四条通道：任务通道（派活与回传）、MCP 工具桥（能力互调）、SSH（人进得去、控制台互投）、端口转发。再加两条纪律：只绑隧道接口、只连自己的设备。

**Q: 和量产「AI 手机」的区别？/ How is this different from commercial "AI phones"?**

量产机的 AI 是厂商派驻的功能模块：能力边界由 OTA 决定、记忆存厂商云、停服即失忆。这套形态里 AI 是机器的常住操作者：权限是系统级的、记忆是本地可导出的、生死不系于任何单一厂商。

**Q: 能复制吗？/ Can this be replicated?**

可以。上面的「组装流程」就是完整路径：宿主模块层 → chroot → 共存调优 → 虚拟屏 → Web 控制台 → 模型接入。每一步都是公开技术，难点在集成与维护纪律。

---

## 实测证据 / Live evidence

文档全是文字，所以这里放本机此刻的运行读数——不是示意图，是可复现的命令输出。

**采集时间 / Captured**: `2026-12-08T00:32:27+08:00` (Asia/Shanghai)

| 项 / Item | 读数 / Reading | 命令 / Command |
|---|---|---|
| 内核 / Kernel | `6.12.38-android16-5` | `uname -r` |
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

**关于「这是不是真的」/ On whether this is real**

我不打算用截图证明什么——截图可以 P，文字可以编。这套东西的验证方式只有一种：**你在自己的机器上把它跑起来。** 上面那张表唯一的作用是给你一个对照基线：如果一台一加 Ace 6T 上真的跑着这套形态，它的读数应该长这样。

上表是静止的，下一节是动的——**同一台设备，agent 实际操作一遍**。

---

## 一段实测视频 / A recorded run

上表是「静止的证据」，这一节是「动的证据」——同一台设备，同一个 agent，从头到尾跑一遍。

约 **2 分钟**的录屏（[点击观看](docs/video/demo-virtual-display.mp4)），内容两件事：

1. **检测工具下的环境表现** —— 用常见的环境检测工具（含 Momo 一类）跑一遍，看这台设备在它们眼里是什么状态。
2. **agent 在虚拟屏打开一个阅读类 App** —— 全程主屏未被占用，操作发生在副屏。

**它证明了什么 / What it shows**

| 证明了 / Proves | 没证明 / Does not prove |
|---|---|
| 检测工具能跑起来，且设备处于可用状态 | 所有检测项都通过（不同工具、不同版本结论不同） |
| agent 确实能在虚拟屏驱动一个真实 App | 所有 App 都能这样跑（部分应用拒绝在副屏运行） |
| 主屏在整个过程中没有被占用 | 操作快（见下） |

**关于速度，坦诚说 / On speed, honestly**

**打开那个阅读 App 很慢。** 原因不在「AI 想不出来」，而在每一层都要付代价：

| 环节 / Stage | 代价 / Cost |
|---|---|
| 冷启动目标 App | 首次加载要几秒到十几秒，视应用体积而定 |
| 每步截图 | 一块虚拟屏的合成 + 编码传输 |
| 感知 | 控件树 dump 或 OCR，单次几百毫秒 |
| 注入 | 触摸事件 + 等待 UI 稳定 |
| **串起来** | 一次「打开 → 找到入口 → 点进去」可能是十几个来回 |

**所以它适合「我现在不想自己动手」，不适合「三秒内完成」。** 一个熟练的人手动点进去是五秒；agent 要几十秒。省下的不是时间，是你的注意力。

**为什么只有这一段 / Why only one clip**

录一段能证明「链路是通的」的视频，两分钟够；要证明「全链路都稳定」，两分钟远远不够——那需要在几十种 App、几百次操作里都不出问题。**这段视频的定位是「不是纸上谈兵」，不是「请照此验收」。**

**关于这份视频的处理 / What was done to it**

原片 77 MB，直接入库会让每次 clone 都背上它。所以做了两件事：

- **压到 2.5 MB**：源片是 83 fps（录屏按高帧率生成），降到 15 fps 后体积只剩三十分之一，画面文字仍然清晰可读。
- **遮住内核指纹**：片段里出现过内核版本号和内核 commit 号，那是能反查到具体编译产物的指纹，已打码。

**It was recompressed from 77 MB to 2.5 MB, and the kernel identifiers were masked.**

---
## 关于链接与分享 / On links and sharing

这一节回答「为什么链接给得这么克制」。

**给的是仓库主页，不是安装包直链。** 每个模块都指向 GitHub 仓库，读者自己从 Releases 下载。原因有两个：一是直链会随版本失效，二是让人自己走一遍 Releases 页，能顺便看到版本号和更新记录——装模块前看一眼发布日期，比装完再排错划算。

**只链作者本人的仓库。** 所有链接都指向原作者或上游项目的主页，不转存、不镜像、不做「整合包」，也不提供任何形式的再分发。

**本文不含可执行工具。** 仓库里只有文档和截图——命令都在正文里，读者复制到自己的机器上执行。这样每个读者拿到的都是上游作者发布的最新版本，而不是我某天打包的一份快照。

**安装前请自行确认：**

- 仓库的许可证是否允许你以这种方式使用
- 最近一次提交的时间（超过一年没动的项目，先在备用机上验证）
- 模块的安装脚本做了什么（`cat` 一遍 `customize.sh` / `service.sh`，两分钟的事）

- whether the repository's license permits the use you have in mind
- the date of the last commit (untouched for a year? verify on the spare first)
- what the install script actually does (`cat customize.sh` / `service.sh` — takes two minutes)

**最后一句：这套流程里没有一步是必须照抄的。** 模块可以换、端口可以换、自启方式可以换。真正需要保住的只有三件事：chroot 跑得动、3080 在回环上监听、关掉再开还认得你今天做过什么。其余的细节，换成更适合你设备的做法，反而更稳。

---
## 交流 / Contact

**优先用 Issues。** 提问、报错、改进建议都提到 [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues)——公开可检索，别人遇到同样问题时能搜到答案，你也不用重复回答。

即时沟通 / Direct contact:

| 渠道 / Channel | 值 / Value |
|---|---|
| QQ 群 / QQ group | `1080174640` |

进群请直接说明问题，别只发「在吗」。群里只聊这套形态本身，广告和拉人一律清退。

**范围 / Scope**：只讨论这套形态本身的技术问题——模块选择、chroot 挂载、看门狗写法、DSH 配置、跨品牌适配。

**不做的事 / Not offered**：不代做、不接定制、不出售成品设备、不提供账号或订阅。要装什么、买什么、用什么账号，自己去官方渠道办。

**一句忠告 / One warning**：搭建阶段别在主用机上做，做完验收再换上。这套形态的终点就是一台可日用的主力机，但**「能用」是调出来的，不是装出来的**——中间任何一步出了问题，代价都是你手上唯一那台设备里的东西。先在备用机上把验收清单走完，再谈替换。

---

## License

CC BY-NC-SA 4.0（文档 / documentation）

全文见 [LICENSE](LICENSE)。

