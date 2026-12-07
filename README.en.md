# Mobile AI Host

**I turned a OnePlus into an AI-capable Linux workstation — and now it is the only phone I carry.**

> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

[简体中文](README.md) | **English** | [日本語](README.ja.md) | [한국어](README.ko.md) | [Русский](README.ru.md)

This repository documents the architecture and criteria of this self-built setup — documentation only, no executable tools.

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

```
┌─────────────────────────────────────────────┐
│              Android (rooted)                │
│  ┌───────────────────────────────────────┐  │
│  │         Ubuntu chroot (ARM64)         │  │
│  │                                       │  │
│  │  ┌─────────┐   ┌──────────────────┐  │  │
│  │  │ Agent   │──▶│  Tool layer      │  │  │
│  │  │ runtime │   │  (MCP, etc.)     │  │  │
│  │  └────┬────┘   └──────────────────┘  │  │
│  │       │                                │  │
│  │  ┌────▼────┐   ┌──────────────────┐  │  │
│  │  │ Memory  │◀──│  Model gateways  │  │  │
│  │  │ 3 tiers │   │  (local, multi)  │  │  │
│  │  └─────────┘   └──────────────────┘  │  │
│  │                                       │  │
│  │  Toolchain: Ghidra · jadx · …         │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Layer responsibilities

| Layer | Components | What it does |
|---|---|---|
| Host | rooted Android, kernel-level root | shell and syscalls |
| OS | Ubuntu chroot (real chroot, not proot) | full Linux userspace |
| Agent | agent runtime + tool-call protocol | plan, execute, verify |
| Memory | 3 tiers: runtime injection → documents → long-term store | cross-session continuity |
| Models | local aggregation gateway, multi-source | model freedom, swappable |

---

## Key design decisions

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

---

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

## Build notes

Section 0 comes before all of it.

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

Form-factor freedom: orchestrate when compute is short, remote in when the screen is small. The host in your pocket is more often present than the one on your desk.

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
| Kernel | `6.12.38-android16-5-g8c67d4274c0a-ab14275539-4k` | `uname -r` |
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
