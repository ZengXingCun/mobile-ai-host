# Mobile AI Host

**I turned a OnePlus into an AI-capable Linux workstation — and now it is the only phone I carry.**

> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

[简体中文](README.md) | **English** | [日本語](README.ja.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

This repository documents the architecture and criteria of this self-built setup, with **two cores**: one phone turned into a complete AI host, and **a distributed interlink between resident instances** (remote compute, gateway interlink, MCP, and mutual repair). Documentation only, no executable tools.

---

## Contents

Organised as **what it is → what you do with it → how to build it → reference**. **The first two parts alone explain the idea.**

### I · What it is

| # | Section | In one line |
|---|---|---|
| 1 | [What makes a phone a *real* AI phone](#what-makes-a-phone-a-real-ai-phone) | four verifiable criteria |
| 2 | [Architecture](#architecture) | every component in one diagram |
| 3 | [Key design decisions](#key-design-decisions) | why these choices |
| 4 | [What this form factor can do](#what-this-form-factor-can-do) | capability list |

### II · What you do with it

| # | Section | In one line |
|---|---|---|
| 5 | [The virtual display: you watch, it works](#the-virtual-display-you-watch-videos-it-orders-food) | you watch, it works |
| 6 | [The virtual display as a debug sandbox](#the-virtual-display-as-a-debug-sandbox) | hooks and capture off-screen |
| 7 | [Remote control](#remote-control-the-phone-as-a-pocket-ops-terminal) | router, server, NAS |
| 8 | [Cooperating with a desktop agent](#cooperating-with-a-desktop-agent) | work from bed |
| 9 | [Multi-device harness cooperation](#multi-device-harness-cooperation-dispatching-work-to-each-other) | dispatch without a LAN |
| 10 | [Distributed agent interlink: remote compute, four channels and an MCP bridge](#distributed-agent-interlink-remote-compute-four-channels-and-an-mcp-bridge) | both directions between two resident instances |

### III · How to build it

| # | Section | In one line |
|---|---|---|
| 11 | [Host coexistence design](#host-coexistence-design) | making it a daily phone |
| 12 | [Measured power profile](#measured-power-profile) | current by scenario |
| 13 | [The costs (honest)](#the-costs-honest) | the honest side |
| 14 | [Build walkthrough](#build-walkthrough) | eight-step skeleton |
| 15 | [Full deployment walkthrough](#full-deployment-walkthrough) | zero-to-one with verification |
| 16 | [Build notes](#build-notes) | where each step breaks |

### IV · Reference

| # | Section | In one line |
|---|---|---|
| 17 | [FAQ](#faq) | four questions |
| 18 | [Live evidence](#live-evidence) | live readings |
| 19 | [A recorded run](#a-recorded-run) | moving evidence: a checker and a real app |
| 20 | [On links and sharing](#on-links-and-sharing) | why links are sparse |
| 21 | [Contact](#contact) | Issues first |

---

## What makes a phone a *real* AI phone?

Ignore the marketing labels. Four verifiable criteria:

| # | Criterion | Meaning |
|---|---|---|
| 1 | **System-level agency** | The AI acts through a root shell — files, processes, services — not by simulating taps on a UI |
| 2 | **Exportable persistent memory** | Memory lives on local disk and can be packaged and moved, not locked inside a vendor cloud |
| 3 | **Self-repair** | The AI can diagnose and fix faults in its own runtime: dependencies, patches, service restarts |
| 4 | **Vendor independence** | The stack outlives any single vendor; hardware can be swapped and the whole thing moves with you |

The phone documented here passes all four.

---

## Architecture

Two diagrams, read in order: **what is inside one phone, then how several machines connect.**

### Diagram 1 · one phone

```
                          You                           
          main screen · tile · status capsule           
                           │                            
                           ▼                            
┌──────────────────────────────────────────────────────┐
│  Android (rooted)                                    │
│                                                      │
│  Virtual display  ← agent drives apps here           │
│  Tile / capsule  ← entry to the console              │
│  service.d + watchdog  ← keeps chroot alive          │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │  Ubuntu chroot (ARM64)                         │  │
│  │                                                │  │
│  │    Perception                                  │  │
│  │     UI tree → OCR → vision model               │  │
│  │                                                │  │
│  │    DSH Web :3080                               │  │
│  │     ├── Memory     runtime / docs / long-term  │  │
│  │     ├── Toolchain  Ghidra·jadx·frida           │  │
│  │     └── Model gateway :<gw-a> :<gw-b>          │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**This answers "what can one phone do".** Three stages: host provides privilege, chroot provides a full Linux, DSH works inside it. The virtual display keeps your main screen yours.

### Diagram 2 · several machines

```
                  Phone                   
        ┌────────────────────────────────┐
        │ DSH      :3080                 │
        │ Model gateway :<gw-a> :<gw-b>  │
        └────────────┬───────────────────┘
                     │
             EasyTier overlay             
             10.<a>.<b>.0/24              
      either side can call the other      
                     │
   ┌─────────┬─────────┬──────────┬──────┐
   │         │         │          │      │
     Router    Server   Desktop DSH  NAS
    :gateway             :gateway untested
        (more nodes can be added)         
```

**This answers "how these machines cooperate".** Three points:

1. **Drawn from the phone's viewpoint; the real topology is a mesh.** Any two nodes reach each other directly — the star is only for readability.
2. **Bidirectional.** The phone can call the router, the server, the desktop; the desktop can call the phone's gateway. Direction depends on the moment, not on a host/client split.
3. **Models take a different path.** Devices talk over the overlay; model requests go to public APIs.

> **`:<gw-a>`, `:<gw-b>` and `10.<a>.<b>` in the diagram are placeholders.** Ports and subnets are yours to choose in config — anything works as long as both ends agree. They are masked here because real ports and subnets are environment fingerprints: they add no reference value to the reader, and can be matched against.

### Diagram 3 · four channels between two resident instances

```
C · phone (resident, with you)
├─ tools   local actions · virtual display · capture
├─ models  gateway :<gw-a> :<gw-b>
└─ memory  runtime / documents / long-term store
        │
        │  1  overlay (encrypted · NAT traversal · fixed address)
        │  2  SSH + port forwards (a human back door, consoles)
        │  3  task channel (token · thread reuse · results)
        │  4  MCP bridge (capability as tools · artefacts over HTTP)
        │
        │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
        │
W · desktop (resident, compute)
├─ tools   builds · GPU · large files · transcoding
├─ models  local model (optional)
└─ memory  three tiers (independent of C)
```

**This diagram answers "what is actually between the two boxes".** **C = the phone-side resident instance, W = the desktop-side one**; 1–4 are four capabilities on one link, not four competing designs — the details are in the "Distributed agent interlink" section.

**"Local model (optional)" on the W side means the desktop can run a model service of its own (port notation depends on your setup); the two gateways on the C side keep the earlier notation.** Both sides may host one — which is exactly what "use whichever quota fits" means.

### Joining the three

| You want | Which diagram | Components |
|---|---|---|
| **Phone works alone** (order food, run scripts) | Diagram 1 | virtual display + DSH + perception |
| **Phone drives another machine** (ops, dispatch) | Diagram 2, outbound | EasyTier + SSH / agent protocol |
| **Another machine uses the phone's model quota** | Diagram 2, inbound | EasyTier + gateway :<gw-a> / :<gw-b> |
| **Phone and desktop on one long job** | both | Diagram 1 for judgment, Diagram 2 for compute |
| **Two resident instances calling each other's tools** | Diagram 3 | overlay + SSH + task channel + MCP bridge |

### Layer responsibilities

| Layer | Components | What it does |
|---|---|---|
| Access | main screen, quick-settings tile, status capsule | what you see and enter through |
| Host | rooted Android, kernel root, virtual display | shell, syscalls, isolated secondary display |
| OS | Ubuntu chroot (real chroot, not proot) | full Linux userspace |
| Agent | agent runtime, tool protocol, perception stack | plan, execute, verify, see the UI |
| Memory | 3 tiers: runtime injection → documents → long-term | cross-session continuity |
| Network | **EasyTier overlay** | pull your scattered devices into one fixed subnet |
| Remote | router, server, desktop DSH, NAS | managed, invoked, cooperated with |
| Models | local aggregation gateway, multi-source | model freedom, swappable |

**Note where the network layer sits.** It is not a layer inside the phone — it is **the arm the phone extends outward**. Without it this is a very capable single machine; with it, it is a control plane.

---

## Key design decisions

### Why an overlay, not port forwarding

Classic remote management opens ports on the router and funnels public traffic inward. On home broadband that has three hard problems: **no stable public address**, **carrier-grade address translation**, and **every open port is one more exposed surface**.

An overlay removes all three at once: every device gets a **permanent virtual address**, no public port is needed, peers punch through directly and fall back to a relay only when they cannot. The cost is one more piece of software and one more config; what you buy is "the address is always the same, wherever the device happens to be".

### Why one phone can be both terminal and controller

Because the split follows **latency requirements**, not raw compute. Judgments in your hand are second-scale (pay or not, is this result right); heavy work is minute-to-hour scale (compile, classify, scan). The former must be with you; the latter can go to any machine on the network.

Which is why "you" sit where they do in the diagram: **judgment stays with the human; execution goes down the chain**.

### Why a real chroot, not proot?

- **Performance.** proot intercepts through ptrace, adding 5–10× overhead on I/O and process creation. A real chroot makes direct syscalls.
- **The full toolchain runs.** JVM (Ghidra), Node.js 22, Gradle, Rust targets — under proot these either refuse to start or run too slowly to be usable.

### Why tiered memory?

1. **Runtime tier** — compact facts injected every turn (10 KB cap), keeping hot context fresh
2. **Document tier** — full-length designs and research, retrieved on demand
3. **Long-term tier** — evidence and history, semantic recall

### Self-repair example

The model gateway started dropping streams. The AI traced the root cause: an upstream SSE error code was not mapped to the "soft rate limit" category, so the retry logic never rotated data sources. It located the source line, wrote a patch, rebuilt, and verified. No human in the loop.

---

## What this form factor can do

- **Full reverse-engineering loop closed on-device** — unpack → decompile → patch → re-sign → verify
- **Service orchestration and keep-alive** — multi-process supervision, boot autostart, crash recovery
- **Cross-session working memory** — today's session remembers last week's decisions and the lessons behind them
- **Parallel operation on a virtual display** — you scroll videos or play a game on the main screen while the agent orders food on the secondary one; the two never interfere (detailed in the next section)
- **A virtual display as a debug sandbox** — hooks, traffic capture and analysis run on the secondary screen while the main one stays yours; a crash does not disturb what you were doing
- **Multi-device harness dispatch** — several machines each run an agent; a job is handed over and the result comes back, **without requiring the same LAN**
- **Remote compute** — builds the phone cannot hold go to the desktop, and the artefacts come back for verification: the phone judges, the desktop produces
- **Distributed agent interlink and MCP** — two resident instances call each other's tools (GPU, builds, captures), and a broken link comes back by itself

---

## The virtual display: you watch videos, it orders food

This is the most misunderstood and most valuable capability here. **It is not "the agent takes over your screen to work for you" — it is "a second operator on a second screen".**

### Why two screens do not interfere

A virtual display on Android is an **independent Display instance** with its own composition and its own touch injection channel. Two things matter:

| Stage | Main display | Virtual display |
|---|---|---|
| Composition | SurfaceFlinger output to the panel | separate displayId, composed into a buffer, never shown on glass |
| Touch injection | `input -d 0` | `input -d <displayId>` — events go to that display only |
| App awareness | normal | the app knows it is on another display; it cannot see the main one |

So while you scroll videos or play a game on the main screen, the agent taps on the secondary one — and **those touch events never enter the main display's input queue**. The app in the foreground does not even know something else is being tapped.

```sh
# list the current displays and their displayIds
dumpsys display | grep -E "mDisplayId|DisplayDeviceInfo" | head
```

### Perception: four tiers, cheap to expensive

The agent does not look at pixels first. It walks four tiers and **never spends more than the tier requires**:

| Tier | Method | Size | Coverage |
|---|---|---|---|
| 1 | **UI tree** — `dump_ui` returns text / resource-id / content-desc / bounds, matched by rules | 0 | standard widgets; fastest and most precise |
| 2 | **OCR** — rapidocr (ONNX build of PaddleOCR), strong on full Chinese lines | ~3.5 MB | custom-drawn UIs, text inside images |
| 3 | **Icon detection** — OmniParser int8, bounding boxes only, no semantics | on demand | text-free icon buttons |
| 4 | **Semantic grounding** — Florence-2 int8 | ~262 MB | last resort when 1–3 cannot decide |

**Tiers 1–3 together are about 3.5 MB and cover over 90% of UI interactions.** Tier 4 is not loaded by default; when it is, it is loaded for a single task and unloaded immediately after.

That is why this runs on a phone at all: **most of the time it is not running a model, just reading the UI tree.**

### Model lifecycle: why nothing stays resident

The previous paragraph says tier 4 is not loaded by default. **That single fact is why this works on a phone at all** — it deserves its own explanation.

#### Four gates before loading

A model is not something you just "switch on". Four checks run in order before every load; any failure returns `model_unavailable` and **falls back to rule/OCR**, without blocking the task:

| Gate | Check | On failure |
|---|---|---|
| 1 | manifest hash | refuse; report corruption |
| 2 | shared libs resolve | refuse; report missing deps |
| 3 | free memory ≥ 1800 MB | refuse; avoid tripping the system OOM killer |
| 4 | model dir read-only | refuse; prevent runtime modification |

The third gate is the important one: **insufficient memory means refuse, not load-and-get-killed.** The latter kills random processes on your main screen; the former is just a degraded return.

#### Six unload steps, none skippable

Every vision call ends the same way — success, failure, abort or timeout:

1. release weight mappings (`munmap` / backend release)
2. clear the KV cache
3. destroy inference process/thread group (`SIGTERM` → 3 s → `SIGKILL`)
4. close GPU / OpenCL / NPU / HTP handles
5. `malloc_trim(0)` to hand the heap back
6. compare free memory from `/proc/meminfo` before and after

**Why all six.** Kill the process and GPU/OpenCL handles may persist; unmap the weights and threads still live; skip the KV cache and the next load starts dirty. **Skip any step and the symptom is "unloaded but memory never came back"** — fatal on a phone with 12–16 GB, not 64.

#### How leaks are detected and contained

| Criterion | Threshold | Action |
|---|---|---|
| delta after unload | ≤ 8% (≈110 MB) | normal |
| exceeded | > 8% | flag `backend_leak`, write audit log |
| consecutive | 3 times | backend disabled until fixed manually |

**Three strikes and the backend is cut off** — not "try once more". The state goes to `state/audit/backend_disabled.json`; from then on `load` returns `model_unavailable` until you delete that file by hand. A leaking backend that keeps getting called will eventually eat all available memory, and what breaks then is not the agent but everything else you were using.

#### The 30-second backstop is not the system watchdog

If an unload is missed, the skill itself starts a Python child process that **force-unloads after 30 seconds idle**:

```bash
$SK/scripts/runner.py watchdog --idle-timeout 30   # started by load, exits after unload
```

It does not rely on the system low-memory killer (LMK), and does not expect the user to clear background apps: **returning memory when idle is part of the contract, not an optimization.**

**The name must not be confused — otherwise you will debug the wrong thing:**

| Component | What | Scope |
|---|---|---|
| **idle-reaper** (this project) | Python child process spawned by the skill; PID in `state/lock/watchdog.pid` | unload the model when idle |
| **`bin/watchdog.sh`** (module) | system watchdog in the Android module | chroot autostart |

They **never call or modify each other**. The skill does not touch the system watchdog, and the system watchdog does not know the skill exists. Conflating them sends you to the wrong log when debugging memory.

#### It still works with no model at all

The most overlooked property: **model absent, not loaded, or failed to load — the skill still works fully.** It falls back to rules and OCR, the task completes, only exotic icon buttons may be missed.

So installing a model is an **enhancement, not a prerequisite**. That explains the earlier "90% covered by tiers 1–3": is the remaining 10% worth 262 MB? For most people, no — which is what the default configuration reflects.

### One food order, step by step

```
You say: "order the usual braised chicken rice"
  ↓
① launch the delivery app on the virtual display (not the main one)
   am start --display <id> ...
  ↓
② screenshot (screencap -d <id>), longest edge scaled to ≤1280
   original 1264×2800 → 577×1280, scale ≈ 2.19
  ↓
③ perceive: dump_ui looks for the search box → hit, use it directly
  ↓
④ inject: input -d <id> tap <x*scale> <y*scale>
  ↓
⑤ type the dish name → pick the first result → add to cart → checkout
  ↓
⑥ stop at the payment page and send you the screenshot
```

**Keep the irreversible step human.** The agent should not press "pay". It parks the UI there, you switch over, look, and tap it yourself.

### Performance and cost (honest)

| Item | Measured | Note |
|---|---|---|
| Per action | 0.5–3 s | screenshot + recognise + inject; fastest when the UI tree hits, slowest with a model |
| Extra power | clearly higher | two displays composing at once roughly doubles GPU load |
| Memory | ~3.5 MB resident; +262 MB peak with tier 4 | unload must return within 8% or it logs a leak; three in a row disables the backend |
| Heat | noticeable after ten-plus minutes | the physical cost of dual composition, not a software defect |

**It is not fast.** A full order takes thirty seconds to a minute and a half depending on page complexity and image loading. This suits "I am busy, handle it" — not "get it within three seconds".

### What not to use it for

- **Scenarios that race on seconds** (timed sales, ticket releases) — unfair to the platform, and not something automation should be doing anyway
- **Millisecond-response gameplay** — same
- **Payments, transfers, password changes** — irreversible actions do not belong to automation
- **Strictly risk-controlled finance UIs** — some apps refuse to run on a secondary display at all

### Boundary: it never peeks at your main screen

Two hard rules are baked into the implementation:

1. **`target_display` is injected by the caller and only read by the skill** — no target, no action, no guessing.
2. **No persistent accessibility service.** The UI tree is dumped once per step and released. Nothing sits in the background watching every screen you visit.

Together that means: **it sees only the screen and app you explicitly point it at.** Chat, banking and photos on the main display are simply not in its viewfinder.

---
#### The trap: a launch can silently fall back to the main screen

This is a real incident on this device, where the target app **actually appeared on the user's phone**. It deserves its own section.

**The symptom**: `am start --display <id>` does not fail when the id is stale. No error code, no warning — **it launches the activity on the main display instead.** You think it is running off-screen; it has already appeared in front of the user.

**Why it is dangerous**: this command usually runs unattended. The user may be in a meeting, paying, or gaming — and the screen gets taken over by an app.

**The only reliable approach** is to verify both before and after, treating "the command returned" and "it is actually on the target display" as two different facts:

```sh
# 1) before: confirm the target display exists and is not 0 (main)
dumpsys SurfaceFlinger --display-id | grep -E "Display [0-9]+"
#    the id must exist and be >= 1

# 2) launch
am start --display <id> -n <pkg>/.<Activity>

# 3) after: check both sources
dumpsys activity activities | grep -A3 "Display #<id>"
#    the target display's top activity must be the target package
dumpsys activity activities | grep -A3 "Display #0"
#    the MAIN display's top must NOT be the target package

# 4) if the package landed on display 0:
am force-stop <pkg>        # take it back immediately
```

**Four checks; missing any one means it is not a success:**

| # | Check | What failure means |
|---|---|---|
| 1 | display id exists and ≥1 | stale id — `am start` falls back to the main screen |
| 2 | target display top == target package | did not start, or started elsewhere |
| 3 | main display top ≠ target package | **leaked in front of the user** — force-stop now |
| 4 | target process alive | started, then crashed |

**So do not put `am start --display` straight into a script.** This setup wraps it in a launcher that runs all four checks and rolls back on any failure. Typing the command by hand keeps you alert; once it is in a script, nobody reads the output anymore.


## The virtual display as a debug sandbox

Ordering food is the entry-level example. The real value is this: **debugging an app and using the phone become two separate activities.**

**The boundary comes first: everything in this chapter happens on devices and apps you own or are explicitly authorised to test — your own builds, your own accounts.**

### Why the virtual display is the right place

Ordinary debugging is not hard technically — the problem is **mutual interruption**: watch the target app and you cannot do anything else; the app crashes and your screen flickers; a call arrives mid-hook and the session dies.

Move it to a virtual display and all of it goes away:

| Conflict | Debugging on main | On virtual display |
|---|---|---|
| Screen occupancy | the target app fills the screen | output goes to the secondary display; main stays free |
| Crash impact | main screen flashes, back to launcher | secondary rebuilds; the main one never notices |
| Your input | cannot touch anything without interfering | scroll videos, play, reply to messages |
| Touch injection | competes with your input queue | `-d <id>` separate channel, no competition |

**Same reason as the food-ordering section**: a virtual display is an independent Display; input events carry a displayId and travel two queues that never intersect.

### The hook chain

Frida attaches to a **process**, not a screen — so the two are naturally decoupled: the process runs on the virtual display, the hook is driven from wherever you are.

```sh
# ① start frida-server on the device (version must match the client or attach fails)
su -c '/data/local/tmp/frida-server -l 127.0.0.1:27042 &'

# ② check versions; align them before going further
frida --version
su -c '/data/local/tmp/frida-server --version'
```

**These tools are usually not pre-installed — check before you script anything:**

```sh
command -v frida tshark mitmproxy tcpdump    # install or push whatever is missing
```

- both `frida` and `frida-server` are required, and **the versions must match** (measured here: 17.24.2 / android-arm64)
- `tshark`: `apt install -y tshark` in the chroot
- `tcpdump`: normally absent on Android; push an aarch64 static binary to `/data/local/tmp` and `chmod 755`
- `mitmproxy`: `pipx install mitmproxy` or `apt install mitmproxy` in the chroot

```sh
# ③ launch the target app on the virtual display (not the main one)
am start --display <displayId> -n com.target.app/.MainActivity

# ④ once the UI is up, attach by process name
frida -U -n com.target.app -l /root/hooks/trace.js
```

**Why attach, not spawn.** `frida -f` spawns the process on the default display, putting you right back on the main screen. Start it with `am start --display` first, then attach by name — that keeps display ownership under control.

**The early-hook window.** With attach there is a gap between process start and your script loading; the earliest init (packers, certificate checks, risk SDKs) may already be done. Catching those requires spawn — which means accepting the main display, or redirecting the default display by other means.

### The capture chain

Two paths; pick by whether you need to watch traffic live:

**Path A · offline pcap analysis** — least invasive; the app's proxy settings are untouched.

```sh
# tcpdump is normally absent on Android; push a static aarch64 build
adb push tcpdump-arm64 /data/local/tmp/tcpdump
adb shell su -c 'chmod 755 /data/local/tmp/tcpdump'

# capture on the device (root required)
su -c '/data/local/tmp/tcpdump -i any -n -s 0 -w /data/local/tmp/cap.pcap'

# analyse inside the chroot; nothing leaves the phone
apt install -y tshark
tshark -r /data/local/tmp/cap.pcap -Y "http.request" -T fields \
  -e http.host -e http.request.uri | head -50
```

The pcap lands in `/data/local/tmp`, readable directly from the chroot — no `adb pull` round trip.

**Path B · a proxy inside the chroot for live plaintext**

The chroot **shares the network namespace with Android**, so a proxy listening on 8080 inside the chroot is directly reachable from apps on the device at `127.0.0.1:8080` — no port forwarding.

```sh
# inside the chroot
mitmproxy -p 8080 --set confdir=/root/.mitmproxy
```

Then two things: install the CA into the system trust store (Android 7+ ignores user CAs; put it in `/system/etc/security/cacerts` as `<hash>.0`, preferably via a module rather than remounting `/system`), and handle certificate pinning — most real apps pin, so a proxy produces a certificate error by design, not by misconfiguration.

### Running all three at once

| Resource | Extra | Note |
|---|---|---|
| CPU | significant | the game already uses several cores; hooks and decryption stack on top |
| Memory | hundreds of MB | game + target app + frida-server + analysis tools |
| Heat | warms quickly | three loads at once; thermals are the hard limit |
| Battery | drains fast | plug in for this usage |

**You can do it all at once; you should not do it for hours.** The real pattern: park the target app on the virtual display (it is static, just memory), do your own thing on the main screen, switch over when you want to read hook output.

### How far the agent can automate this

| Can | Cannot |
|---|---|
| launch the target app on a given display | decide whether a given check should be patched |
| start/stop frida-server on demand, verify versions | restore analyzable code when a packer is still in place (separate problem) |
| load preset scripts, collect output, assemble a report | invent a new approach when the first one fails |
| capture, filter, list suspicious hosts | judge which host "should not be talking" |
| relaunch after a crash, rerun the same script set | guarantee reproducibility (timing-dependent issues never do) |

**The boundary is judgment, not operation.** Operations automate fine; judgment does not — it does not know what you are actually looking for.

### One hard rule

**You specify `target_display`.** The agent does not guess which screen is the target, and does not read any UI you have not pointed it at. This is enforced in the implementation, not suggested.

---
## Remote control: the phone as a pocket ops terminal

Everything so far has been about what happens on the phone. This section steps outward: **the phone is no longer just a terminal — it is the entry point to every machine you run yourself.**

### Why you need a network layer first

Managing your own router, server or NAS remotely runs into one reality: **they are not on the same network.** Home broadband rarely has a stable public address, carriers often nest address translation, and the phone hops between cellular and other people's Wi-Fi all day.

The traditional answer is port forwarding on the router — but with no stable address, forward to what? What you need is an **overlay network**: pull devices scattered across different networks into one virtual subnet, each with a fixed address that does not change.

### EasyTier: decentralised overlay

This setup uses [EasyTier](https://github.com/EasyTier/EasyTier) (Rust, **LGPL-3.0**, 15k+ stars, actively maintained). Three reasons: **no central node** — peers punch through directly and fall back to a relay only when they cannot; **a single binary** — `easytier-core` is one file, easy to drop into a phone chroot; **cross-platform** — routers, servers, desktops and phones all speak the same protocol.

**License note**: LGPL-3.0 lets you use and modify freely, but if you **redistribute** a modified build you must provide the corresponding source under LGPL. Personal use is unaffected; read the terms before shipping it to others.

Measured state on this device (virtual addresses masked to the subnet):

```sh
easytier-cli node
```

| Item | Reading |
|---|---|
| virtual IP | `10.<a>.<b>.x/24` (default subnet) |
| hostname | `Chroot` |
| peers | 8+ |
| listeners | `tcp/udp 11010`, `wg 11011` |
| NAT type | `PortRestricted` |

**This device is simultaneously a client and a relay candidate.** Every node listens on the same ports; whoever connects first forwards for the rest. There is no server/client role split, only topological distance.

The config lives at `/etc/easytier/config.toml` and is deliberately plain:

```toml
instance_name = "<node-name>"
hostname      = "<node-name>"
dhcp = false                     # fixed virtual address, not DHCP

[[peer]]
uri = "tcp://<other-node>:11010"   # at least one known peer; the rest are discovered
```

**Why disable DHCP.** You want an address that never changes, so it can live in `~/.ssh/config`. DHCP-assigned addresses move, and every move means editing config.

### Where the key lives, how it is used

The overlay only solves reachability, not authorisation. Entry is via SSH keys:

```sh
# private key inside the chroot, mode must be 600 or ssh refuses to use it
chmod 600 ~/.ssh/id_ed25519

# connect by alias, never put the address on the command line
ssh <router-alias>
ssh <server-alias>
```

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

**Three hard rules**

1. **The private key never leaves the phone.** It sits in the chroot's `~/.ssh/` at mode 600 — not copied, not mailed to yourself, not in any sync folder.
2. **Aliases, not addresses.** Moving a device or a subnet is a one-line change in `~/.ssh/config`; scripts and agent skills stay untouched.
3. **Add `from=` where you can.** Restrict the source address in `authorized_keys` so a lost key is not immediately usable from anywhere.

### What it is actually used for (redacted)

Each of these is a real use on this device, with addresses and identifiers masked:

| Scenario | What |
|---|---|
| **Router config** | change forwards, inspect connection state, restart a service — no trip home, no vendor cloud |
| **Server ops** | check liveness, pull logs, restart a process, install a package |
| **Self-hosted services** | gateways, panels, scheduled jobs — all on this mesh, reachable from the phone |
| **Cross-device files** | `scp` / `rsync` between two virtual addresses, no third party in the path |
| **CI or backups** | push artefacts from the phone to the server on a timer, or the reverse |

**Why this matters for the form factor.** The agent no longer operates just this phone — it can SSH to the router to change config, to the server to restart a service. **The phone turns from a terminal into a control plane**, and what you carry is one pocket-sized device.

### Home NAS

**This one is not tested here.** It appears because it is the natural extension of the same method, not because it has been verified.

Following the method above, the path should be: install the EasyTier client on the NAS, join the same mesh, get a fixed virtual address, reach it by `ssh` or a web panel. The hard part is not the overlay but **the NAS permission model**: most consumer NAS SSH is disabled by default, and when enabled it is usually limited to the admin account — which is rarely the right account to hand to automation.

If you try it: **validate on a spare device or VM before touching the production NAS**, and **do not give the agent the admin account** — create a separate one with read-only or directory-scoped access.


> **The same road carries task dispatch, not just ops.** The next section covers agents handing work to each other — across LAN boundaries as well.
### EasyTier on boot: what actually has to happen

The failure mode that bites is not "cannot connect" — it is "it did not come up after reboot, and you noticed three days later". This is the actual arrangement here.

#### Who starts it

**The chroot-side service list — not systemd, not the host-side watchdog.** Every service inside the chroot (EasyTier, DSH, gateways…) is handled by one list:

```sh
# the corresponding entry in /root/chroot-startup.sh (structure, not verbatim)
pidof easytier-core >/dev/null 2>&1 \
  || ip -4 addr show tun0 2>/dev/null | grep -q "<virtual-ip>"
```

Liveness uses **two signals**: the process exists, or the TUN interface carries the expected address. Process-only checks get fooled by "process alive, tunnel dead".

#### Two things before starting

```sh
# 1) TUN device permissions — without them easytier fails with an unclear error
chmod 666 /dev/tun /dev/net/tun 2>/dev/null

# 2) add a policy route (critical, see below)
ip rule add to <virtual-subnet> lookup main pref 1000 2>/dev/null
```

**The second one is the most overlooked.** Android's network daemon applies a default route to the virtual subnet, so packets addressed to a virtual IP leave through the Wi-Fi gateway — the symptom is **tunnel up, every peer unreachable**.

The rule does not survive a reboot, so it is re-added on every start. The guard makes it idempotent:

```sh
ip rule show | grep -q "to <virtual-subnet> lookup main" || ip rule add ...
```

#### Log cap

The client logs by default; unattended for months it can fill the partition:

```sh
easytier-core -c <config> \
  --console-log-level off \
  --file-log-level info \
  --file-log-dir <logdir> \
  --file-log-size 5 \
  --file-log-count 1
```

Result: one live log (≤5 MB) plus one rotated file (≤5 MB) — a hard 10 MB ceiling.

**Three measured traps**

| Trap | Symptom | Fix |
|---|---|---|
| Same-named TOML field in the config file | silently ignored | **CLI flags only** for these |
| `file-log-count = 0` | looks like "keep nothing", actually "no rotation" | use `1` |
| `( nohup ... & )` without stdin redirect | the list hangs or times out | must be `< /dev/null` |

The third is the nastiest: when the list is fed to `sh -s`, the backgrounded child inherits the pipe's read end, so the outer command never sees EOF. It looks like "autostart did not run"; it actually hung halfway.

#### A single switch, no uninstall

```sh
touch ~/.easytier_autostart.off    # disable autostart
rm ~/.easytier_autostart.off       # restore
```

A file switch beats commenting out a line: while debugging you do not have to remember to revert it.

### Boundaries

- **Your own devices only.** This mesh should contain your router, your server. Do not add other people's machines, and do not bridge networks you do not own.
- **A leaked key is an open door.** Rotate periodically; prune stale entries from `authorized_keys`.
- **An overlay is not security.** It solves reachability; SSH solves authentication; neither fixes "this box has unpatched holes". Keep patching.
- **Do not expose the management plane publicly.** The whole point here is that **you do not need to open any public port.**

---

### Mutual invocation: anyone's gateway, from anywhere

The previous sections were all about the phone calling others. The reverse holds too, and that is the real value of an overlay: **every node is both caller and callee.**

#### Three directions

| Direction | Typical use |
|---|---|
| **Phone → desktop / server** | SSH ops, dispatch long jobs, collect results |
| **Desktop → phone's gateway** | write code at your desk, route the model through the phone's aggregation gateway (accounts already set up there) |
| **Phone / desktop → gateway on the router** | the router is always on; hosting the gateway there saves power, and you can still use home quota when away |

#### Why this matters

**A gateway abstracts "whose account quota", not "which machine".** The accounts you set up on the phone are usable from the desktop the moment the gateway is reachable on the mesh — no second login, no second set of credentials to maintain.

And the reverse: a gateway on the router runs 24/7 at low power, which makes it a sensible "shared ledger for the household"; the phone connects to it from anywhere.

#### Measured ports and auth on this device

```
LISTEN  127.0.0.1:3080   ← DSH console, loopback only
LISTEN  0.0.0.0:<gw-b>   ← gateway A, all IPv4 interfaces
LISTEN  *:<gw-a>         ← gateway B, all interfaces (incl. IPv6)
```

```sh
# no key and a wrong key are both rejected
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:<gw-a>/v1/models
# → 401
```

**Three things to keep straight**

1. **The console (3080) on loopback only — correct.** It can drive the entire agent; it has no business being on the mesh.
2. **The gateways (<gw-a> / <gw-b>) on all interfaces — intentional.** Being called by other devices is their purpose.
3. **But "all interfaces" also means any network that can reach the machine can try.** So authentication is not optional.

#### Four things required for cross-device calls

| # | What | Why |
|---|---|---|
| 1 | **Enable API key checks** (turn off "no-key mode") | all-interface listening + no auth = anyone spends your quota |
| 2 | **Confirm it is not reachable from the public internet** | nothing outside the virtual subnet should reach it |
| 3 | **Clients use the virtual address**, e.g. `http://10.<a>.<b>.<n>:<gw-a>/v1` | fixed address, no config change when the network moves |
| 4 | **One key per caller** | attribution when something goes wrong, and per-caller revocation |

#### A concrete division of labour

```
gateway on the router (always on, low power)
   ├─ shared by every device at home
   └─ the phone connects to it when away
        │
gateway on the phone (portable, newest accounts)
   ├─ the desktop connects to it when it needs current quota
   └─ code on the desktop routes here instead of re-authenticating
        │
desktop (compute)
   └─ long jobs, compiles, batch work — driven via SSH or an agent protocol
```

**There is no centre.** Use whoever is online, whichever account quota fits better — elasticity from an overlay plus multiple gateways, not from one machine being more powerful.

### Where the gateway lives: router or phone

The previous section said "whichever node is online, its gateway is usable". So where should the **first gateway** live? Both candidates work — the router and the phone are usually the only two boxes in a home that stay on around the clock. The choice is not taste; it is four constraints.

#### Four constraints

| # | Constraint | Router | Phone |
|---|---|---|---|
| 1 | **uptime and power** | always on, 5–15 W for the whole box | always charging or carried by a big battery; milliwatts at idle |
| 2 | **headroom** | older units: 128–256 MB, single-core MIPS/ARM — no room for a Node runtime; recent units with ARM64 and 512 MB+ run containers | 8–16 GB, several GB free after daily use |
| 3 | **maintainability** | runtime and dependencies capped by vendor firmware; Node/Python versions years behind | full apt/npm inside the chroot; install anything |
| 4 | **power-loss recovery** | self-starts when power returns, if you configure it | brought up by the boot list; tens of seconds slower |

#### Why this setup hosts it on the phone

To be honest: **not because a phone makes a better gateway, but because this router is too old.** Its remaining memory cannot hold a resident process of a few tens of MB — it gets reclaimed on start, or there is no runtime that runs at all. Hosting on the phone is a **choice forced by hardware**, not a virtue of the form factor.

Measured cost on the phone side:

| Item | Reading |
|---|---|
| gateway RSS | tens of MB |
| idle CPU | < 1%, wakes per request |
| whole-device idle | milliwatts (see the power section) |
| role of the battery | a built-in UPS: short outages do not drop the service |

The costs, equally honestly:

| Cost | Note |
|---|---|
| downtime while maintaining | reboots and upgrades take it offline; callers must retry |
| battery at full charge | permanent charging ages the cell; plan cooling and charging policy |
| coupled maintenance | one upgrade cadence shared with the phone; they break together |
| heat under load | sustained concurrency warms it up; cap concurrency and log volume |

#### When to move it to the router

- more devices at home: the gateway turns from an accessory of one machine into a shared account for the household
- the phone will be offline for long stretches
- a recent router or soft-router: ARM64, 512 MB–2 GB, runs containers or native binaries

**Migration checklist, zero client changes:**

1. keep the **same virtual address and the same port** on the new host — that is what spares every client a config edit
2. install the runtime, import accounts and config (back up redacted copies first)
3. run both for 24 hours, comparing success rate and latency
4. switch client DNS/records, keep the old host for a week as rollback
5. fix the rollback trigger in advance: rising error rate or doubled first-token latency means switch back

#### The conclusion

"Router or phone" is not a matter of taste — it is a function of four constraints. **The router wins on uptime and network position; the phone wins on headroom and tooling.** This particular router loses both, so the gateway lives on the phone here; replace the router and the same configuration moves over wholesale, with no client edits.


---
## Cooperating with a desktop agent

The previous section was about the phone reaching other machines. This one goes further: **agents on both ends talk to each other and work together.**

### Why split, instead of doing it all on one side

The phone can run an agent, but it should not run everything. Each side is good at different things:

| Dimension | Phone | Desktop |
|---|---|---|
| compute | adequate but limited; heavy jobs heat it up | many cores, large RAM, discrete GPU |
| uptime | always with you, always on (against your body) | sleeps, may be powered off |
| input | usable lying down, one-handed | needs you at a desk |
| storage | hundreds of GB | several TB |
| good at | directing, confirming, light tasks, anywhere | compiling, indexing, long jobs, batch work |

**The conclusion is not "one replaces the other" but a division of labour: the phone decides and instructs, the desktop supplies the muscle.**

### Three ways to cooperate

| Mode | Link | Use when |
|---|---|---|
| **SSH direct** | phone SSHes into the desktop and runs commands | one-shot tasks, no dialogue needed |
| **agent to agent** | the phone's agent drives a desktop DSH over a remote-control protocol | back-and-forth confirmation, multi-turn work |
| **relay between two agents** | phone agent splits the task → desktop agent executes → results come back | long jobs, overnight runs |

> **None of the three requires the same LAN.** They all ride the overlay from the previous section: direct within a subnet, hole punching or a relay across subnets.

**The second one is the crux.** Run a DSH instance on the desktop, connect to it from the phone over a remote-control channel — send messages, read replies, check state, with no difference from operating locally. You are lying in bed on the phone; the work runs on the desktop's dozen cores.

### One real pattern

```
You (lying down, phone): "sort these images by content, flag the duplicates"
  ↓
Phone agent: count first → 800 images, too slow to run here
  ↓
Phone agent → desktop agent: "800 images at <path>, cluster by content, output a duplicate list"
  ↓
Desktop agent: runs 20 minutes, reports progress in batches
  ↓
Phone agent: collects results, assembles a list for you
  ↓
You: "keep groups 3, 7, 12; delete the rest"
  ↓
Phone agent → desktop agent: execute, receipt
```

**You made two judgments in the whole loop.** The twenty minutes in between you were asleep, or watching videos. **That is what "kicking the model along" actually means — not you exerting effort, but the task running while you nod at the key points.**

### Memory follows you

A valuable side effect: **the phone's memory tier holds "what the desktop did last time".** Ask the next day whether yesterday's classification finished, and it answers — the result is already in memory.

Which is why memory matters more than model choice: **swapping models does not break continuity; breaking memory breaks everything.**

### Costs and boundaries

| Item | Note |
|---|---|
| link quality | both ends must be online; a sleeping desktop is unreachable until woken |
| latency | across networks, each turn costs hundreds of ms to seconds — not for millisecond interaction |
| doubled context | both sides keep their own session; important conclusions must be written back to memory explicitly or they diverge |
| permissions | the desktop agent has full desktop rights — **consequential actions must stop for human confirmation** |

**The fourth one is where things go wrong.** A desktop agent can delete files, run scripts, change config. If a phone-side instruction executes end-to-end unattended, one misunderstanding is one incident. **So the design must include a "stop and ask" step** — not every time, but for anything consequential.

### How it relates to the previous section

Remote control was about **you** reaching devices; this is about **agents** reaching agents. Both ride the same layer: EasyTier provides the network, SSH provides authentication, and the agent protocol runs on top.

Set it up once and you get all three: you can log in, agents can connect, files move both ways.

---


### The other instance of the same form factor: the desktop twin

The architecture diagram has a "desktop DSH" node. This section expands it: **it is not an ordinary dev box, but a second instance of the same form factor on x86.**

**Parts of this section come from records rather than live measurement** — the machine was powered off at writing time. Anything unverified is marked.

#### Hardware and OS form

| Item | Value |
|---|---|
| Host | Windows PC |
| Virtualization | WSL2 (a real Linux kernel) |
| Arch | x86_64 |
| Distro | Ubuntu 26.04 |
| Network | WSL mirrored mode (shares the host IP) + an EasyTier node |

**Division of labour**: Ghidra and the toolchain run far faster on x86_64 than arm64 — heavy work goes here; judgment and always-with-you presence stay with the phone.

#### What lives inside

- **DSH (the same harness)**: the same profile and plugin set; the memory system is the same three tiers — **each instance's memory is independent**, and important conclusions must be written back explicitly or the two diverge.
- **An EasyTier node**: on the same overlay, fixed virtual address. The two machines SSH into each other (dedicated keys on each side); agent drives agent over the same channel.
- **A reverse-engineering toolchain**: the x86_64 Ghidra and jadx. It runs on arm64 too, but big analysis jobs finish faster here.
- **Full compile capability**: the phone side verifies; the desktop side produces.

#### Autostart and keep-alive: same shape, different means

**Same problem, different trigger**: a WSL instance is not always on — Windows suspends the idle VM, at which point every connection drops and the node "disappears" from the overlay. On the phone the enemy is terminal closure killing the mount namespace; here it is host idle reclaiming the whole VM.

Two lines of defence (both ordinary configuration):

1. **Disable idle suspension in `.wslconfig`** (`vmIdleTimeout` set to never). The VM stays resident; the network stays up.
2. **Mirrored networking** (`networkingMode=mirrored`): WSL shares the host's interfaces, so EasyTier and SSH ports surface on the host directly — no port forwarding.

WSL has systemd of its own, so services autostart via ordinary units — **unlike the phone's `service.d`, no homemade daemon is needed here**, because the mount-namespace problem does not exist: WSL's filesystem is held by the hypervisor, not by any terminal.

**The keep-alive contrast**: the phone needs a `setsid + sleep infinity` holder; the desktop needs no equivalent — but **both sides share the same key discipline**: dedicated keys never leave their machine, and `authorized_keys` pins the source address.

#### How it cooperates with the phone

| Direction | What |
|---|---|
| Phone → desktop | dispatch long jobs: large-file reverse engineering, batch compiles, index builds |
| Desktop → phone | route code through the phone gateway's model quota (accounts live on the phone) |
| Both ways | file transfer (scp, no third party); agent protocols driving each other |

#### Status transparency

**The machine's state at writing: powered off, unreachable.** That is itself what a multi-instance form factor really looks like — nodes come and go, and the point of the overlay is that **a node rejoins automatically when online and bothers nobody when offline**. The phone's memory holds this machine's address and role; once it boots and joins, everything continues.


> The next section takes the dispatch path apart end to end: how nodes find each other, how it works without a shared LAN, and where the result lands.
---
## Multi-device harness cooperation: dispatching work to each other

The previous section argued that agents on two machines can work together, but left the mechanics open: **how they connect, who speaks first, where the result lands.** This section covers exactly that. Several machines running the same harness can see each other, hand a job straight over, and the far side opens its own session to do it — then dispatches the result back. **No SSH login, and no human relay.**

### From logging in to handing over

Three ways to make another machine do work; the difference is **who carries the context**:

| Approach | Who acts | Context cost | Use when |
|---|---|---|---|
| **SSH direct** | you, or the local agent, typing commands | everything lands locally: commands, output, errors | one command solves it |
| **Remote-control session** | the local agent drives the far session | the local side must hold the far session state; heavier every turn | multi-turn questioning, per-line confirmation |
| **Task dispatch** | the far agent decides how | the local side keeps only task and result; the middle does not consume local context | the goal is clear and the process can be delegated |

**The third one hands over, rather than reaches in.** You state the result you want, not the steps; which commands the far side runs, how long it takes, how many times it retries — none of that enters your context.

### A mesh of peers, not a star

```
        <node-a> ──┐
                   ├── mesh · any two nodes reachable · bidirectional · no master
        <node-b> ──┤
                   │
        <node-c> ──┘
```

Three points:

1. **There is no hub.** The phone is not a scheduler; it is merely the node most often online. Desktop dispatches to server and server back to phone just as well.
2. **Every node both dispatches and executes.** It is the same harness everywhere; the role is decided by who needs what at that moment.
3. **It chains.** A sends a build job to B; B finishes and dispatches deployment verification to C; the result travels back to A — **each hop is initiated by the far side**, and A never needs to know C.

### Discovery without addresses

Pairing takes one name:

- **Same LAN**: nodes multicast, appear to each other within seconds, no address to fill in.
- **Multicast blocked** (many routers do by default): click "LAN probe" and it scans the local subnet directly — discovery works as long as the port is open, **without multicast**.
- **Across subnets or regions**: see the next subsection — overlay network or built-in internet mode.
- **Port conflicts**: several instances on one machine fall back to random ports automatically, and multicast still finds them — so never locate a machine by memorising a port.

**The point: an address is an implementation detail, not a setting.** You name the machine and keep using the name.

### It does not require the same LAN

This is the most commonly misread part, so it gets its own subsection: **the same LAN is the shortest path, not a precondition.**

| Path | How it connects | Prerequisite |
|---|---|---|
| Same LAN | multicast discovery, direct connection | none — works out of the box |
| Overlay network | the EasyTier overlay from the earlier section pulls both into one virtual subnet | both join the same overlay |
| Built-in internet mode | paste one authorisation code in the panel; the plugin starts a userspace node by itself | one authorisation; no client install, no Go toolchain |
| Manual card (config-level) | list the far address and port in config | the far side is reachable (port open or relayed) |

**Functionality is identical once you cross networks.** Discovery, dispatch, result return, task log — exactly as on a LAN. It is **not "full features locally, degraded remotely"**; only latency and bandwidth differ: milliseconds on a LAN, hundreds of milliseconds to seconds per turn across the internet.

**It also works behind NAT.** Hole punching gives a direct link when it succeeds, a relay when it does not — so "home broadband with no fixed public address" and "phone on cellular" are not obstacles. The only real prerequisite is: **both ends can establish some addressable channel.**

**This rides the same network layer as remote control.** The EasyTier overlay, SSH and the agent protocol from the previous sections are three things on one road here: you can log in, agents can connect, tasks can be handed over.

### One dispatch, end to end

```
You (phone, lying down): "sort these images by content, flag the duplicates"
  ↓
Local agent: count first → 800 images, too slow here
  ↓
Dispatch → <node-b> (with: the result wanted, the directory to work in, the thread id)
  ↓
Far agent: receives → opens a session → decides how to cluster → runs 20 minutes
  ↓
Far side dispatches back: the list + exit code + artefact paths
  ↓
Local side: result lands in the task log → assembled into a list for you
  ↓
You: "keep groups 3, 7, 12; delete the rest"
  ↓
Dispatch again (same thread) → far side executes → receipt
```

**The critical semantics: delivered is not done.** A successful dispatch means the far side **accepted** it; the finished result comes back as **a second dispatch**, landing in the task log. In between, the far side may fail, retry, or ask you something — that happens inside its own session, and you see the final receipt.

### Tasks are first-class

| Concept | What it does |
|---|---|
| **Thread id** | multiple messages about one job reuse the same session; the far side remembers earlier conclusions, so you never restate the background |
| **Working directory** | pins where the far side works, so it does not modify files where you did not expect |
| **New-session switch** | for "same job, clean context"; the thread stays, the history resets |
| **Task log** | both directions are recorded: who dispatched, when, what came back, why it failed |
| **Chained dispatch** | the far side can dispatch onward; A need not know C in advance |

**Why threads must be reused.** Without reuse you re-explain the requirement from scratch every round — the exact opposite of saving context. With reuse, the second round is just "keep groups 3, 7, 12".

### Permissions and boundaries

| Item | Default | Note |
|---|---|---|
| write permission for incoming tasks | restricted write | not full disk; LAN and internet can each carry their own preset — own the cost of widening |
| pairing | off | when on, both ends share a code and mismatched requests are rejected outright |
| strength of the pairing code | — | plaintext header: it stops a stranger who stumbles onto you; over the overlay the whole link is encrypted, **and only on a bare LAN segment does it fail to stop sniffing** |
| corrupted state file | pairing forced on | unreadable state tightens the gate instead of quietly opening it |
| one-click shutdown | — | LAN and internet modes can be stopped separately, effective immediately and persisted |

**Three hard rules:**

1. **Your own devices only.** This mesh should contain your phone, your desktop, your server. Do not add other people's machines, and do not bridge networks you do not own.
2. **The console never leaves the host.** The local harness web console listens on loopback only — it can drive the entire agent, so there is no reason to expose it to a subnet.
3. **Consequential actions stop for a human.** The dispatcher may widen permissions per transport, but **deleting data, changing system config, touching production services** should be dispatched with an explicit "stop and ask first", not run end to end.

### When not to dispatch

| Situation | Why | Instead |
|---|---|---|
| the far node is offline | dispatch only queues; it will not wake the machine | wake it, or use a node that is up |
| millisecond round trips | hundreds of ms to seconds per turn across networks | do it locally, or a one-shot SSH command |
| moving large files | the task channel carries instructions and results, not gigabyte artefacts | `scp` / `rsync` over the same network |
| you must judge each step | the far agent works autonomously and does not ask mid-way | a remote-control session, one confirmed turn at a time |
| a single one-off command | dispatch overhead exceeds the benefit | SSH direct |

**The last row is the one most often ignored: not every cross-machine action deserves the task channel.** The test is "does the far side need to decide the process?" If yes, dispatch; if no, SSH.

### How it fits

- **Two sections back (remote control)**: a human reaches devices — network layer plus SSH.
- **Previous section (cooperating with a desktop agent)**: the idea of agent-to-agent, still at the level of intent.
- **This section**: turns that intent into machinery — discovery, crossing networks, dispatch, return, record.
- **Next section (distributed agent interlink)**: the four channels between two resident instances — overlay, SSH and forwards, task channel, MCP bridge.

Set the network up once and you get three things: **a human can log in, agents can connect, tasks can be handed over.** Which is also why "multi-device" is not about bolting machines together — it is about **letting each keep its own judgement and exchanging only results when needed**.

---

## Distributed agent interlink: remote compute, four channels and an MCP bridge

The last two sections covered how a human reaches another machine and how tasks get dispatched. This section fills in the layer underneath: **what is actually strung between two instances that both stay resident.** Call the phone-side instance **C** and the desktop-side one **W**. Neither is the master — C wins on being present, seeing, tapping and judging; W wins on compute, GPU and large files. Either can call the other's tools, and direction is decided by the task at hand.

### Why "both resident" changes the nature of it

| Setup | How failure is handled | Consequence |
|---|---|---|
| connect occasionally | retry some other time | the link is a resource, not infrastructure |
| both resident | it must come back by itself, semantics unchanged | the link becomes infrastructure: stable addresses, self-healing, observable |

**The design goal therefore shifts from "it connects" to "it comes back by itself".** Each of the four channels below carries its own reconnect and liveness checks; none needs a human to poke it.

### Layered detail: Diagram 3 expanded

```
C · phone (Android + Ubuntu chroot)
├─ entry   local DSH :3080 (home screen / tile / capsule); to see W's panel → local :<fwd-b> (loopback only, forwards to W:3080)
├─ tools   MCP server :<mcp-port> (tun only) · capture / input / files / shell / sensors
├─ tasks   mesh channel :<mesh-port> (token header) · dispatch / threads / results / log
├─ models  gateway :<gw-a> :<gw-b>
├─ memory  runtime / documents / long-term store
└─ keepers boot list → watchdog 60s → forward keeper (flock + backoff)
                 │
                 │  EasyTier overlay (node-to-node encryption · hole punching / relay)
                 │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
                 │
W · desktop (Windows + WSL2)
├─ entry   local DSH :3080; to see C's panel → local :<fwd-a> (loopback only, forwards to C:3080)
├─ tools   MCP server :<mcp-port> (tun only) · builds / GPU / large files / transcode
├─ tasks   mesh channel :<mesh-port> (token header)
├─ access  sshd :<ssh-port> (key auth · source-restricted)
├─ memory  three tiers (independent of C)
└─ keepers systemd · no idle suspension · mirrored network
```

**These are not four competing designs but four capabilities on one link.** Without 1, the other three have no addresses to speak of. Without 2, a human cannot get in when something breaks. Without 3, every task has to be typed step by step. Without 4, anything that needs one specific capability on the far side turns into a bespoke script.

### What each channel is for

| # | Channel | Carrier | Typical port | Auth | On loss |
|---|---|---|---|---|---|
| ① | overlay | an L3 virtual subnet | — | the overlay's own node keys | keeper reconnects with backoff |
| ② | SSH and forwards | human login, console forwarding | `:<ssh-port>` · `:<fwd-a>` · `:<fwd-b>` | one key per side, source-restricted | forward keeper reconnects |
| ③ | task channel | dispatch, threads, results, logs | `:<mesh-port>` | `X-Dsh-Mesh-Token` | queue or fail explicitly |
| ④ | MCP bridge | `tools/list` · `tools/call` · file download | `:<mcp-port>` | the same token | fail loudly, never silently downgrade |

### Channel 1 · a stable address first

The first thing to die in cross-machine designs is not a service but an address. WiFi switches, DHCP renewals and WSL restarts all invalidate "the IP from last time". There is exactly one fix: **let the overlay hand out the address, not the LAN.**

- every node joins one network and gets a fixed virtual IPv4 that survives physical network changes
- nodes address each other by name; no hard-coded IP in configs
- nodes come and go without affecting the others: W powers off, C keeps working, only that channel drops
- liveness means "virtual address reachable and port answering", not "I saw it earlier"

**When the address drifts anyway.** On start, the process reads the IPv4 **fresh** from a named interface, binds it if found, and falls back to loopback otherwise — better a round that is unavailable than binding `0.0.0.0` and hoping. This rule returns in channel four, because it is the master switch for exposure.

### Channel 2 · SSH: a human back door, and consoles forwarded

SSH here is not just remote login; it has three jobs:

1. **a human back door** — when something breaks, get in without waiting for self-healing: processes, ports, logs
2. **console forwarding** — both web consoles bind loopback only; to see the far panel, **forward** it to local loopback instead of binding it to an interface
3. **files and one-off commands** — small transfers and single commands that should not occupy the task channel

| Item | Practice |
|---|---|
| listen | bind only where the virtual subnet can reach it, never the public side |
| auth | a **dedicated** key per direction (not your everyday key); `authorized_keys` restricted by source |
| forward ports | `:<fwd-a>` and `:<fwd-b>` bind `127.0.0.1` only, never the virtual address |
| console | both sides bind `127.0.0.1`; reach the far console with `-L` |
| keep-alive | a keeper holds a lock and reconnects with backoff; never tied to a terminal |
| liveness | read `/proc/<pid>/cmdline` and `comm`, not `pgrep -f` |

**Why the console must not bind a real interface.** That port drives the whole agent — it is equivalent to full control of the machine. Binding it to a subnet hands that control to anything that can reach the subnet; loopback plus a forward hands it **only to whoever holds a key and initiates the connection**. This is the least negotiable rule in the whole design.

**Forwards run both ways.** C needs W's panel and W needs C's: one tunnel, one key and one keeper per direction. A reboot on either side kills only that one tunnel while the other keeps running — **bidirectional is not symmetric; the two legs are independent**.

### Channel 3 · dispatching without burning context

The previous section covered the machinery. Residency adds three rules:

| # | Rule | Why |
|---|---|---|
| 1 | **reuse one thread id per job** | the far side remembers earlier rounds; round two need not restate the background |
| 2 | **corrections, cancellations and stop-losses open a new thread** | a late cancellation inside an old thread gets read as "still valid" |
| 3 | **payloads are capped (roughly two thousand characters)** | long descriptions get truncated and the far side executes half of it |

**Rule two is the one people trip on.** A measured case here: a cancellation sent inside the old thread, and the far side kept running the original job for over half an hour before anyone noticed. **Conclusion: corrections always open a new thread, whose first line is "the previous thread is void, stop executing it".**

**Do not squeeze large payloads through the task channel.** It is for instructions and results; gigabyte artefacts go through the file endpoint (channel four) or `rsync`, otherwise they are either truncated or they eat the far side's memory.

### When the phone cannot hold the build

This is not "casually borrowing the desktop" — it is the hardest requirement of the whole form factor: **the phone can judge and verify, but large builds are not its job.** Peak memory, all-core throughput, thermal ceiling, sustained writes: the phone loses at least three of the four.

| Task | Feasible on the phone | Real bottleneck | On the desktop |
|---|---|---|---|
| large C/C++ (kernel, native libs, AOSP modules) | no | 20 GB-class peaks, hours of all-core work | 30–90 min |
| multi-module JVM (Gradle) | barely, and it throttles | the build daemon alone eats 3 GB+ | 5–15 min |
| Rust and cross builds | runs, slowly | dependency downloads and build caches | 2–10 min |
| large-file reverse engineering | ~1.5 h and it gets hot | heap size and CPU time | much faster |
| transcoding, batch images | runs, struggles | no usable hardware encode path | GPU-accelerated |
| GB-scale artefacts | storage and write endurance both count | sustained write amplification | disks are cheap |

**Three triggers — any one of them means dispatch:**

1. **peak memory above what the phone has free** — not "slow", but "it never finishes"
2. **longer than ten minutes while you need the phone** — thermal throttling turns ten minutes into forty
3. **artefacts larger than free storage** — if it does not fit, it does not fit

#### The dispatch template

```
Goal:    what to build, and which directory the artefacts go to
Env:     which toolchain, which version, which environment variables
Limits:  write only under /work/<job>; leave existing projects and global caches alone
Accept:  return exit code + artefact list (path, size, hash) + last 100 log lines
Failure: paste the first 200 lines of the raw error; do not change dependencies or downgrade
```

The two lines people drop are **acceptance** and **failure**. The consequences are concrete: the far side "finished" but you never got the artefact path; or it failed, changed a dependency on its own, and the second run is not the version you think it is. **Dispatch is not a wish — it is a commission with acceptance criteria.**

#### The full path: one remote build

```
C decides: not enough memory here, dispatch it
  ▼  dispatch (a thread + the four-part template)
W receives → starts the build itself → fails once → retries → succeeds
  ▼  returns: exit 0 · artefact /work/job-1203/out.tar · 12.4 MB · sha256:…
C downloads via the file endpoint in chunks → checks size and hash → diffs against the last artefact
  ▼  you: "install it and see"
C pushes the artefact into the phone-side test setup → runs a smoke test → passes
  ▼  conclusion goes to memory: how this build was made, which step bit us
```

**Note two things:** artefacts **never travel through the task channel** (that is for instructions) but through the file endpoint or `rsync`; and **verification stays on the phone** — the phone is closest to the real usage, the desktop only produces.

#### Why not just SSH and run it

| Approach | Fits | Does not fit |
|---|---|---|
| direct SSH | one command, one line of output | multi-stage builds, retries, hundreds of log lines |
| dispatch | clear goal, process can be autonomous | millisecond turnarounds, step-by-step confirmation |

**Builds are naturally the second kind.** They fail, retry, produce hundreds of lines and intermediate artefacts; pulling all of that back into the phone's context trades saved compute for burned context.

### Channel 4 · the MCP bridge: capability as tools

#### Why this layer exists

Without it, C wanting W's GPU means one bespoke script, and W wanting a screenshot from C means another. **With N capabilities on each side you get N×M scripts.** MCP collapses "what the far side can do" into one tool list: list, call, return — fixed semantics.

| Side | What it exposes | Read-only or writable |
|---|---|---|
| C (phone) | screenshots, view tree, taps and input, file IO, shell, notifications, sensors | capture and reads are read-only; taps and writes are separate tools |
| W (desktop) | builds, GPU inference, batch transcoding, large-file indexing, OCR | artefacts land in agreed directories, tools return paths |

**Shared rule: tool names never leak local paths, and arguments carry only relative paths inside agreed directories.** The far side can change machines or directories without breaking callers.

#### Binding: the tunnel interface only

```
start ─▶ read IPv4 from the interface named in MCP_BIND_IFACE
           ├─ found ─▶ bind that address
           └─ not found ─▶ bind 127.0.0.1 (unavailable this round, but not exposed)
```

Three prohibitions: never `0.0.0.0` (that exposes it to the physical segment and anything on the host); never a public address (the premise is no public ports at all); never "the IP from last time" (after drift, the stale value binds a dead interface and the process fails to start while looking fine).

#### Auth: reuse the same token

| Item | Practice |
|---|---|
| header | `X-Dsh-Mesh-Token: <secret>`, the same secret as the task channel |
| link | the header is plaintext, but the link under it is encrypted by the overlay |
| source | only nodes holding the secret; no anonymous mode |
| rotation | after rotation, restart both keepers; old connections die |
| audit | per call: source, tool, duration, result code |

**Why not a separate credential for MCP.** A second credential is a second thing to fall out of sync; the task channel and the bridge are only ever called from inside the same virtual subnet, so **one secret plus one network** is already the minimal surface.

#### One instance, one lock

The bridge is single-instance. Two processes racing for one port can leave the loser looking "started" while bound to nothing, and callers then talk to a service that does not exist. Hence a file lock: `flock` on start, exit with "an instance is already running" if it fails; the lock lives and dies with the process; **do not delete the lock file while running** — deleting it lets a second instance grab the port.

#### Large payloads: the file endpoint

Base64 inside JSON-RPC is wrong: a third more bytes, and single-message limits truncate it. Tools therefore **return a path and a summary**, and the artefact travels over HTTP:

```
GET /file?name=<relative path>
  ├─ path must stay inside the whitelisted directory; no absolute paths, no `..`
  ├─ read-only; never overwrites an existing file
  └─ oversized requests are refused with the actual size
```

**In one line: instructions over JSON, artefacts over the endpoint, never mixed.**

#### Failure semantics

The bridge **never degrades silently**: if the far side is unreachable, it reports "unreachable" instead of quietly doing a worse job locally. The reason is practical — **a degraded result still looks correct**, and by the time anyone notices it is already in memory and in the conclusions; cleaning that up costs far more than one explicit failure.

### Repairing each other from the outside

The most practical benefit of two resident instances is not compute but **redundancy**: when one side's agent will not start, the other can open the door from outside. Three preconditions — a way in (SSH), someone who knows how to start services (the boot list), and a record of what was changed (the task log).

| Fault | Fixed from | How | Limit |
|---|---|---|---|
| chroot will not start, broken deps | W → C | log in, read the boot log, restore deps, start services | never touch Android partitions |
| gateway dead | W → C | check process, port, upstreams; restart | needs the boot list on C |
| forwards dead, panel unreachable | either side | kill keeper, clear lock, restart; read-only checks first | do not delete a live lock |
| WSL suspended, node gone | C → W | wake by dispatch or SSH; check units | the Windows host must cooperate |
| broken build deps | C → W | run a repair script over MCP or the task channel | never touch the Windows host |
| expired token, clock drift | either side | sync clocks, rotate, restart both keepers | record the rotation time |

**Four rules for repair:**

1. **Read-only diagnosis first.** If three commands can tell you what is wrong, do not start by rebooting.
2. **Fix the runtime, never the other side's data.** Restoring a dependency is fine; deleting a project is not.
3. **Every repair leaves a record**: who, which file, which verification command, what result.
4. **Repair scripts travel the same encrypted channel.** No third-party jump host, no temporarily opened public port — **boundaries are easiest to break during a fire, so they must be fixed in advance.**

**A real sense of direction:** when the phone breaks, the desktop is the standby console; when the desktop breaks, the phone is. Both failing at once is far rarer than either, and the causes rarely match — one is an Android update, the other a Windows sleep. **That is why two resident instances beat one resident plus a pile of managed devices.**

### One cross-machine tool call, end to end

```
you (phone): "run this batch of images through the desktop's GPU"
  ▼
C's agent: judges the local box unsuitable → picks a tool on W
  ▼
C ── tools/call(gpu_batch, {dir: "inbox/2026-12", out: "out/1203"}) ──▶ W:<mcp-port>
  ▼
W: validates token and paths → runs the GPU in its own process → writes artefacts
  ▼
W ── returns {count, out_dir, summary} ──▶ C
  ▼
C ── GET /file?name=out/1203/summary.json ──▶ W        (chunked download)
  ▼
C: writes the result to memory → "done, 37 duplicate groups"
  ▼
W: process exits, VRAM returned (started on demand, released when done)
```

**Note the last step.** A tool call is not a resident service: the GPU is held for this call only and released on exit. **The capability is resident; the occupancy is not.** Confusing the two lets one forgotten process camp on the desktop indefinitely.

### Five uses of one encrypted overlay

Worth spelling out separately, because this layer carries five things at once and people assume five separate stacks. **It is really five uses of one link:**

| # | Use | Protocol and shape | Channel | Auth | Typical case |
|---|---|---|---|---|---|
| 1 | **token calls and data transfer** | HTTP JSON plus chunked download | task channel, file endpoint | `X-Dsh-Mesh-Token` | dispatch, results, GB-scale artefacts |
| 2 | **gateway interlink** | OpenAI-compatible `/v1` | gateway port | one API key per caller | desktop uses the phone's quota; phone uses the desktop's local model |
| 3 | **MCP mutual calls** | JSON-RPC `tools/list` · `tools/call` | MCP port | the same token | GPU, builds, capture, view tree |
| 4 | **SSH both ways** | SSH and forwards | `:<ssh-port>` | one key per direction | troubleshooting, one-off commands, console forwarding |
| 5 | **mutual repair** | a mix of 1 and 4 | SSH and the task channel | keys plus token | one side down, the other fixes it |

#### What encryption and traversal each cover

| Layer | Solves | Does not solve |
|---|---|---|
| **overlay** | NAT traversal (hole punching, relay on failure), link encryption between nodes, fixed virtual addresses | who may call a port — that is the application layer |
| **application** | tokens, keys, source restriction, binding the tunnel interface only | link-level interception — that is the network layer |

**Two sentences worth keeping: encryption is not authorisation, and hole punching is not a public port.** The overlay solves reachability; token and keys decide permission; binding decides exposure (tunnel interface only — never `0.0.0.0`, never the public side).

#### Why not port forwarding

| Approach | Exposure | Failure mode |
|---|---|---|
| public IP plus port forwarding | the whole internet can try; scanners try daily | one weak credential is a breach |
| third-party tunnel service | traffic crosses someone else's box | the vendor shuts down, throttles, or gets blocked |
| overlay plus app-layer auth | only nodes with keys can reach | a node drops, reconnects, resumes |

**The third row is not a safer port forward; it changes the premise: the network boundary is no longer assumed trustworthy.** Every connection passes auth, every service binds only what it should, and the whole mesh can be switched off in one move — none of which port forwarding allows.

#### In one line

**Traversal finds the way, encryption hides the road, tokens and keys check the password at the door, and binding decides which wall the door is on.** Four jobs, four owners; drop one and the interlink no longer holds.

### Disconnects, reboots, address drift

| Fault | Symptom | Recovery | Verify |
|---|---|---|---|
| overlay down | virtual address unreachable | keeper reconnects, backoff 5 s to 5 min | `ping <virtual-ip>`, then the node list |
| tunnel down | local forward port dead | keeper reconnects; keys untouched | local `curl` returns the far page |
| bridge exited | `tools/call` gets connection refused | supervisor restarts it; flock prevents doubles | port bound to the tunnel address, not `0.0.0.0` |
| far side reboots | total outage for a while | boot list brings services up; callers retry | thread intact, old results fetchable |
| address drift | process up, bound wrong | read the interface address at start, fall back to loopback | `ss -lntp` shows the bound address |

**Boot order does not matter.** Either side first: the early one waits, and once the other is up it becomes reachable. **Order independence is a hard requirement** — anything that needs "start this one first" is not infrastructure.

### Port map and self-check

```sh
# 1. overlay: nodes present, addresses right
easytier-cli node | grep -E '<c-name>|<w-name>'

# 2. exposure: MCP and task ports appear on the tunnel address only
ss -lntp | grep -E ':(<mcp-port>|<mesh-port>)'
#    expect 10.<a>.<b>.<c>:<mcp-port> ... not 0.0.0.0 or *:<mcp-port>

# 3. auth: no token must be rejected
curl -s -o /dev/null -w '%{http_code}\n' http://10.<a>.<b>.<w>:<mcp-port>/tools/list
#    expect 401

# 4. tool list: with the token it lists
curl -s -H "X-Dsh-Mesh-Token: <secret>" http://10.<a>.<b>.<w>:<mcp-port>/tools/list | head

# 5. single instance: exactly one process holds the lock
ls -l /run/<bridge>.lock && ps -o pid,args -p "$(cat /run/<bridge>.lock)"
#    if the lock file carries no pid, look the owner up with fuser or ss -lntp
```

**Endpoint paths depend on your implementation** — `/tools/list` above is illustrative; use whatever path you actually expose. The criterion is "401 without a token, 200 with one", not the path name.

**The point of the checklist is not the run itself but having evidence next time something breaks.** These five lines cover every layer; whichever fails localises the fault.

### Boundaries and discipline

| Item | Default | Note |
|---|---|---|
| own devices only | hard | this mesh holds only your phone, desktop and server |
| anonymous calls | none | both channels share one token; there is no no-auth switch |
| writable tools | explicit names | reads and captures are separate tools; a write is visible before it is called |
| large payloads | file endpoint | whitelisted directories only, no absolute paths, no `..` |
| consequential actions | left to the human | deleting data, editing system config, touching production services must carry "stop and ask" in the instruction |

**Three hard rules:** capability is shared, authority is not; any broken channel must fail loudly rather than improvise; and the bridge never touches the public internet, never binds `0.0.0.0`, and never runs without auth — no exceptions, no "temporarily open" loophole.

### How it fits

- **Two sections back (remote control)**: a human reaches devices — network plus SSH. This section extends it to both directions.
- **Previous section (multi-device cooperation)**: how a task is handed over. This section adds how a capability is called directly.
- **This section**: per-channel reconnect, binding, auth and failure semantics — turning "it connects" into "it is dependable".
- **Next section (host coexistence)**: back to one machine, on how all of this coexists with a daily phone without fighting it.

Set the link up once and you get four things: **stable addresses, a human back door, a task channel, and a tool bridge.** The difference between a demo and infrastructure is exactly the four columns above — binding, auth, single instance, and failure semantics.

## Host coexistence design

The hard part of this dual form factor isn't getting it running — it's keeping the host usable as a normal phone afterwards. Three engineering decisions:

1. **Data decoupled from the module dir** — runtime data lives outside the module directory: independently backupable, multi-instance capable, survives upgrades
2. **Narrowed authorization surface** — root authorization flows through a dedicated bridge; no generic `su` binary on the host, every elevation auditable
3. **Service-mode autostart** — host-side components run as persistent system services, auto-started at boot, with zero manual user action

Each stands on its own engineering merit: backupable, auditable, reproducible. The side effect is that the environment baseline is no longer the one everyone gets by default — apps that anchor on that baseline stop misjudging the device, so everyday apps and the workstation **share one phone**: payments, QR scans and Ghidra builds without interfering.

**What these three decisions are really for is the finished form**: afterwards it is no longer "a test phone with odd things installed" but an everyday primary device — payments go through, codes scan, builds compile, all on the same phone at the same time. That is the end state, not the tinkering.

Procedures are in **Build notes §4** below.

---

## Measured power profile

Read directly from the battery interface (8300 mAh, 100% health):

| Scenario | Current | Power | Runtime est. |
|---|---|---|---|
| Deep idle (agent resident, screen off) | 250–650 µA | 1–3 mW | weeks |
| Active AI session (orchestration + network) | ~400–600 mA | 1.5–2.5 W | 3–5 h |
| Single-core full load (compile/analysis) | ~900 mA | ~4 W | — |
| Ghidra heavy analysis (multi-core JVM) | — | 4–6 W | ~1.5 h |

**Key takeaways:**

- **The form factor's power advantage: a resident-but-idle agent costs milliwatts.** With the agent process alive but working on nothing, the phone returns to its deep-idle floor — no more drain than a stock device.
- **Heavy power only for heavy work.** Ghidra and compiles last about 1.5 hours a shot — workstation mode: plug in, finish, exit. Not a persistent state.
- Mixed daily usage (AI sessions + idle) lasts a full day with ease. Sustained heavy analysis wants external power.

---

## The costs (honest)

- **Before coexistence tuning**, some finance apps may refuse to start. The three decisions in §4 exist to address exactly this; once done, they work normally — but results vary by model, OS version and app version. **Verify yourself** before relying on it for daily use
- Maintenance is yours: kernel compatibility, dependency governance, memory reclamation
- A second resident instance means a second upgrade path, key set and token rotation; the cross-machine link adds failure surface, so self-checks and logs are not optional
- Rarity means no StackOverflow answers — you debug everything yourself
- **It is a device that can brick.** Keep it off your daily driver, and rehearse the recovery chain on the spare unit first

---

## Build walkthrough

Zero to one. Every step is public knowledge; the hard part is integration discipline.

1. **Host-side module layer** — install two core modules in the module manager: a chroot lifecycle manager and this setup's host bridge module
   ![Module manager showing chroot manager and bridge modules](docs/screenshots/01-module-manager.jpg)
2. **chroot lifecycle** — a standalone app manages start/stop/backup with live mount and namespace logs; boot autostart is one checkbox
   ![Ubuntu chroot manager app](docs/screenshots/02-ubuntu-chroot-manager.jpg)
3. **Host coexistence tuning** — the three levers above (separated data path, dedicated auth bridge, service autostart)
4. **Virtual display for testing** — the bridge module's virtual-display capability runs target apps on an isolated secondary display; the main display stays free
   ![Web UI with virtual display monitor panel](docs/screenshots/04-web-ui-virtual-display.jpg)
5. **The host stays a daily phone** — launcher, everyday apps, system monitoring intact, with the AI resident as a status-bar capsule
   ![Host home screen with status capsule](docs/screenshots/11-host-home-a.jpg)
6. **Browser-based workbench** — open the agent's web console in the phone browser; prompts, files and sessions on one page
   ![Web UI start page](docs/screenshots/03-web-ui-start.jpg)
7. **Model onboarding** — configure multiple providers (including local gateways); any model swappable
   ![Model provider settings](docs/screenshots/08-model-providers.jpg)
8. **Sessions in flight** — context stats, agent fleet view, command palette, plugin market, on-demand tool loading, all in the phone browser
   ![Command palette](docs/screenshots/10-command-palette.jpg)
   ![Context statistics](docs/screenshots/05-context-stats.jpg)
   ![Agent fleet view](docs/screenshots/06-agent-fleet.jpg)
   ![Plugin market](docs/screenshots/07-plugin-market.jpg)
   ![On-demand toolbox](docs/screenshots/09-lazy-toolbox.jpg)

---

## Full deployment walkthrough

This is the zero-to-one executable path: from flashing the first module to the final acceptance command. Every step has a verification command — **do not move on until the previous one passes.**

> **Read this first.** What follows is a **rough flow**, not a character-for-character install script. Module names, package names, ports, paths and the autostart mechanism are this device's choices — a different phone, a different OS build, or a different preference all change them. **The flow is enough to reproduce the same form factor; it will not make every decision for you.** Each section marks what is yours to decide.

### The order matters

```
Step 0    spare phone + rehearsed recovery chain
Step 0.5  network reachability test (switch sources or go offline if it fails)
Step 1    host module: the chroot container
Step 2    inside chroot: Node.js 22
Step 3    inside chroot: DSH itself
Step 4    DSH plugins: local no-auth → memory
Step 5    host module: AI Mobile Use (tile + capsule + virtual display)
Step 6    autostart: chain the above into boot
Step 7    coexistence tuning (see §4 below)
Step 8    acceptance checklist
```

**Why this order**: steps 1–4 touch only the inside of the chroot — mistakes there leave the host untouched and can be wiped wholesale. From step 5 you start touching host-side services and entry points, where mistakes affect the whole device. **Layer the risk: do the easily-reversible part first.**

---

### Prerequisite · network and dependency sources

**Read this before step 1.** Deployment pulls from three kinds of hosts, and reachability varies enormously between networks — the same command that takes ten seconds on one machine can time out on another. Establish that you can fetch before you install.

| What | Default | Used for |
|---|---|---|
| Node.js binary | `nodejs.org/dist` | step 2 |
| DSH and plugins | `registry.npmjs.org` | steps 3–4 |
| Module repos and Releases | `github.com` | steps 1, 5 |

**Test first, don't guess**

```sh
for u in https://nodejs.org/dist/ https://registry.npmjs.org/ https://github.com; do
  printf "%-32s " "$u"
  curl -s -o /dev/null -m 10 -w "%{http_code} %{time_total}s\n" "$u"
done
```

How to read it:

- **`200` under 2 s** — direct is fine, use default
- **`200` over 10 s** — works but slow; switch mirrors or you will hit timeouts mid-install
- **`000` or timeout** — unreachable here, switch that source
- They do **not** need to all work; swap only the ones that fail

---

#### Node.js mirrors

Official host unreachable or slow? Use a mirror. These are public mirrors carrying verbatim copies of the official Node release files:

| Mirror | Base URL |
|---|---|
| Aliyun | `https://mirrors.aliyun.com/nodejs-release/` |
| Huawei Cloud | `https://mirrors.huaweicloud.com/nodejs/` |
| Tencent Cloud | `https://mirrors.cloud.tencent.com/nodejs-release/` |
| Tsinghua TUNA | `https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/` |
| npmmirror | `https://npmmirror.com/mirrors/node/` |

Replace the whole prefix with the mirror base; keep the path and filename identical.

**`curl` must carry `-L`.** Some mirrors (npmmirror among them) answer with a 302 to the real asset; without `-L` you get a few-hundred-byte redirect page, and extraction later fails with "not a valid xz file" — an error that points nowhere near the actual cause.

```sh
curl -fL -o node.tar.xz "https://<mirror-base>/v22.19.0/node-v22.19.0-linux-arm64.tar.xz"
```

**Mirror speeds vary several-fold** — do not just take the first one in the list. Measure all of them at the same moment and pick the fastest:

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

The test fetches only the first 100 KB (`--range`), so it answers in seconds without burning bandwidth. With `--range` the expected status is **`206`** (partial content), not `200`; `206` plus a low time means a healthy mirror.

Reference values at the time of writing: all four answered the first 100 KB in 0.2–0.5 s, while the full 30 MB took 6–11 s — **a fast first packet does not mean a fast whole file**, so watch both numbers.

```sh
# official
https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
# mirror (TUNA example)
https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
```

**Always verify after downloading.** Mirrors can lag or be mis-synced; the hash is the cheapest check:

```sh
curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/SHASUMS256.txt -o SHASUMS256.txt
grep "linux-arm64.tar.xz" SHASUMS256.txt
sha256sum node-v22.19.0-linux-arm64.tar.xz
```

The two hashes must match character for character. Mismatch: re-download; still mismatched: switch mirrors. Do not proceed with a binary you are unsure of.

---

#### npm: switching registry

`npm i -g @deepseek-ai/dsh` uses `registry.npmjs.org`. If that is slow or blocked, point npm at a faster public registry:

```sh
# one-off, this command only
npm i -g @deepseek-ai/dsh --registry=https://registry.npmmirror.com

# or set globally
npm config set registry https://registry.npmmirror.com
```

Check what is in effect:

```sh
npm config get registry
```

**Switch back to the official registry afterwards** — otherwise every later npm operation goes through the mirror and can lag upstream:

```sh
npm config set registry https://registry.npmjs.org
```

**Mirror mode must cover `npx` and `dsh plugin add` too**, or you get the half-installed state where the package is in place but plugins will not fetch:

```sh
export npm_config_registry=https://registry.npmmirror.com
dsh plugin add dsh-mnemon
unset npm_config_registry
```

---

#### GitHub module downloads

Module zips live under Releases. Download speed varies wildly by network; the usual symptom is **the page loads fine while the file crawls at tens of KB/s**.

Order of attempts:

1. **Try another time** — speed varies a lot by hour; a retry later often just works
2. **Use the direct Release asset URL** rather than the web download button
3. **Fetch on a reachable machine, then transfer** — next section
4. Still failing means a persistent path problem; **finish the install offline** and move on

---

#### Offline deployment

The most reliable path, and the **only one that does not depend on the phone's network at all**. Use it when the phone has no usable internet, metered data, or repeated timeouts.

Approach: fetch all three on a connected machine, push them to the phone in one go.

**On a connected machine:**

```sh
mkdir ai-host-offline && cd ai-host-offline

# 1) Node.js binary + checksum list
curl -fLO https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
curl -fLO https://nodejs.org/dist/v22.19.0/SHASUMS256.txt
sha256sum -c --ignore-missing SHASUMS256.txt

# 2) DSH as a tarball, so the phone does not resolve the dependency tree
npm pack @deepseek-ai/dsh
```

**Push to the phone:**

```sh
adb push ai-host-offline /data/local/tmp/
```

Or copy via a file manager to `/sdcard/Download/` and reach it from inside the chroot — this setup bind-mounts `/sdcard` into the chroot, so both sides see it.

**Install on the phone:**

```sh
mkdir -p /opt && tar -xJf /data/local/tmp/ai-host-offline/node-v22.19.0-linux-arm64.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm

npm i -g --offline /data/local/tmp/ai-host-offline/deepseek-ai-dsh-*.tgz
```

**Two caveats for the offline path:**

- `npm pack` produces a tarball of **that package only**, not its dependency tree. Pack the dependencies too, or copy the whole `node_modules` over.
- The offline install is **the version you packed that day**. Upgrading means repeating the download. That is exactly why online is preferable when it works.

---

#### Other things that stall

**Clock skew breaks HTTPS outright.** Certificate validation depends on system time; a freshly booted chroot can be off, and the symptom is "every https request fails for no reason":

```sh
date -u                          # check current UTC
```

**Plan for multiples, not for the download sizes.** rootfs extraction + Node + npm cache + DSH dependencies use far more than the file sizes suggest:

```sh
df -h /data /opt
```

Keep **at least 2 GB** free. The usual symptom of a full disk is a mid-extraction failure whose message does not mention the disk.

**Plug in for anything compile-like.** Installing dependencies, extracting large trees and first-run indexing all draw sustained power; a mid-way power loss can leave a half-written directory.

**SELinux and mount permissions**: the bind-mounted `/sdcard` inside a chroot can have unexpected permissions, showing up as "the file is there but unreadable":

```sh
ls -ld /sdcard /data/local/tmp
id
```

When in doubt, stage temporary files in `/data/local/tmp` (writable on the host and reachable from the chroot) rather than relying on `/sdcard`.

**npm's cache quietly eats gigabytes.** Clear it when space is tight — but **never mid-install**:

```sh
npm cache clean --force          # only after everything is installed
du -sh ~/.npm
```

---

#### Three-line summary

1. **Run the reachability test first**; swap only the source that fails
2. **Verify hashes whenever you switch mirrors** — convenience is not worth an unverified binary
3. **Go offline when installs keep failing** — splitting download from install beats fighting timeouts

### Step 1 · the chroot container module

**What**: a Magisk/KernelSU module that unpacks and boots a full Ubuntu chroot on ARM64 Android. This device uses [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android) (module id `auto_ubuntu`, ships an Ubuntu 26.04 ARM64 rootfs).

> Note: this repository **declares no license** (GitHub shows none). No license means all rights reserved by default — fine for personal use, but contact the author before redistributing anything.

**Install**:

1. Download the module zip from the repository's Releases page (or `git clone` and zip the directory yourself).
2. In your module manager, choose "install from local" and pick the zip.
3. **Do not reboot.** The install script does exactly one thing: unpack the rootfs to the path hardcoded in the module.
4. Open a terminal, elevate with `su`, and run the launcher (here: `Ubuntu`). The first prompt is `Login:` — log in as `root`.

```sh
su
Ubuntu
# Login: root
```

**Verify**:

```sh
mount | grep -c "chroot\|Ubuntu"
cat /proc/mounts | grep -E "(dev|proc|sys).*(Ubuntu|chroot)"
```

You should see `/dev`, `/proc` and `/sys` bind-mounted into the chroot directory. If they are missing, it did not start.

**The trap on this step**

The launcher hardcodes the rootfs path internally (`/data/Ubuntu`); the `PATH` file in the module directory is only read at install time. So:

- to change location, edit the launcher's variable — changing that `PATH` file does nothing, or follow §4.1 with a move/symlink
- before changing anything, `grep -rn` to list **every** file that hardcodes that path

```sh
# see who hardcodes the path before you touch it
grep -rn "/data/Ubuntu" /data/adb/modules/*/system/bin/ /data/adb/service.d/ 2>/dev/null
```

**Get it running before you relocate it.** Never change the path during the first deployment — having "won't start" and "path changed" as simultaneous variables makes debugging miserable.

---

### Step 2 · Node.js inside the chroot

DSH requires Node.js 22. The distro package inside a chroot is usually far older — do not gamble on `apt install nodejs`.

```sh
# inside the chroot
uname -m                       # must be aarch64
apt update && apt install -y curl xz-utils
curl -fsSL https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz -o /tmp/node.tar.xz
mkdir -p /opt && tar -xJf /tmp/node.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm
```

**Verify**:

```sh
node -v     # must print v22.x
npm -v
```

**If the chroot's glibc is old**

Node 22's official binaries want a reasonably recent glibc. If `node -v` fails with `GLIBC_2.xx not found`:

```sh
ldd --version | head -1        # check the current glibc
```

Below the required version, pick one: use a glibc-compatible Node build, or upgrade the distro inside the chroot (this setup uses Ubuntu 26.04, whose glibc is recent enough). **Do not paper over it with random third-party builds** — mismatched versions are harder to debug than a clean install.

---

### Step 3 · deploy DSH

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

All three flags are required:

- `--profile web` — loads the web UI plugin set
- `--port 3080` — fixed port; the tile, capsule and watchdog all look for 3080
- `--no-open` — **without it, startup blocks trying to launch a browser that does not exist inside the chroot. The process stays alive and never binds.**

**Run it by hand first.** Manual runs print everything; you see exactly which step fails. Hand it to a service only at step 6.

**Verify** (second chroot terminal):

```sh
ss -ltnp | grep 3080
# expect: LISTEN 127.0.0.1:3080  users:(("node",...))
```

Once it connects, continue:

```sh
curl -sI http://127.0.0.1:3080 | head -1
```

**Leave it on `127.0.0.1`.** Do not add `--host 0.0.0.0` to "reach it from elsewhere" — that puts control of your device's agent on the LAN, where any host on the subnet can drive it.

---

### Step 4 · two plugins

In the web console, open the plugin market and install in this order:

**① local no-auth**

```sh
dsh plugin add github:zhj9709/dsh-local-no-auth
```

Effect: while bound to `127.0.0.1`, skip the login round-trip on every console visit.

**Its one and only precondition: loopback only.** The day you bind anything other than `127.0.0.1`, remove it first — otherwise 3080 needs no credentials from anyone.

**② memory**

```sh
dsh plugin add dsh-mnemon
```

Effect: three-tier memory — a runtime tier injected every turn (around a 10 KB cap), a document tier retrieved on demand, a long-term tier with semantic recall.

**Restart DSH after installing** — both need a fresh load.

**Verify two things**:

```sh
dsh plugin list | grep -E "no-auth|mnemon"
```

The second cannot be checked by command — check behavior: **open a new session and ask about a decision made last week.** Correct answer means the memory tier works.

**Why the second matters far more than the first.** No-auth saves you ten seconds; memory decides whether the agent has continuity at all. Without it you get a smarter chat box that starts from zero every time. That is why it comes before "which model".

---

### Step 5 · the AI Mobile Use module

**What**: module `agent_mobile_use_0.8.6_fluidcloud` (package `com.agent.mobileuse`), upstream [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android) (MIT).

It does three things; miss one and the form factor is incomplete:

| Capability | Component | What you see |
|---|---|---|
| Tile entry | quick-settings tile | one tap in the control centre opens the console |
| Status capsule | `GlowService` + capsule renderer | persistent in the status bar, tap to expand into a paged card |
| Virtual display | `vd_server` | the agent works on a secondary display; your main screen stays yours |

**Install**:

1. Module manager → "install from local" → pick the module zip.
2. **Do not reboot immediately.** Start the service by hand once and confirm it runs:

```sh
su -c 'am start-service com.agent.mobileuse/.GlowService' 2>&1 | head -3
```

3. Only after the service shows as running, add the tile in settings.

**The trap: rebooting right after install can hit an unfinished first-run init.** Order is install → start once by hand → verify → then reboot.

**Verify**:

```sh
dumpsys activity services com.agent.mobileuse | grep -c "ServiceRecord"
```

Greater than 0 means the service registered.

---

### Step 6 · wire it into boot

All three pieces run by hand now — but **one reboot clears all of it**. This step chains them.

**It goes on the host side, never inside the chroot.** A daemon inside the chroot dies with the mount namespace and takes `/dev` with it (see §5).

```sh
# /data/adb/service.d/start-ai-host.sh
#!/system/bin/sh

ROOTFS="/data/Ubuntu"          # must match the real path from step 1
DSH_PORT=3080

log() { echo "[$(date '+%F %T')] $*" >> /data/local/tmp/ai-host.log; }

# wait until the chroot is actually mounted — never gamble with sleep
i=0
while [ $i -lt 60 ]; do
  [ -d "$ROOTFS/usr/bin" ] && grep -q "$ROOTFS/proc" /proc/mounts && break
  i=$((i+1)); sleep 2
done

# idempotent: if dsh already runs, do not start a second one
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

**Three hard requirements** (§5 expands on these — repeated here because this script gets edited and broken all the time):

1. **Idempotent** — check liveness first, or two `dsh` instances fight for 3080
2. **Self-waiting** — the chroot is not mounted at boot; `sleep 5` is a gamble
3. **Self-logging with rotation** — a month unattended fills the partition

**Verify (this step needs a reboot)**:

```sh
reboot
# after a minute, reconnect:
ss -ltnp | grep 3080
cat /data/local/tmp/ai-host.log
```

Log shows `dsh started` and the port is listening — autostart works.

**Critical: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run.** A tidy subdirectory is a tidy way to never start.

---

### Steps 7–8

Coexistence tuning is §4, the acceptance checklist is §6. Both done, and the device is ready to be a daily phone.

---

### One-shot check

Once everything is installed, run this to see whether the whole thing hangs together:

```sh
echo "=== chroot ==="        ; grep -c "$ROOTFS" /proc/mounts
echo "=== node ==="          ; nsenter -t 1 -m -- chroot "$ROOTFS" /usr/local/bin/node -v 2>/dev/null
echo "=== dsh listener ==="  ; ss -ltnp 2>/dev/null | grep 3080
echo "=== dsh process ==="   ; ps -A 2>/dev/null | grep -c "[d]sh --profile"
echo "=== mobileuse ==="     ; dumpsys activity services com.agent.mobileuse 2>/dev/null | grep -c ServiceRecord
echo "=== autostart ==="     ; ls -l /data/adb/service.d/*.sh 2>/dev/null
```

Six lines, all with sensible output, means the chain is wired. Any empty line sends you back to that step.

---

## Build notes

Section 0 comes before all of it.

> **The walkthrough above is the manual; this section is the reasoning.** Where the flow breaks, and why the trade-offs are what they are.

### 0. Build on a spare — then it becomes the daily phone

The goal, stated up front: **done properly, this ends as a stable, safe, daily-driver device** — payments, QR scans, banking, contacts, chat, all of it, on the phone you actually carry. The OnePlus Ace 6T documented here replaced its predecessor once the tuning in §4 and the acceptance checklist were both done. It is now the only phone in use.

The **build phase** and the **run phase** are different things:

- **Build phase**: root, modules, mount changes, watchdog — this is experimenting on a device that can brick. One wrong move costs you your contacts and chat history. So build on a spare; leave the daily driver untouched.
- **Run phase**: once the three coexistence decisions in §4 are done and the acceptance checklist passes, the device is back to being a normal daily phone. That is when it belongs in your pocket.

**The device documented here**: a OnePlus Ace 6T, used as the spare during build and tuning, then used as a daily phone afterwards.

Concretely:

- Walk the whole recovery chain on the spare phone once — flashing, fastboot, unbrick. A phone you can un-brick yourself is a spare phone; anything less is your daily driver with extra steps.
- Never put anything you cannot lose on it: no primary account, not the sole second-factor device.
- Write the recovery steps down before you start (unbrick package, fastboot commands, key combos). You will not be in the mood to search for them while staring at a black screen.

**The device documented here**

| Item | Value |
|---|---|
| Model | **OnePlus Ace 6T** |
| Role | **spare unit, dedicated test device** — no daily comms, no payment apps |
| OS | ColorOS (OPPO family) |
| Root | KernelSU family (SukiSU branch), kernel level |

**Other brands: adapt, don't copy**

The specifics here bind to three things that are OPPO-family. On another brand all three change:

| Capability | OPPO family (this doc) | Other brands |
|---|---|---|
| Status capsule | Fluid Cloud | Xiaomi/Redmi = Focus Notifications; vivo/iQOO = Atomic Notifications; Huawei/Honor = Live Window; Samsung = Now Bar. **Different APIs, no common layer** |
| Module manager | KernelSU family (SukiSU / ReSukiSU / APatch compatible) | Magisk uses the same commands but different paths and SELinux policy; some custom ROMs disable `service.d` |
| Autostart timing | kernel `service.d`, runs early | some devices add vendor service override ordering — verify the execution point on hardware |

**How to adapt**

Do not hunt for a generic guide — there is none. Probe in this order:

1. **Can it be rooted at all?** Is the model's kernel source available, is there an existing GKI or third-party kernel build. If not, stop.
2. **Can the capsule be taken over?** Inspect one capsule notification and test whether a third-party app can register one. If not, drop to tile + web console — you lose one entry point, not the system.
3. **Does autostart work?** If `service.d` does nothing, move to an `init.d` equivalent, or fall back to a foreground service app (at the cost of battery life and keep-alive complexity).

**Do not contort the device to match this document.** Tile opens the console, browser reaches 3080, a new session remembers last week's decisions — those three working is the form factor. Whether the capsule is called Fluid Cloud, and what the APK is named, does not affect the core.

### 1. Two host-side modules

This layer needs two components, with non-overlapping jobs:

| Component | Upstream | Role |
|---|---|---|
| **Ubuntu Chroot** v4.x | module manager | full ARM64 Linux userspace; start/stop/backup/boot autostart |
| **AI Mobile Use** (`agent_mobile_use_0.8.6_fluidcloud`) | `guzhou079-arch/deepseek-harness-android` (contains vd_server, GlowService, ToolMain) | console-as-a-service, tile entry, status capsule, virtual display |

The package name is `com.agent.mobileuse`; the module file is `agent_mobile_use_0.8.6_fluidcloud`. The directory name you see in the manager depends on whoever packaged it — on this device it was renamed to `harness_fluid_cloud_unified`, so `MODDIR` in the watchdog script must follow it or template restoration silently fails.

Three entry points:

- **Quick-setting tile** — one tap in the control centre opens the console
- **Status-bar capsule** — persistent service state, tap to open; a paged reply card surfaces while the agent works
- **Virtual display** — the agent drives target apps on an isolated secondary display; your main screen stays yours

**They ship together.** chroot owns the userspace; the shell owns entry points and launch ordering. Either one alone is broken.

The upstream has been modified here. On this device `com.agent.mobileuse` is the **interaction infrastructure**: watchdog, su bridge, web window, capsule, virtual disk all belong to it, so occasional screen takeover is by design, not a bug. The flip side matters just as much: **the agent must never grab the main screen via adb or accessibility.** One is the host component acting on its own; the other is the agent overstepping.

### 2. Installing DSH inside the chroot

With the chroot up, install Node.js 22 inside it, then:

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

`--no-open` is not optional. There is no default browser to launch from inside a phone chroot; without it, startup blocks on the attempt.

The console binds to `127.0.0.1` only. Reach it from the phone's own browser at `http://127.0.0.1:3080`, or straight through the tile or capsule.

### 3. Two plugins to install first

| Plugin | Purpose |
|---|---|
| **dsh-local-no-auth** | skip repeated login on loopback only |
| **dsh-mnemon** | three-tier memory: runtime injection → documents → long-term store |

**dsh-local-no-auth only makes sense while bound to `127.0.0.1`.** The day you enable public binding, disable it first — otherwise anyone on the subnet can drive your agent.

The second one matters far more than which model you pick. It decides whether today's session still knows what you decided last week. It is the most overlooked layer here, and the one that changes the experience most.

Restart `dsh --profile web` after installing. Liveness check: a new session's system prompt should contain the runtime memory snapshot section. If it is missing, the plugin is not loaded.

### 4. Coexistence tuning

This is the first wall you hit.

The stock Ubuntu Chroot module is built for a clean install: one fixed path, one generic mount set, one standard authorization route. Fine for a single-machine experiment. Once the phone is a **working station**, two conflicts appear:

- **Module upgrades vs. data ownership** — data sits inside the module directory and gets overwritten on upgrade; backups cannot be separated out
- **Commodity apps with integrity baselines** — many apps treat "known path / known mount signature / known authorization artifact" as the environment baseline, and refuse to start when the baseline does not match

The other half is not "apps being hostile" — they judge by their own baseline. The only side you can change is yours.

#### 4.1 Decouple data from the module directory

**The reason**: the module directory is code; `rootfs` is data. Bundling them means upgrades destroy data, backups require whole-module copies, and multiple instances become impossible.

```sh
# 1) stop services — chroot first, then the watchdog, or it restarts the chroot
<module-manager> stop

# 2) migrate rootfs, preserving ownership and permissions
mkdir -p /data/ws
mv /data/adb/ubuntu-chroot/rootfs /data/ws/rootfs

# 3) change every hard-coded reference — this is the step people skip
grep -rn "ubuntu-chroot/rootfs" /data/adb/service.d /data/adb/modules

# 4) start and verify the mount points at the new path
<module-manager> start
mount | grep /data/ws/rootfs
```

**Step 3 is the one people skip.** The path is not only in the module's own `chroot.sh` — watchdogs, autostart scripts and backup scripts each hardcode their own copy. `grep -rn` the whole thing before moving. Miss one and the service comes up with half its features dead.

**A side effect, not a technique**: after the move, runtime data no longer sits at the one location everyone installs to. You were moving it anyway for maintainability; the baseline mismatch simply stops happening as a consequence.

**Rollback**: `mv` it back, restore the paths, restart. Stateless, reversible at any point.

#### 4.2 Narrow the authorization surface

**The reason**: a generic `su` binary on the host is an unaudited root entry point for every process on the device — any app that finds it can elevate, and you cannot reconstruct who did. Replace it with a dedicated bridge and the authorization surface collapses to one channel: loggable, attributable, switchable. This is ordinary least-privilege.

| Point | How |
|---|---|
| Single entry | only the bridge elevates; no generic `su` on PATH |
| Caller trust | the bridge validates callers by package name and signature |
| Full audit | timestamp, caller, command and result per elevation |
| Kill switch | one switch cuts all elevation, no uninstall needed |
| Least capability | expose only the actions you need (run command, read/write file), never a full shell |

In practice: a resident service holds root and listens on a local socket or `127.0.0.1` only; clients call it instead of `su -c`. The bridge is kept alive the same way as §4.3.

**Note**: the bridge's allowlist is a security boundary, not a convenience setting. Opening it to "any caller" hands back the entire surface you just narrowed.

#### 4.3 Service-mode autostart

**The reason**: manual taps, foreground keep-alive and "restart every N minutes" are not autostart — one reboot clears all of it. The kernel's service directory runs earliest and depends on no app.

```sh
# placed here; init runs it at boot with no app involved
/data/adb/service.d/<your-name>.sh
chmod 755 /data/adb/service.d/<your-name>.sh
```

Three hard requirements:

1. **Idempotent** — check liveness, then start. Something may already be running (started by hand, or survived from last boot); blindly starting another gives two instances fighting for the port.
2. **Self-waiting** — the chroot is not mounted yet at boot. Poll for readiness; never `sleep 5` and hope.
3. **Self-logging with rotation** — a month unattended will fill the partition.

**Directory gotcha**: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run. A tidy subdirectory layout is a tidy way to never start. Put it at the top level, or leave a forwarder there.

**Order matters**: 4.1 (path), then 4.3 (autostart), finally 4.2 (authorization). Reverse it and you will find yourself with no usable channel to edit the first two.

**You own the consequences.** These three touch the boot chain and the authorization chain; the failure mode is "does not boot" or "nothing starts". Back up first, verify each step, and do not change all three at once.

### 5. Writing the watchdog

Keep-alive cannot be "restart it every N minutes". The watchdog in this setup (`bin/watchdog.sh`, host-side guard) has already paid for these lessons:

**Architectural rule: zero daemons inside the chroot.** All autostart, keep-alive, liveness checks and mount repairs run on the Android side, entering via `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s`. A daemon living inside the chroot dies with the mount namespace — and takes `/dev` with it.

**Single-instance lock via `mkdir`, never a pidfile.** A stale pidfile survives reboot; the PID gets reused; `kill -0` succeeds; the next instance concludes "already running" and exits — leaving nothing watching anything. `mkdir` is atomic: exactly one process can create it. When seizing an expired lock, the `trap` must remove only your own lock, or the old instance deletes the new instance's lock and a third one walks in. Three concurrent watchdogs have actually happened, each spawning its own services.

**Never run bare `pgrep -f` for liveness.** The pattern matches its own process. Read `/proc/$pid/cmdline`, or use the `[b]in/watchdog.sh` bracket trick to dodge self-matching.

**Mount repair must walk every namespace.** A DSH started manually from a terminal lives outside the holder's namespace; repairing only the holder repairs nothing. Check the holder, the node listening on 3080, and every `dsh --profile` process — fix whichever is unhealthy. Wrap each `mount` in `timeout 5`, or one hung namespace freezes the whole sweep.

**Rotate your own logs.** Above 512 KB keep the last 500 lines. A month of unattended running will fill the partition otherwise.

#### The holder: an unbound mount-namespace keeper

"The system killed my chroot" is not mysticism; it is one Linux rule: **a mount namespace is held by processes, and when the last reference goes, the kernel unmounts it.** So whichever terminal launched the chroot holds its mounts hostage — close that terminal (exit adb, the terminal app gets reclaimed, SSH drops), the terminal's process group dies with its children, and the bind-mounted `/proc` `/dev` `/sys` vanish on the spot. The environment is not dead — it is crippled: processes still run, `/dev/null` is gone, nothing can be written.

**The fix: give the mount namespace a dedicated keeper that no terminal owns:**

```sh
# after the chroot is up, park a forever-pending, session-detached process inside its mount ns
setsid /data/adb/ubuntu-chroot/bin/busybox sleep infinity &
echo $! > /data/adb/ubuntu-chroot/holder.pid
```

This one line does three things:

1. **`sleep infinity` never returns** — the process parks forever, giving the namespace a reference that never exits on its own.
2. **`setsid` detaches it from any controlling terminal** — it belongs to no terminal's process group. Terminals close; it does not care.
3. **Its parent is init (ppid=1)** — it sits outside Android's app-process management. The system reclaims apps by process group; a root busybox adopted by init is not on that path.

**Measured, live, on this device:**

```sh
$ ps -A | grep busybox
 1971 ?    00:00:00 busybox          # ← holder: cmdline = "busybox sleep infinity", ppid=1

$ awk '{print "ppid:",$4}' /proc/1971/stat
ppid: 1

# who holds the chroot's mounts? only it:
$ grep -l "ubuntu-chroot/rootfs" /proc/*/mounts
/proc/1971/mounts
```

**Liveness must survive pid reuse.** If the holder dies and the pid gets recycled, checking only the number in `holder.pid` still passes `kill -0` — you believe the holder lives while the pid now belongs to an unrelated process. Four checks, all required:

| # | Check | What it prevents |
|---|---|---|
| 1 | `/proc/$pid` exists | process gone |
| 2 | `comm` = `busybox` | pid reused by another program |
| 3 | `cmdline` contains `sleep infinity` | busybox, but not the holder |
| 4 | `readlink /proc/$pid/root` = `/` | in the Android root, not inside the chroot |

The fourth is the most overlooked: the holder must stand in the **Android global mount namespace** while holding the chroot's mounts — if the candidate pid is actually a process inside the chroot, `nsenter` enters the wrong namespace and every subsequent "repair" lands on the wrong environment.

**Two disciplines that came with this, both from real incidents:**

1. **The watchdog itself starts from the Android global ns**, via `nsenter -t 1 -m -- setsid sh bin/watchdog.sh` — a daemon living inside the chroot dies with the chroot's mounts, and then nothing restarts the chroot.
2. **Mount repair never unmounts.** One `umount -l /dev` in the wrong namespace swaps the mounts of a healthy environment (or the Android global one), and running java/node instantly lose `/dev/null`. This device once showed "either the gateway or DSH refuses to autostart" for exactly this reason — the repair had landed on a stale namespace.

**One test suffices: close every terminal, and the chroot survives.**

```sh
# once up, exit/kill every adb shell and terminal app, then:
$ ps -A | grep "sleep infinity"     # holder still there
$ ss -ltnp | grep 3080              # DSH still listening
```

If the holder is gone while 3080 still listens, your chroot is still riding on some terminal's process group, and it will be crippled the moment that terminal dies.


### 6. Acceptance checklist

- the tile opens the console in one tap; the capsule shows service state
- the phone browser reaches `127.0.0.1:3080` without re-authenticating
- close it, open a new session, and last week's decisions come back
- everyday apps and in-chroot builds coexist without interrupting each other
- the finance apps you actually use start and work normally (verify each one yourself; if not, go back to §4)
- ten minutes screen-off drops back to milliwatt idle
- unplug, reboot, and the whole chain comes up with no manual taps

---

## FAQ

**Why not a PC?**

It is not either/or. The phone handles presence, judgement and confirmation; **heavy work goes to the desktop** — builds, compilation, GPU inference, batch jobs — and the artefacts come back for verification. Two resident instances calling each other's tools are covered in "Distributed agent interlink".

**What has to be strung between two machines?**

An encrypted overlay plus four channels: the task channel (dispatch and return), the MCP bridge (capabilities as tools), SSH (a human back door, consoles forwarded), and port forwards. Plus two rules: bind the tunnel interface only, and connect only your own devices.

**How is this different from commercial "AI phones"?**

Commercial AI phones ship a vendor-stationed feature: capability bounded by OTA, memory in vendor cloud, amnesia on shutdown. In this form factor the AI is the resident operator: system-level authority, local exportable memory, survival independent of any vendor.

**Can this be replicated?**

Yes. The build walkthrough above is the full path: host module layer → chroot → coexistence tuning → virtual display → web console → model onboarding. Every step is public knowledge; the hard part is integration and maintenance discipline.

---

## Live evidence

This is documentation, so here are live readings taken from the machine itself — not diagrams, but reproducible command output.

**Captured**: `2026-12-08T00:32:27+08:00` (Asia/Shanghai)

| Item | Reading | Command |
|---|---|---|
| Kernel | `6.12.38-android16-5` | `uname -r` |
| Console listener | `LISTEN 127.0.0.1:3080  pid=22906 (node)` | `ss -ltnp \| grep 3080` |
| Agent uptime | `PID 22906  ELAPSED 02:55:38  RSS 726884 KB` | `ps -o pid,etime,rss,comm -p 22906` |
| Host memory | `total 15141 MB  used 10336 MB  available 4804 MB` | `free -m` |
| Battery | `current_now=406  voltage_now=4250000 µV  capacity=86%  health=Good` | `cat /sys/class/power_supply/battery/*` |
| Storage | `218G total  102G avail  54% used` | `df -h /` |

How to read this:

- The console listens on **loopback only**. That is live `ss` output, not a config example — no other device on the LAN can reach 3080.
- Agent RSS is roughly 710 MB with **02:55:38 of continuous elapsed time** — no mid-run restart, so the keep-alive chain works.
- `current_now=406` is a raw interface value; its unit (µA or mA) varies by kernel implementation. This document does **not** convert it to watts, because a fabricated wattage is worse than no number. Run the same command on your own device and compare.
- `capacity=86% / health=Good` describes battery health only; it says nothing about software state.

**Reproducing this.** Every row above runs on your own device. Your numbers will differ — model, load, battery age — but the **shape** should match: 3080 bound to loopback only, a resident agent process, continuous battery readings, storage headroom. If the shape is wrong, something in the chain is not wired.

**On whether this is real.** I am not going to prove anything with screenshots — screenshots can be edited, text can be invented. There is exactly one way to verify this stack: **build it on your own device.** The table above exists only as a reference baseline — if this form factor really runs on a OnePlus Ace 6T, its readings look like this.

---

## A recorded run

Beyond the text, there is a roughly **two-minute** screen recording ([watch it](docs/video/demo-virtual-display.mp4)) covering two things:

1. **How the environment looks to detection tools** — running a common environment checker (Momo and similar) against this device to see what it reports.
2. **The agent opening a reading app on the virtual display** — the main screen stays untouched throughout; the work happens on the secondary one.

**What it shows**

| Proves | Does not prove |
|---|---|
| The checker runs and the device is usable | that every check passes (results vary by tool and version) |
| The agent really drives a real app on the virtual display | that every app behaves this way (some refuse secondary displays) |
| The main screen stays untouched throughout | that it is fast (see below) |

**On speed, honestly**

**Opening that reading app is slow.** Not because "the model is thinking" — every layer costs:

| Stage | Cost |
|---|---|
| Cold-starting the target app | seconds to tens of seconds depending on app size |
| Screenshot per step | composing and encoding one virtual display |
| Perception | UI-tree dump or OCR, a few hundred ms each |
| Injection | the tap plus waiting for the UI to settle |
| **Chained** | "launch → find entry → tap in" can be a dozen round trips |

**So it suits "I do not want to do this myself right now", not "do it within three seconds".** A practiced human taps through in five seconds; the agent takes tens. What you save is attention, not time.

**Why only one clip**

Two minutes is enough to show the chain works; it is nowhere near enough to prove the whole chain is stable across dozens of apps and hundreds of runs. **The clip says "this is not a paper design" — not "accept it on these grounds".**

**What was done to it**

The original is 77 MB; committing that makes every clone carry it. Two things were done:

- **Recompressed to 2.5 MB.** The source was 83 fps (screen recorders emit high frame rates); at 15 fps the file is a thirtieth of the size and the on-screen text is still legible.
- **Kernel identifiers masked.** The clip briefly shows a kernel version and kernel commit hash — fingerprints that can be traced back to a specific build. Those are covered.

## On links and sharing

This section explains why links are handed out sparingly.

**Repository home pages, not direct package links.** Every module points at its GitHub repo and the reader downloads from Releases themselves. Two reasons: direct links rot with every version, and walking through the Releases page shows the version and update history — checking the publish date before installing beats debugging after.

**Only the author's own repositories.** Every link points at the original author's or upstream project's home page. No re-hosting, no mirrors, no "all-in-one packs", no redistribution in any form.

**This repository ships no executable tools.** Only documentation and screenshots — the commands are in the prose, and readers run them on their own devices. Every reader therefore gets the author's current release rather than a snapshot I happened to pack on some day.

**Before installing, check for yourself:**

- whether the repository's license permits the use you have in mind
- the date of the last commit (untouched for a year? verify on the spare first)
- what the install script actually does (`cat customize.sh` / `service.sh` — takes two minutes)

**Last thing: none of this is mandatory to copy.** Swap the module, swap the port, swap the autostart mechanism. Only three things must survive: the chroot runs, 3080 listens on loopback, and reopening a session still remembers what you did today. Everything else is better adapted to your own device than copied verbatim.

---

## Contact

**Use Issues first.** Questions, errors and suggestions belong in [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues) — publicly searchable, so the next person with the same problem finds the answer and nobody answers twice.

Direct contact:

| Channel | Value |
|---|---|
| QQ group | `1080174640` |

State your question when you join — "you there?" gets ignored. The group is for this form factor only; ads and recruiting get removed.

**Scope**: technical discussion of this form factor only — module choices, chroot mounts, watchdog design, DSH configuration, cross-brand adaptation.

**Not offered**: no commissioned builds, no custom work, no finished devices for sale, no accounts or subscriptions. Whatever you install, buy or subscribe to, get it through official channels.

**One warning**: do not build on your daily phone — build first, verify, then switch over. The end state is a daily-driver device, but **usability is tuned, not installed**. Any step going wrong mid-way costs whatever is on the only phone you have. Finish the checklist on the spare first, then talk about replacing.

---

## License

CC BY-NC-SA 4.0 (documentation)

Full text in [LICENSE](LICENSE).
