# 스마트폰 AI 호스트 / Mobile AI Host

**원플러스 한 대를 AI가 도는 Linux 워크스테이션으로 바꿨습니다 — 지금은 이것이 유일한 스마트폰입니다.**

**I turned a OnePlus into an AI-capable Linux workstation — and now it is the only phone I carry.**

> 루팅한 Android 스마트폰에서 완전한 Ubuntu chroot, AI 에이전트 런타임, 로컬 메모리 계층을 함께 돌립니다.
> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

[简体中文](README.md) | [English](README.en.md) | [日本語](README.ja.md) | **한국어** | [Русский](README.ru.md)

이 저장소는 이 자체 구축 구성의 아키텍처와 판단 기준을 기록한 문서입니다. 실행 가능한 도구는 포함하지 않습니다.

---

## 목차 / Contents

### 1 · 무엇인가 / What it is

| # | Section | In one line |
|---|---|---|
| 1 | ['진짜 AI 스마트폰'인가](#무엇이-진짜-ai-스마트폰인가--what-makes-a-phone-a-real-ai-phone) | 검증 가능한 네 가지 기준 |
| 2 | [아키텍처](#아키텍처--architecture) | 모든 구성 요소를 한 장에 |
| 3 | [핵심 설계 결정](#핵심-설계-결정--key-design-decisions) | 왜 그런 선택인가 |
| 4 | [이 구성으로 할 수 있는 것](#이-구성으로-할-수-있는-것--what-this-form-factor-can-do) | 할 수 있는 것 목록 |

### 2 · 무엇을 하는가 / What you do with it

| # | Section | In one line |
|---|---|---|
| 5 | [가상 디스플레이: 당신은 영상, AI는 배달](#가상-디스플레이-당신은-영상-ai는-보조-화면에서-배달을-시킵니다--the-virtual-display-you-watch-videos-it-orders-food) | 당신은 영상, AI는 보조 화면에서 |
| 6 | [가상 화면을 디버그 샌드박스로](#가상-화면을-디버그-샌드박스로--the-virtual-display-as-a-debug-sandbox) | 메인 화면을 점유하지 않는 디버깅 |
| 7 | [원격 제어](#원격-제어-스마트폰이-곧-휴대용-운영-단말--remote-control-the-phone-as-a-pocket-ops-terminal) | 공유기·서버·NAS |
| 8 | [데스크톱 agent와의 협업](#데스크톱-agent와의-협업--cooperating-with-a-desktop-agent) | 침대에서 돌린다 |
| 9 | [다중 기기 harness 협업: 서로에게 작업 넘기기](#다중-기기-harness-협업-서로에게-작업-넘기기--multi-device-harness-cooperation-dispatching-work-to-each-other) | LAN이 달라도 넘길 수 있음 |
| 10 | [분산 에이전트 연동: 원격 연산·네 채널·MCP 도구 브리지](#분산-에이전트-연동-원격-연산네-채널mcp-도구-브리지--distributed-agent-interlink-remote-compute-four-channels-and-an-mcp-bridge) | 상주 인스턴스 두 대 사이의 양방향 |

### 3 · 어떻게 만드는가 / How to build it

| # | Section | In one line |
|---|---|---|
| 11 | [호스트 공존 설계](#호스트-공존-설계--host-coexistence-design) | 일상 기기로 만들기 |
| 12 | [실측 소비전력](#실측-소비전력--measured-power-profile) | 상황별 전류 |
| 13 | [대가(솔직하게)](#대가솔직하게--the-costs-honest) | 솔직한 측면 |
| 14 | [조립 절차](#조립-절차--build-walkthrough) | 여덟 단계 골격 |
| 15 | [전체 배포 절차](#전체-배포-절차--full-deployment-walkthrough) | 검증 명령이 붙은 0에서 1 |
| 16 | [조립 절차 상세](#조립-절차-상세--build-notes) | 각 단계에서 막히는 곳 |

### 4 · 참고 / Reference

| # | Section | In one line |
|---|---|---|
| 17 | [FAQ](#faq) | 자주 나오는 네 질문 |
| 18 | [실측 증거](#실측-증거--live-evidence) | 이 기기의 실측값 |
| 19 | [실측 영상](#실측-영상--a-recorded-run) | 움직이는 증거: 검출 환경 + 가상 화면 실앱 |
| 20 | [링크와 공유에 대하여](#링크와-공유에-대하여--on-links-and-sharing) | 링크를 절제하는 이유 |
| 21 | [연락](#연락--contact) | Issues 우선 |

---

## 무엇이 '진짜 AI 스마트폰'인가 / What makes a phone a *real* AI phone?

마케팅 문구가 아니라 검증 가능한 네 가지 기준으로 봅니다.

| # | 기준 / Criterion | 의미 / Meaning |
|---|---|---|
| 1 | **시스템 수준의 실행 권한 / System-level agency** | AI가 root 셸을 통해 파일·프로세스·서비스를 직접 다룹니다. UI 탭 시뮬레이션이 아닙니다 / The AI acts through a root shell — files, processes, services — not by simulating taps on a UI |
| 2 | **꺼낼 수 있는 영속 메모리 / Exportable persistent memory** | 메모리가 로컬 디스크에 있고 통째로 옮길 수 있습니다. 벤더 클라우드에 갇혀 있지 않습니다 / Memory lives on local disk and can be packaged and moved, not locked inside a vendor cloud |
| 3 | **자기 수리 / Self-repair** | AI가 자신의 실행 환경 고장(의존성, 패치, 서비스 재시작)을 진단하고 고칩니다 / The AI can diagnose and fix faults in its own runtime: dependencies, patches, service restarts |
| 4 | **벤더 독립 / Vendor independence** | 단일 벤더의 존속에 의존하지 않습니다. 하드웨어를 바꿔도 구성 전체가 따라갑니다 / The stack outlives any single vendor; hardware can be swapped and the whole thing moves with you |

이 문서의 기기는 네 가지를 모두 만족합니다.

---

## 아키텍처 / Architecture

두 장으로 나눠 봅니다: **먼저 폰 한 대 안에 무엇이 있는지, 다음에 여러 기기가 어떻게 연결되는지.**

### 그림 1 · 단일 기기 / Diagram 1 · one phone

```
                          당신                          
              메인 화면 · 타일 · 상태 캡슐              
                           │                            
                           ▼                            
┌──────────────────────────────────────────────────────┐
│  Android (rooted)                                    │
│                                                      │
│  가상 화면  ← AI가 여기서 앱을 조작                  │
│  타일 / 캡슐  ← 콘솔 진입점                          │
│  service.d + 워치독  ← chroot 유지                   │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │  Ubuntu chroot (ARM64)                         │  │
│  │                                                │  │
│  │    인식                                        │  │
│  │     UI 트리 → OCR → 시각 모델                  │  │
│  │                                                │  │
│  │    DSH Web :3080                               │  │
│  │     ├── 메모리  런타임 / 문서 / 장기           │  │
│  │     ├── 툴체인  Ghidra·jadx·frida              │  │
│  │     └── 모델 게이트웨이 :<gw-a> :<gw-b>        │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**이 그림이 답하는 것은 "한 대로 무엇을 할 수 있나".** 3단 구성: 호스트가 권한을 주고, chroot가 완전한 Linux를 제공하며, DSH가 그 안에서 일합니다. 가상 화면이 agent 전용 작업대가 되어 메인 화면을 점유하지 않습니다.

**This answers "what can one phone do".**

### 그림 2 · 다중 기기 / Diagram 2 · several machines

```
                 스마트폰                 
        ┌────────────────────────────────┐
        │ DSH      :3080                 │
        │ 모델 게이트웨이 :<gw-a> :<gw-b>│
        └────────────┬───────────────────┘
                     │
            EasyTier 오버레이             
             10.<a>.<b>.0/24              
      양방향: 어느 쪽이든 호출 가능       
                     │
   ┌─────────┬─────────┬──────────┬──────┐
   │         │         │          │      │
     공유기     서버     데스크톱    NAS
       :GW                  :GW    미검증
             (노드 추가 가능)             
```

**이 그림이 답하는 것은 "이 기기들이 어떻게 협력하나".** 세 가지:

**This answers "how these machines cooperate".** Three points:

1. **그려진 것은 폰 시점이고 실제 토폴로지는 mesh.** 임의의 두 노드가 직접 닿습니다 — 별 모양은 읽기 쉽게 하려는 것뿐.
2. **양방향.** 폰은 공유기·서버·데스크톱을 부르고, 데스크톱은 폰의 게이트웨이를 부릅니다. 방향은 그 순간 누가 무엇을 필요로 하는지로 정해지고, "호스트/클라이언트" 구분은 없습니다.
3. **모델은 다른 길.** 기기 간은 오버레이, 모델 요청은 각자 공인 API로. 두 길은 섞이지 않습니다.

> **그림의 `:<gw-a>`, `:<gw-b>`, `10.<a>.<b>` 는 자리표시자입니다.** 포트와 세그먼트는 설정에서 직접 정하는 것이며, 양쪽이 일치하면 무엇이든 됩니다. 본문에서 가린 이유는 실제 포트와 세그먼트가 환경 지문이기 때문입니다 — 독자에게 참고 가치가 없고, 대조에 쓰일 수 있습니다.

### 그림 3 · 상주하는 두 인스턴스의 네 채널 / Diagram 3 · four channels between two resident instances

```
C · 스마트폰 (상주, 당신과 함께)
├─ 도구    로컬 조작 · 가상 화면 · 캡처
├─ 모델    게이트웨이 :<gw-a> :<gw-b>
└─ 메모리  런타임 / 문서 / 장기 저장소
        │
        │  1  오버레이 (암호화 · 홀 펀칭/릴레이 · 고정 주소)
        │  2  SSH + 포트 포워딩 (사람이 들어가는 뒷문, 콘솔 상호)
        │  3  태스크 채널 (token 헤더 · 스레드 재사용 · 결과)
        │  4  MCP 도구 브리지 (능력을 tools로 · 산출물은 HTTP)
        │
        │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
        │
W · 데스크톱 (상주, 연산)
├─ 도구    빌드 · GPU · 대용량 파일 · 트랜스코딩
├─ 모델    로컬 모델 (선택)
└─ 메모리  세 계층 (C와 독립)
```

**이 그림이 답하는 것은 "두 상자 사이에 실제로 무엇이 있나"입니다.** **C = 스마트폰 쪽 상주 인스턴스, W = 데스크톱 쪽 상주 인스턴스**; 1~4는 서로 경쟁하는 네 가지 설계가 아니라 한 링크 위의 네 가지 능력입니다 — 자세한 내용은 「분산 에이전트 연동」 절에 있습니다.

**W 쪽의 「로컬 모델 (선택)」은 데스크톱도 자체 모델 서비스를 둘 수 있다는 뜻입니다(포트 표기는 구성에 따름). C 쪽의 두 게이트웨이는 앞서 쓴 표기를 그대로 씁니다.** 양쪽 모두 게이트웨이를 둘 수 있다 — 이것이 "어느 쪽 할당량이 편한지로 고른다"는 의미입니다.

### 세 장을 이어 보기 / Joining the three

| 원하는 것 / You want | 어느 그림 / Which | 관련 구성 요소 / Components |
|---|---|---|
| 폰 단독 작업(배달, 스크립트) | 그림 1 | 가상 화면 + DSH + 인지 스택 |
| 폰이 다른 기기를 구동(운영, 투입) | 그림 2·바깥 | EasyTier + SSH / agent 프로토콜 |
| 다른 기기가 폰의 모델 할당량 사용 | 그림 2·안쪽 | EasyTier + 게이트웨이 :<gw-a> / :<gw-b> |
| 폰과 데스크톱이 하나의 긴 작업 | 둘 다 | 그림 1이 판단, 그림 2가 연산 |
| 상주 인스턴스 두 대가 서로의 도구를 호출(연동과 MCP) | 그림 3 | 오버레이 + SSH + 태스크 채널 + MCP 브리지 |

### 계층별 역할 / Layer responsibilities

| 계층 / Layer | 구성 요소 / Components | 역할 / What it does |
|---|---|---|
| 접근 계층 / Access | 메인 화면 + 퀵 설정 타일 + 상태 캡슐 | 당신이 보고 들어가는 창구 / what you see and enter through |
| 호스트 / Host | 루팅한 Android + 커널 root + 가상 화면 | 셸, 시스템 콜, 독립 보조 화면 / shell, syscalls, isolated secondary display |
| OS | Ubuntu chroot (진짜 chroot, proot 아님) | 완전한 Linux 유저랜드 / full Linux userspace |
| 에이전트 / Agent | 런타임 + 도구 호출 + 인지 스택 | 계획·실행·검증·화면 보기 / plan, execute, verify, see the UI |
| 메모리 / Memory | 3계층: 런타임 주입 → 문서 → 장기 | 세션 간 연속성 / cross-session continuity |
| 네트워크 / Network | **EasyTier 오버레이** | 흩어진 자체 기기를 하나의 고정 세그먼트로 / pull your devices into one fixed subnet |
| 원격 / Remote | 공유기·서버·데스크톱 DSH·NAS | 관리되고, 호출되고, 협업하는 대상 / managed, invoked, cooperated with |
| 모델 / Models | 로컬 집계 게이트웨이, 다중 소스 | 모델 자유와 교체 / model freedom, swappable |

**네트워크 계층의 위치에 주목하세요.** 그것은 폰 안의 한 계층이 아니라 **폰이 밖으로 뻗는 팔**입니다. 없으면 고성능 단일 기기, 있으면 제어면이 됩니다.

**Note where the network layer sits.** It is not a layer inside the phone — it is **the arm the phone extends outward**.

---

## 핵심 설계 결정 / Key design decisions

### proot 대신 진짜 chroot를 쓰는 이유 / Why a real chroot, not proot?

- **성능**: proot은 ptrace로 개입하므로 I/O와 프로세스 생성에 5~10배 오버헤드가 붙습니다. 진짜 chroot는 시스템 콜을 직접 호출합니다.
- **Performance**: proot intercepts through ptrace, adding 5–10× overhead on I/O and process creation. A real chroot makes direct syscalls.
- **전체 툴체인이 돕니다**: JVM(Ghidra), Node.js 22, Gradle, Rust 타깃 — proot 아래에서는 아예 뜨지 않거나 쓸 수 없을 만큼 느립니다.
- **The full toolchain runs**: JVM (Ghidra), Node.js 22, Gradle, Rust targets — under proot these either refuse to start or run too slowly to be usable.

### 메모리를 계층화하는 이유 / Why tiered memory?

1. **런타임 계층 / Runtime tier** — 매 턴 주입되는 간결한 사실(상한 10 KB)로 핫 컨텍스트를 항상 새롭게 유지 / Compact facts injected every turn (10 KB cap), keeping hot context fresh
2. **문서 계층 / Document tier** — 완성된 설계와 조사를 필요할 때 검색 / Full-length designs and research, retrieved on demand
3. **장기 계층 / Long-term tier** — 증거와 이력을 의미 기반으로 회수 / Evidence and history, semantic recall

### 자기 수리 사례 / Self-repair example

모델 게이트웨이가 스트림을 떨어뜨리기 시작했습니다. AI가 원인을 추적해, 업스트림 SSE 오류 코드가 '소프트 레이트 리밋' 범주로 매핑되지 않아 재시도 로직이 데이터 소스를 바꾸지 않는다는 점을 찾아냈습니다. 해당 줄을 고치고, 다시 빌드하고, 검증했습니다. 사람은 개입하지 않았습니다.

---

### 왜 포트 포워딩이 아니라 오버레이인가 / Why an overlay, not port forwarding

전통적 원격 관리는 공유기에서 포트를 열고 공인 트래픽을 안쪽으로 끌어들입니다. 가정 회선에서는 세 가지 난점이 있습니다: **고정 공인 주소가 없음**, **통신사의 다중 주소 변환**, **포트를 열 때마다 노출면이 늘어남**.

오버레이는 셋을 동시에 없앱니다: 각 기기가 **절대 변하지 않는 가상 주소**를 갖고, 공인 포트가 필요 없으며, 노드끼리 직접 홀펀칭하고 안 될 때만 중계합니다. 대가는 소프트웨어 하나, 설정 하나가 늘어나는 것. 사는 것은 "어느 네트워크에 있든 주소는 이것"입니다.

### 왜 한 대가 단말과 제어기를 겸할 수 있는가 / Why one phone can be both terminal and controller

분업이 **지연 요구**로 잘려 있기 때문입니다. 손에서 하는 판단은 초 단위(결제할까, 이 결과가 맞나), 무거운 작업은 분~시간 단위(컴파일, 분류, 스캔). 전자는 손에 있어야 하고, 후자는 망 위 어느 기계로도 갈 수 있습니다.

그래서 그림의 "당신"이 그 자리에 있습니다: **판단은 사람에게 남고, 실행만 아래로 흐릅니다.**

## 이 구성으로 할 수 있는 것 / What this form factor can do

- **리버스 엔지니어링 전 과정을 기기 안에서 완결** — 언팩 → 디컴파일 → 패치 → 재서명 → 검증
- **Full reverse-engineering loop closed on-device** — unpack → decompile → patch → re-sign → verify
- **서비스 편성과 상시 유지** — 다중 프로세스 감독, 부팅 자동 기동, 장애 자동 복구
- **Service orchestration and keep-alive** — multi-process supervision, boot autostart, crash recovery
- **세션을 넘는 작업 기억** — 오늘의 세션이 지난주의 결정과 그 배경의 교훈을 기억합니다
- **Cross-session working memory** — today's session remembers last week's decisions and the lessons behind them
- **가상 화면에서의 병행 작업** — 메인 화면에서 영상이나 게임을 하면서 AI가 보조 화면에서 배달을 시킵니다. 두 화면은 간섭하지 않습니다(다음 절에서 상세히)
- **Parallel operation on a virtual display** — you scroll videos or play a game on the main screen while the agent orders food on the secondary one
- **가상 화면을 디버그 샌드박스로** — hook, 캡처, 대상 앱 분석이 모두 보조 화면에서. 메인 화면은 그대로, 크래시가 나도 하던 일을 멈추지 않습니다
- **A virtual display as a debug sandbox** — hooks, traffic capture and analysis run on the secondary screen while the main one stays yours
- **여러 기기의 harness 상호 파견** — 여러 대가 각자 agent를 돌리고, 작업을 그대로 넘기면 결과가 돌아옵니다. **같은 LAN이 아니어도 성립**
- **Multi-device harness dispatch** — several machines each run an agent; a job is handed over and the result comes back, **without requiring the same LAN**

---

## 가상 디스플레이: 당신은 영상, AI는 보조 화면에서 배달을 시킵니다 / The virtual display: you watch videos, it orders food

이 구성에서 가장 오해받고 가장 값진 능력입니다. **"AI가 화면을 빼앗아 대신 일한다"가 아니라, "또 하나의 화면에 또 한 명의 조작자가 있다"**는 뜻입니다.

### 두 화면이 간섭하지 않는 이유 / Why two screens do not interfere

Android의 가상 디스플레이는 **독립된 Display 인스턴스**로, 자체 합성과 자체 터치 주입 경로를 가집니다. 핵심은 두 가지:

| 단계 / Stage | 메인 화면 / Main | 가상 화면 / Virtual |
|---|---|---|
| 합성 / composition | 패널로 출력 | 독립 displayId, 버퍼로 합성, 화면에 안 나옴 |
| 터치 주입 / injection | `input -d 0` | `input -d <displayId>`, 그 화면에만 전달 |
| 앱 인지 / app awareness | 정상 | 자기가 다른 화면에 있음을 알 뿐, 메인 화면은 못 봄 |

즉 메인 화면에서 영상을 보거나 게임을 해도, AI가 보조 화면에서 탭하는 동안 **그 터치 이벤트는 메인 화면의 입력 큐에 들어가지 않습니다**. 전면 앱은 누군가 뭔가를 누르고 있다는 것조차 모릅니다.

```sh
# 현재 디스플레이와 displayId 확인
dumpsys display | grep -E "mDisplayId|DisplayDeviceInfo" | head
```

### 인지의 네 단계: 싼 것부터 / Perception: four tiers, cheap to expensive

AI는 먼저 픽셀을 보지 않습니다. 네 단계를 차례로 밟고, **싼 단계로 되면 비싼 단계는 쓰지 않습니다**:

| 단계 / Tier | 수단 / Method | 크기 / Size | 적용 범위 / Coverage |
|---|---|---|---|
| 1 | **컨트롤 트리** — `dump_ui`로 text / resource-id / content-desc / bounds를 받아 규칙으로 매칭 | 0 | 표준 위젯, 가장 빠르고 정확 |
| 2 | **OCR** — rapidocr(PaddleOCR의 ONNX판), 중국어 줄 단위 인식에 강함 | 약 3.5 MB | 자체绘制 UI, 이미지 속 글자 |
| 3 | **아이콘 검출** — OmniParser int8, bbox만 주고 의미는 없음 | 요청 시 | 글자 없는 아이콘 버튼 |
| 4 | **의미 정합** — Florence-2 int8 | 약 262 MB | 1~3으로 못 정할 때의 마지막 수단 |

**1~3을 합쳐 약 3.5 MB, UI 조작의 90% 이상을 커버합니다.** 4는 기본으로 로드하지 않고, 필요할 때만 단발로 올려 작업 직후 해제합니다.

**Tiers 1–3 together are about 3.5 MB and cover over 90% of UI interactions.** Tier 4 is loaded per task and unloaded immediately after.

이것이 폰에서 도는 이유입니다: **대부분의 시간 동안 모델은 돌지 않고, 트리만 읽고 있습니다.**

### 모델의 수명 주기: 왜 상주하지 않는가 / Model lifecycle: why nothing stays resident

앞 단락에서 "4단계는 기본으로 로드하지 않는다"고 썼습니다. **이 한 가지가 이 방식이 폰에서 성립하는 진짜 이유**이며, 따로 설명할 가치가 있습니다.

#### 로드 전 네 개의 관문 / Four gates before loading

모델은 "누르면 바로 쓰는" 물건이 아닙니다. 로드할 때마다 순서대로 검증하고, 하나라도 통과하지 못하면 `model_unavailable`을 반환하며 **규칙과 OCR 경로로 되돌아갑니다**. 작업은 멈추지 않습니다.

| 관문 / Gate | 검증 / Check | 실패 시 / On failure |
|---|---|---|
| 1 | 매니페스트 해시 / manifest hash | 로드 거부, 손상 보고 |
| 2 | 공유 라이브러리 해석 / libs resolve | 로드 거부, 의존성 부족 보고 |
| 3 | 가용 메모리 ≥ 1800 MB | 로드 거부, 시스템 OOM 회피 |
| 4 | 모델 디렉터리 읽기 전용 | 로드 거부, 실행 중 변조 방지 |

세 번째 관문이 핵심입니다: **메모리가 부족하면 로드하지 않는다. 로드한 뒤 시스템에 죽는 것이 아니라.** 후자는 메인 화면의 프로세스를 무작위로 죽이지만, 전자는 단순한 성능 저하 반환값입니다.

#### 언로드는 여섯 단계, 하나도 생략 불가 / Six unload steps, none skippable

시각 호출이 끝날 때마다 — 성공·실패·중단·타임아웃 모두 — 같은 절차를 밟습니다:

1. 가중치 매핑 해제(`munmap` / 백엔드 release)
2. KV 캐시 비우기
3. 추론 프로세스/스레드 그룹 파괴(`SIGTERM` → 3초 → `SIGKILL`)
4. GPU / OpenCL / NPU / HTP 핸들 닫기
5. `malloc_trim(0)`으로 힙 반환
6. `/proc/meminfo`의 전후 가용 메모리 비교

**왜 여섯 개 전부인가.** 프로세스만 kill하면 GPU/OpenCL 핸들이 남습니다. 가중치만 munmap하면 스레드가 살아 있습니다. KV 캐시를 비우지 않으면 다음 로드가 오염된 상태에서 시작합니다. **어느 하나를 건너뛰면 증상은 "언로드했는데 메모리가 안 돌아온다"** — 12~16 GB 폰에서는 치명적입니다. 64 GB가 아닙니다.

**Why all six.** Skip any step and the symptom is "unloaded but memory never came back" — fatal on a phone with 12–16 GB, not 64.

#### 누수 판정과 차단 / How leaks are detected and contained

| 판정 / Criterion | 임계값 / Threshold | 동작 / Action |
|---|---|---|
| 언로드 전후 가용 메모리 차 | ≤ 8%(약 110 MB) | 정상 |
| 초과 | > 8% | `backend_leak` 기록, 감사 로그 |
| 연속 | 3회 | 해당 백엔드 비활성화, 수동 복구까지 |

**세 번이면 차단. "한 번 더 해보자"가 아닙니다.** 차단 상태는 `state/audit/backend_disabled.json`에 기록되고, 이후 그 백엔드의 `load`는 `model_unavailable`을 반환합니다. 손으로 이 파일을 지울 때까지 계속됩니다. 누수하는 백엔드를 계속 호출하면 결국 기기의 가용 메모리를 다 먹습니다. 그때 망가지는 것은 agent가 아니라 당신이 쓰고 있던 다른 앱입니다.

**Three strikes and the backend is cut off.**

#### 30초 보험은 시스템 워치독이 아니다 / The 30-second backstop is not the system watchdog

비정상적으로 언로드되지 않았을 때, 스킬이 스스로 Python 자식 프로세스를 띄워 **30초 유휴 시 강제 언로드**합니다:

```bash
$SK/scripts/runner.py watchdog --idle-timeout 30   # load 시 기동, unload 후 종료
```

시스템 저메모리 킬러(LMK)에 기대지 않고, 사용자가 직접 백그라운드를 정리하는 것도 전제하지 않습니다 — **놀면 스스로 돌려주는 것이 최적화가 아니라 계약의 일부**입니다.

**이름을 혼동하면 디버깅할 곳을 잘못 잡습니다:**

**The name must not be confused — otherwise you will debug the wrong thing:**

| 구성 요소 / Component | 무엇인가 / What | 담당 / Scope |
|---|---|---|
| **idle-reaper**(이 프로젝트) | 스킬이 띄우는 Python 자식 프로세스. PID는 `state/lock/watchdog.pid` | "모델이 놀면 언로드"만 |
| **`bin/watchdog.sh`**(모듈) | Android 모듈의 시스템 워치독 | chroot 자동 기동 |

둘은 **서로 호출하지도, 서로 수정하지도 않습니다**. 스킬은 시스템 워치독을 건드리지 않고, 시스템 워치독은 스킬의 존재를 모릅니다. 혼동하면 메모리 문제를 조사할 때 엉뚱한 로그를 엽니다.

#### 모델이 없어도 동작한다 / It still works with no model at all

가장 많이 간과되는 성질: **모델 미설치·미로드·로드 실패여도 스킬은 완전히 쓸 수 있습니다.** 규칙과 OCR로 돌아가 작업은 완료되고, 복잡한 아이콘 버튼을 놓칠 수 있을 뿐입니다.

즉 "모델 설치"는 **강화이지 전제 조건이 아닙니다**. 그래서 앞에서 "앞 세 층이 90%를 커버"라고 썼습니다. 남은 10%를 위해 262 MB를 들일 가치가 있는가 — 대부분의 답은 "아니오"이고, 그것이 기본 구성의 모습입니다.

### 배달 한 건의 전체 경로 / One food order, step by step

```
당신: "늘 먹던 닭고기 덮밥 하나"
  ↓
① 배달 앱을 가상 화면에서 띄운다 (메인 화면 아님)
   am start --display <id> ...
  ↓
② 스크린샷(screencap -d <id>), 긴 변을 ≤1280으로 축소
   원본 1264×2800 → 577×1280, scale ≈ 2.19
  ↓
③ 인지: dump_ui로 "검색창" 탐색 → 적중, 그대로 사용
  ↓
④ 주입: input -d <id> tap <x*scale> <y*scale>
  ↓
⑤ 음식명 입력 → 목록 첫 항목 탭 → 장바구니 → 결제로
  ↓
⑥ 결제 화면에서 멈추고 스크린샷을 보냄
```

**되돌릴 수 없는 단계는 사람에게 남깁니다.** 결제 버튼은 AI가 누르지 않습니다. 화면을 그대로 두고, 당신이 넘어가서 확인하고 직접 누릅니다.

**Keep the irreversible step human.** The agent should not press "pay".

### 성능과 대가(솔직하게) / Performance and cost (honest)

| 항목 / Item | 실측 / Measured | 비고 / Note |
|---|---|---|
| 동작 1회 / per action | 0.5~3초 | 촬영 + 인식 + 주입. 트리 적중이 가장 빠르고 모델 사용이 가장 느림 |
| 추가 소비전력 / extra power | 분명히 증가 | 두 화면 동시 합성으로 GPU 부하가 거의 배 |
| 메모리 / memory | 상주 약 3.5 MB, 4단계 시 +262 MB | 해제 후 8% 이내로 돌아와야 하며, 3연속 시 차단 |
| 발열 / heat | 십여 분이면 확실히 따뜻해짐 | 이중 합성의 물리적 비용이며 소프트웨어 결함이 아님 |

**빠르지 않습니다.** 배달 한 건에 30초~1분 30초, 페이지 복잡도와 이미지 로딩에 좌우됩니다. "지금 손이 안 되니 맡긴다"에는 맞고, "3초 안에 따낸다"에는 맞지 않습니다.

**It is not fast.** A full order takes thirty seconds to a minute and a half.

### 쓰지 말아야 할 용도 / What not to use it for

- **초 단위로 경쟁하는 상황**(한정 판매, 티켓 오픈 등) — 플랫폼에 불공정하고, 자동화에 맡길 일도 아닙니다
- **밀리초 응답이 필요한 게임 조작** — 같은 이유
- **결제·송금·비밀번호 변경** — 되돌릴 수 없는 동작은 자동화에 넘기지 않습니다
- **리스크 관리가 엄격한 금융 UI** — 일부 앱은 보조 화면을 감지해 실행을 거부합니다

### 경계: 메인 화면은 엿보지 않습니다 / Boundary: it never peeks at your main screen

구현에 두 가지 강한 제약이 박혀 있습니다:

1. **`target_display`는 호출 측이 지정하고 스킬은 읽기만 합니다.** 지정이 없으면 아무것도 하지 않고, 어느 화면인지 스스로 추측하지 않습니다.
2. **상주 접근성 서비스 금지.** 트리는 단계마다 한 번만 덤프하고 쓰고 나면 해제합니다. 모든 화면을 계속 지켜보는 백그라운드 프로세스는 남기지 않습니다.

둘을 합치면: **보이는 것은 당신이 명시적으로 향한 화면과 앱뿐입니다.** 메인 화면의 채팅·은행·사진은 애초에 시야에 들어오지 않습니다.

---
#### 반드시 알아야 할 함정: 시작이 조용히 메인 화면으로 떨어짐

이 기기에서 실제로 일어난 사고이며, **대상 앱이 정말로 사용자 폰에 나타났습니다.** 따로 절을 둘 가치가 있습니다.

**증상**: `am start --display <id>` 는 display id가 무효여도 오류를 내지 않습니다. 종료 코드도 경고도 없이 **Activity를 메인 화면에 띄웁니다.** 뒤에서 도는 줄 알았는데 이미 사용자 눈앞에 나와 있습니다.

**위험한 이유**: 이 명령은 보통 무인으로 실행됩니다. 사용자가 회의 중이거나 결제 중이거나 게임 중일 수 있는데, 화면이 앱에 의해 덮입니다.

**유일하게 확실한 방법**은 시작 전후로 검증하는 것입니다. "명령이 반환됨"과 "실제로 대상 화면에 있음"을 서로 다른 사실로 다룹니다:

```sh
# ① 시작 전: 대상 display가 존재하고 0(메인)이 아님을 확인
dumpsys SurfaceFlinger --display-id | grep -E "Display [0-9]+"
#    id는 실재하고 1 이상이어야 함

# ② 시작
am start --display <id> -n <pkg>/.<Activity>

# ③ 시작 후: 두 경로로 검증
dumpsys activity activities | grep -A3 "Display #<id>"
#    대상 화면의 top activity가 대상 패키지여야 함
dumpsys activity activities | grep -A3 "Display #0"
#    메인 화면의 top이 대상 패키지가 **아니어야** 함

# ④ 패키지가 display 0에 있으면:
am force-stop <pkg>        # 즉시 회수
```

**네 가지 판정, 하나라도 빠지면 성공이 아닙니다:**

| # | 검사 / Check | 실패의 의미 / What failure means |
|---|---|---|
| 1 | display id 실재 및 ≥1 | id 무효, `am start`가 메인으로 떨어짐 |
| 2 | 대상 화면 top == 대상 패키지 | 시작 안 됨, 또는 다른 곳 |
| 3 | 메인 화면 top ≠ 대상 패키지 | **사용자 앞으로 유출**, 즉시 force-stop |
| 4 | 대상 프로세스 생존 | 시작 직후 크래시 |

**그래서 `am start --display`를 스크립트에 그대로 쓰지 마세요.** 이 기기에서는 실행 래퍼로 감싸 위 네 가지를 한 함수에서 돌리고, 하나라도 통과하지 못하면 롤백 후 오류를 냅니다. 손으로 칠 때는 사람이 알아채지만, 스크립트에 들어간 순간 아무도 출력을 읽지 않습니다.

**So do not put `am start --display` straight into a script.**


## 가상 화면을 디버그 샌드박스로 / The virtual display as a debug sandbox

배달은 입문 예제입니다. 이 구성의 진짜 가치는 여기에 있습니다: **"앱을 디버깅하는 일"과 "폰을 쓰는 일"을 완전히 분리할 수 있다**는 것.

**경계를 먼저 적습니다: 이 장의 모든 작업은 자신이 소유하거나 명시적으로 허가받은 기기와 앱에서만 합니다 — 자신의 빌드, 자신의 계정.**

### 왜 가상 화면이 적합한가 / Why the virtual display is the right place

전통적 디버깅의 어려움은 기술이 아니라 **상호 중단**입니다. 대상 앱을 보는 동안 다른 일을 못 하고, 앱이 죽으면 메인 화면이 깜빡이고, hook 도중 전화가 오면 세션이 끊깁니다.

가상 화면으로 옮기면 그 충돌이 전부 사라집니다:

| 충돌 / Conflict | 메인 화면 / Main | 가상 화면 / Virtual |
|---|---|---|
| 화면 점유 / occupancy | 대상 앱이 화면을 다 씀 | 보조 화면으로 출력, 메인은 완전히 자유 |
| 크래시 영향 / crash | 메인이 죽고 런처로 | 보조가 재구성, 메인은 모름 |
| 당신의 조작 / input | 건드리면 간섭 | 영상도 게임도 메시지도 가능 |
| 터치 주입 / injection | 당신 입력과 경쟁 | `-d <id>` 독립 경로, 경쟁 없음 |

**이유는 배달 절과 같습니다**: 가상 화면은 독립 Display이고, 입력 이벤트는 displayId를 지니고 교차하지 않는 두 큐를 지납니다.

**Same reason as the food-ordering section**: a virtual display is an independent Display; input events travel two queues that never intersect.

### hook 경로 / The hook chain

Frida가 붙는 대상은 **프로세스**이며 화면이 아닙니다. 그래서 둘은 자연히 분리됩니다 — 프로세스는 가상 화면에서 돌고, hook은 이쪽에서 겁니다.

```sh
# ① 기기에서 frida-server 기동 (버전이 클라이언트와 맞지 않으면 attach 실패)
su -c '/data/local/tmp/frida-server -l 127.0.0.1:27042 &'

# ② 버전 확인. 다르면 먼저 맞추고 진행
frida --version
su -c '/data/local/tmp/frida-server --version'
```

**이 도구들은 대개 미리 설치되어 있지 않습니다. 스크립트 쓰기 전에 확인하세요.**

**These tools are usually not pre-installed — check before you script anything:**

```sh
command -v frida tshark mitmproxy tcpdump    # 비어 있는 것은 설치/푸시
```

- `frida`와 `frida-server` 둘 다 필요하고 **버전이 일치**해야 함(이 기기 실측 17.24.2 / android-arm64)
- `tshark`: chroot 안에서 `apt install -y tshark`
- `tcpdump`: Android에는 보통 없음. aarch64 정적 바이너리를 `/data/local/tmp`로 push 후 `chmod 755`
- `mitmproxy`: chroot 안에서 `pipx install mitmproxy` 또는 `apt install mitmproxy`

```sh
# ③ 대상 앱을 가상 화면에서 실행 (메인 화면 아님)
am start --display <displayId> -n com.target.app/.MainActivity

# ④ 화면이 뜨면 프로세스명으로 attach
frida -U -n com.target.app -l /root/hooks/trace.js
```

**왜 spawn이 아니라 attach인가.** `frida -f`는 기본 디스플레이에서 프로세스를 spawn하므로 메인 화면으로 돌아갑니다. 먼저 `am start --display`로 배치한 뒤 이름으로 attach하면 화면 귀속이 통제됩니다.

**Why attach, not spawn.** `frida -f` spawns on the default display, putting you right back on the main screen.

**이른 시점 hook의 공백.** attach는 프로세스 시작과 스크립트 로드 사이에 틈이 있어, 최초기 초기화(패커, 인증서 검증, 리스크 SDK)가 이미 끝났을 수 있습니다. 그것을 잡으려면 spawn이 필요하고, 이는 메인 화면을 감수하거나 기본 디스플레이를 따로 바꾸는 것을 뜻합니다.

**The early-hook window.** With attach there is a gap; catching the earliest init requires spawn.

### 캡처 경로 / The capture chain

두 갈래이고, "실시간으로 평문을 볼 필요가 있는가"로 고릅니다.

**경로 A · pcap 오프라인 분석** (가장 저침습, 앱의 프록시 설정을 건드리지 않음)

**Path A · offline pcap analysis** — least invasive.

```sh
# tcpdump는 Android에 보통 없음. aarch64 정적판을 push
adb push tcpdump-arm64 /data/local/tmp/tcpdump
adb shell su -c 'chmod 755 /data/local/tmp/tcpdump'

# 기기에서 캡처 (root 필요)
su -c '/data/local/tmp/tcpdump -i any -n -s 0 -w /data/local/tmp/cap.pcap'

# chroot 안에서 분석. 기기 밖으로 내보내지 않음
apt install -y tshark
tshark -r /data/local/tmp/cap.pcap -Y "http.request" -T fields \
  -e http.host -e http.request.uri | head -50
```

pcap은 `/data/local/tmp`에 떨어지고 chroot에서 그대로 읽힙니다 — `adb pull` 왕복이 필요 없습니다.

**경로 B · chroot 안 프록시로 실시간 평문 확인**

chroot는 Android와 **네트워크 네임스페이스를 공유**하므로, chroot에서 8080을 열면 기기의 앱은 프록시를 `127.0.0.1:8080`으로 지정하는 것만으로 붙습니다. 포트 포워딩 불필요.

```sh
# chroot 안
mitmproxy -p 8080 --set confdir=/root/.mitmproxy
```

그다음 두 가지: **CA를 시스템 신뢰 영역에 넣기**(Android 7부터 사용자 인증서를 신뢰하지 않으므로 `/system/etc/security/cacerts`에 `<hash>.0`로 배치. `/system`을 remount하는 것보다 모듈 경유가 안전), 그리고 **인증서 고정(pinning) 대응** — 제대로 된 앱은 대부분 pinning을 하므로 프록시를 세우면 인증서 오류가 나는 것은 설계대로이고 설정 실수가 아닙니다. 평문을 보려면 그 검증 지점에 대한 hook이 필요하고, 구체적 스크립트는 대상 앱 구현에 달려 있습니다.

### 셋을 동시에 돌릴 때의 비용 / Running all three at once

| 자원 / Resource | 증가분 / Extra | 비고 / Note |
|---|---|---|
| CPU | 뚜렷함 | 게임이 이미 여러 코어를 쓰고 hook과 복호화가 겹침 |
| 메모리 / memory | 수백 MB~ | 게임 + 대상 앱 + frida-server + 분석 도구 |
| 발열 / heat | 금방 뜨거워짐 | 세 부하 동시. 방열이 물리적 한계 |
| 배터리 / battery | 빠르게 소모 | 이 용도는 전원 연결 권장 |

**동시에 가능하지만 오래 하지는 마세요.** 실제 사용법: 대상 앱을 가상 화면에 둔 채(정적이고 메모리만 사용) 메인 화면에서 자기 일을 합니다. hook 출력을 보고 싶을 때만 넘어가서 보고, 보면 돌아옵니다.

**You can do it all at once; you should not do it for hours.**

### agent가 자동화할 수 있는 범위 / How far the agent can automate this

| 가능 / Can | 불가 / Cannot |
|---|---|
| 대상 앱을 지정 디스플레이에 실행 | "이 검증을 patch해야 하는가"를 판단 |
| frida-server 기동/정지와 버전 확인 | 패커가 남은 상태에서 분석 가능한 코드로 복원(별개 과제) |
| 준비된 스크립트를 걸고 출력을 모아 보고서화 | 한 번에 안 걸렸을 때 새로운 수를 발명 |
| 캡처, 필터링, 의심 호스트 나열 | 어느 호스트가 "원래 보내면 안 되는지" 판단 |
| 크래시 후 재기동, 같은 절차 재실행 | 매번 재현을 보장(타이밍 의존은 원래 보장 안 됨) |

**경계는 "조작"이 아니라 "판단"에 있습니다.** 조작은 자동화되지만 판단은 안 됩니다 — 이번에 무엇을 찾는지 그것은 모릅니다.

**The boundary is judgment, not operation.**

### 하나의 강한 제약 / One hard rule

**`target_display`는 당신이 지정합니다.** agent가 "어느 화면이 대상인지" 추측하지 않고, 지정하지 않은 화면을 읽지도 않습니다. 이것은 구현에 박힌 제약이며 제안이 아닙니다.

**You specify `target_display`.** The agent does not guess, and does not read any UI you have not pointed it at.

---
## 원격 제어: 스마트폰이 곧 휴대용 운영 단말 / Remote control: the phone as a pocket ops terminal

지금까지는 "스마트폰 안에서 무슨 일이 일어나는가"였습니다. 이 절은 한 걸음 밖으로 나갑니다: **스마트폰은 더 이상 단말이 아니라, 직접 운영하는 모든 기계로 들어가는 입구입니다.**

### 왜 먼저 네트워크 계층이 필요한가 / Why you need a network layer first

자기 공유기, 서버, NAS를 원격 관리하려면 현실에 부딪힙니다: **같은 네트워크에 있지 않습니다.** 가정 회선에 고정 공인 주소는 거의 없고, 통신사가 다중 주소 변환을 하기도 하며, 폰은 하루 종일 셀룰러와 남의 Wi-Fi를 오갑니다.

전통적 답은 공유기의 포트 포워딩이지만, 고정 주소가 없으면 어디로 보낼까요. 그래서 **오버레이 네트워크**가 필요합니다 — 서로 다른 네트워크에 흩어진 기기를 하나의 가상 서브넷으로 끌어들이고, 각자 변하지 않는 주소를 갖게 합니다.

### EasyTier: 탈중앙 오버레이 / EasyTier: decentralised overlay

이 문서는 [EasyTier](https://github.com/EasyTier/EasyTier)(Rust 구현, **LGPL-3.0**, 15k+ star, 현재도 활발)를 씁니다. 이유는 셋: **중앙 노드가 없음** — 노드끼리 직접 홀펀칭하고 안 되면 중계; **단일 바이너리** — `easytier-core` 하나로 돌아 폰 chroot에 넣기 쉬움; **크로스 플랫폼** — 공유기·서버·데스크톱·폰이 같은 프로토콜.

**라이선스 주의**: LGPL-3.0은 자유로운 사용과 수정을 허용하지만, 수정 후 **재배포**하면 LGPL에 따라 해당 소스를 제공해야 합니다. 개인 사용에는 영향이 없습니다. 남에게 배포하기 전에 조항을 읽으세요.

이 기기 실측 상태(가상 주소는 서브넷으로 마스킹):

```sh
easytier-cli node
```

| 항목 / Item | 값 / Reading |
|---|---|
| 가상 주소 / virtual IP | `10.<a>.<b>.x/24` (기본 서브넷) |
| 호스트명 / hostname | `Chroot` |
| 피어 수 / peers | 8+ |
| 대기 / listeners | `tcp/udp 11010`, `wg 11011` |
| NAT 유형 / NAT type | `PortRestricted` |

**이 기기는 클라이언트이면서 중계 후보입니다.** 모든 노드가 같은 포트를 열고, 먼저 연결된 쪽이 나머지를 전달합니다. 서버/클라이언트 역할 구분은 없고 위상적 거리만 있습니다.

**This device is simultaneously a client and a relay candidate.**

설정은 `/etc/easytier/config.toml`에 있고 의도적으로 단순합니다:

```toml
instance_name = "<node-name>"
hostname      = "<node-name>"
dhcp = false                     # 고정 가상 주소. DHCP 안 씀

[[peer]]
uri = "tcp://<other-node>:11010"   # 알려진 피어 최소 하나. 나머지는 발견에 맡김
```

**왜 DHCP를 끄는가.** 원하는 건 절대 변하지 않는 주소이고, `~/.ssh/config`에 적기 위한 것입니다. DHCP 할당은 움직이고, 움직일 때마다 설정을 고쳐야 합니다.

**Why disable DHCP.** You want an address that never changes.

### 키를 어디에 두고 어떻게 쓰는가 / Where the key lives

오버레이는 "도달"만 해결합니다. "진입"은 SSH 키가 해결합니다.

```sh
# 개인키는 chroot 안. 권한은 600. 아니면 ssh가 거부한다
chmod 600 ~/.ssh/id_ed25519

# 별칭으로 접속. 명령줄에 주소를 쓰지 않는다
ssh <router-alias>
ssh <server-alias>
```

`~/.ssh/config`의 각 별칭이 가상 주소를 가리킵니다:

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

**세 가지 강한 규칙 / Three hard rules**

1. **개인키는 기기 밖으로 나가지 않는다.** chroot의 `~/.ssh/`, 권한 600. 복사하지 않고, 자신에게 보내지 않고, 동기화 폴더에 두지 않습니다.
2. **주소가 아니라 별칭으로.** 기기나 세그먼트가 바뀌어도 `~/.ssh/config` 한 줄만 고치면 되고, 스크립트와 agent 스킬은 건드리지 않습니다.
3. **`from=`을 쓸 수 있으면 쓴다.** `authorized_keys`에서 발신 주소를 제한해 두면 키를 잃어도 아무 데서나 즉시 쓰이지 않습니다.

2. **Aliases, not addresses.**

### 실제 용도(마스킹) / What it is actually used for (redacted)

아래는 모두 이 기기에서의 실제 용도이며, 주소와 기기 식별자는 가렸습니다:

| 상황 / Scenario | 무엇을 / What |
|---|---|
| **공유기 설정** | 포트 포워딩 변경, 연결 상태 확인, 서비스 재시작. 귀가도 벤더 클라우드도 불필요 |
| **서버 운영** | 생존 확인, 로그 수집, 프로세스 재시작, 패키지 설치 |
| **자체 서비스** | 게이트웨이, 패널, 정기 작업. 모두 이 망 안에 있고 폰에서 직접 닿음 |
| **기기 간 파일** | `scp` / `rsync`가 두 가상 주소 사이를 오가고 제3자를 거치지 않음 |
| **CI나 백업** | 폰의 산출물을 정기적으로 서버로, 또는 그 반대로 |

**이것이 형태에 중요한 이유.** agent가 조작할 수 있는 것이 이 폰뿐이 아닙니다 — 공유기에 SSH해 설정을 바꾸고, 서버에서 서비스를 재시작합니다. **폰은 "단말"에서 "제어면"으로 변하고**, 손에 있는 것은 주머니 크기 한 대뿐입니다.

**Why this matters.** **The phone turns from a terminal into a control plane.**

### 가정용 NAS / Home NAS

**이 항목은 이 문서에서 실측하지 않았습니다.** 같은 방법의 자연스러운 확장이라 적었을 뿐, 검증되었기 때문이 아닙니다.

**This one is not tested here.**

위 방법으로 추론하면 경로는 이럴 것입니다: NAS에 EasyTier 클라이언트 설치 → 같은 망 참여 → 고정 가상 주소 획득 → `ssh`나 웹 패널로 접근. 어려운 것은 망이 아니라 **NAS의 권한 모델**입니다. 가정용 NAS의 SSH는 기본적으로 꺼져 있는 경우가 많고, 켜도 관리 계정으로 제한되기 마련이며, 그 관리 계정은 자동화에 넘기기 적합하지 않습니다.

> **같은 길은 운영뿐 아니라 작업을 넘기는 데도 쓰입니다.** 다음 절은 agent끼리 어떻게 작업을 주고받는지를 다룹니다 — LAN 밖에서도 똑같이 성립합니다.

### EasyTier 부팅 자동 기동: 실제로 필요한 것

가장 곤란한 것은 "연결이 안 된다"가 아니라 "재부팅 후 안 올라왔는데 사흘 뒤에 알았다"입니다. 여기가 이 기기의 실제 설정입니다.

#### 누가 띄우는가 / Who starts it

**chroot 내부의 서비스 목록입니다. systemd도, 폰 쪽 워치독도 아닙니다.** chroot 안의 모든 서비스(EasyTier, DSH, 게이트웨이…)를 하나의 목록이 담당합니다.

```sh
# /root/chroot-startup.sh 의 해당 항목(구조만)
pidof easytier-core >/dev/null 2>&1 \
  || ip -4 addr show tun0 2>/dev/null | grep -q "<virtual-ip>"
```

생존 판정은 **두 신호**: 프로세스가 있거나, TUN 인터페이스가 기대 주소를 갖거나. 프로세스만 보면 "프로세스는 살아 있는데 터널은 죽은" 상태에 속습니다.

#### 시작 전 반드시 두 가지 / Two things before starting

```sh
# ① TUN 장치 권한 — 없으면 easytier가 모호한 오류로 죽는다
chmod 666 /dev/tun /dev/net/tun 2>/dev/null

# ② 정책 라우트 추가(중요, 아래 설명)
ip rule add to <virtual-subnet> lookup main pref 1000 2>/dev/null
```

**두 번째가 가장 많이 간과됩니다.** Android의 네트워크 관리(netd)가 가상 세그먼트에 기본 라우트를 적용해, "가상 주소로 가는 패킷이 Wi-Fi 기본 게이트웨이로 나갑니다" — 증상은 **터널은 올라왔는데 어떤 피어에도 닿지 않음**.

이 규칙은 재부팅 시 사라지므로 시작할 때마다 다시 넣습니다. 중복 판정으로 멱등하게:

```sh
ip rule show | grep -q "to <virtual-subnet> lookup main" || ip rule add ...
```

#### 로그 상한 / Log cap

기본으로 계속 로그를 써서, 무인으로 몇 달 돌리면 파티션을 채웁니다:

```sh
easytier-core -c <config> \
  --console-log-level off \
  --file-log-level info \
  --file-log-dir <logdir> \
  --file-log-size 5 \
  --file-log-count 1
```

결과: 운용 로그(≤5 MB) + 로테이션 1개(≤5 MB), 상한 10 MB 고정.

**실측으로 밟은 세 가지 함정 / Three measured traps**

| 함정 / Trap | 증상 / Symptom | 해법 / Fix |
|---|---|---|
| 같은 이름의 TOML 필드를 설정 파일에 씀 | 조용히 무시됨 | **CLI 인자만** 유효 |
| `file-log-count = 0` | "보관 안 함"으로 오해. 실제로는 "로테이션 안 함" | `1` 사용 |
| `( nohup ... & )`에서 stdin 미리다이렉트 | 목록이 멈추거나 타임아웃 | `< /dev/null` 필수 |

세 번째가 가장 까다롭습니다. 목록을 `sh -s`로 흘려보내는 방식이면 백그라운드 자식이 파이프 읽기 끝을 물려받아, 바깥이 EOF를 못 받습니다. 증상은 "자동 기동이 안 돌았다"로 보이지만, 실제로는 중간에 멈춰 있습니다.

#### 스위치 하나, 제거 불필요 / A single switch

```sh
touch ~/.easytier_autostart.off    # 자동 기동 끄기
rm ~/.easytier_autostart.off       # 원복
```

설정 파일 한 줄을 주석 처리하는 것보다 확실합니다 — 조사 중에 되돌리는 걸 잊을 일이 없습니다.

### 경계 / Boundaries

- **자기 기기만 연결한다.** 이 망에 들어올 것은 자기 공유기, 자기 서버입니다. 남의 기기를 넣지 말고, 자기 것이 아닌 네트워크를 연결하지 마세요.
- **키 유출은 열린 문.** 주기적으로 교체하고 `authorized_keys`에서 안 쓰는 줄을 지우세요.
- **오버레이는 보안이 아니다.** 도달성은 해결하지만 인증은 SSH의 몫이고, 둘 다 "이 기계 자체에 구멍이 있는가"는 해결하지 않습니다. 패치는 계속 하세요.
- **관리면을 공인에 노출하지 않는다.** 이 방식의 가치는 **공인 포트를 하나도 열지 않아도 된다**는 데 있습니다.

- **Your own devices only.**
- **A leaked key is an open door.**
- **An overlay is not security.**
- **Do not expose the management plane publicly.**

---
### 상호 호출: 누구의 게이트웨이든 어디서든 / Mutual invocation: anyone's gateway, from anywhere

지금까지는 "폰이 남을 부르는" 이야기였습니다. 반대도 성립하며, 그것이 오버레이의 진짜 가치입니다 — **모든 노드가 호출자이면서 피호출자입니다.**

#### 세 방향 / Three directions

| 방향 / Direction | 전형적 용도 / Typical use |
|---|---|
| **폰 → 데스크톱 / 서버** | SSH 운영, 긴 작업 투입, 결과 회수 |
| **데스크톱 → 폰의 게이트웨이** | 책상에서 코드를 쓸 때 모델은 폰의 집계 게이트웨이를 지남(계정은 거기에 설정됨) |
| **폰 / 데스크톱 → 공유기 위 게이트웨이** | 공유기는 상시 가동·저전력. 외출 중에도 집의 할당량을 씁니다 |

#### 왜 의미가 있는가 / Why this matters

**게이트웨이가 추상화하는 것은 "어느 기계"가 아니라 "누구의 계정 할당량"입니다.** 폰에서 설정한 계정은 게이트웨이가 망에서 닿는 한 책상의 데스크톱에서 그대로 쓸 수 있습니다 — 두 번째 로그인도, 두 번째 자격 증명 관리도 필요 없습니다.

**A gateway abstracts "whose account quota", not "which machine".**

반대도 같습니다: 공유기 위 게이트웨이는 24시간 저전력으로 돌아 "집의 공용 장부"에 알맞습니다. 폰은 외출 중에 거기 붙기만 하면 됩니다.

#### 이 기기 실측 포트와 인증 / Measured ports and auth on this device

```
LISTEN  127.0.0.1:3080   ← DSH 콘솔, 루프백만
LISTEN  0.0.0.0:<gw-b>   ← 게이트웨이 A, 전체 IPv4 인터페이스
LISTEN  *:<gw-a>         ← 게이트웨이 B, 전체 인터페이스(IPv6 포함)
```

```sh
# 키 없음과 잘못된 키 모두 거부됨
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:<gw-a>/v1/models
# → 401
```

**구분해야 할 세 가지 / Three things to keep straight**

1. **콘솔(3080)은 루프백만 — 이것이 맞습니다.** agent 전체를 구동할 수 있는 인터페이스이므로 망에 나가면 안 됩니다.
2. **게이트웨이(<gw-a> / <gw-b>)가 전체 인터페이스를 여는 것은 의도적입니다.** 다른 기기에서 불리는 것이 용도입니다.
3. **다만 "전체 인터페이스"는 이 기계에 닿을 수 있는 망이면 어디서든 시도할 수 있다는 뜻입니다.** 그래서 인증은 선택이 아닙니다.

#### 기기 간 호출에 필요한 네 가지 / Four things required

| # | 할 일 / What | 이유 / Why |
|---|---|---|
| 1 | **API Key 검증 켜기**("키 없는 호출" 끄기) | 전체 인터페이스 + 무인증 = 누구나 당신의 할당량을 씀 |
| 2 | **공인망에서 닿지 않는지 확인** | 가상 세그먼트 밖에서 도달할 수 없어야 함 |
| 3 | **클라이언트는 가상 주소 지정**, 예 `http://10.<a>.<b>.<n>:<gw-a>/v1` | 주소 고정, 망이 바뀌어도 설정 불필요 |
| 4 | **호출자마다 별도 키** | 문제 시 특정 가능, 개별 폐기 가능 |

#### 구체적인 분업 / A concrete division of labour

```
공유기 위 게이트웨이(상시 가동·저전력)
   ├─ 집의 모든 기기가 공유
   └─ 외출 중인 폰은 여기로 접속
        │
폰 위 게이트웨이(휴대·최신 계정)
   ├─ 최신 할당량이 필요할 때 데스크톱이 여기로
   └─ 책상의 코드가 여기를 지나므로 재인증 불필요
        │
데스크톱(연산)
   └─ 긴 작업, 컴파일, 배치 — SSH나 agent 프로토콜로 구동
```

**중심은 없습니다.** 온라인인 것을 쓰고, 할당량이 맞는 쪽을 씁니다 — 오버레이와 여러 게이트웨이가 만드는 탄력성이며, 특정 기계가 강해서가 아닙니다.

**There is no centre.** Use whoever is online, whichever account quota fits better.

### 게이트웨이는 어디에 둘까: 라우터인가 스마트폰인가 / Where the gateway lives: router or phone

앞 절은 "어느 노드가 온라인이든 그 노드의 게이트웨이를 쓸 수 있다"고 말했습니다. 그렇다면 **첫 게이트웨이**는 어디에 두어야 할까요? 두 후보 모두 성립합니다 — 라우터와 스마트폰은 보통 집에서 24시간 켜 두는 유이한 기기입니다. 선택은 취향이 아니라 네 가지 제약의 문제입니다.

**The previous section said "whichever node is online, its gateway is usable". So where should the first gateway live? Both candidates work — the router and the phone are usually the only two boxes in a home that stay on around the clock. The choice is not taste; it is four constraints.**

#### 네 가지 판단 기준 / Four constraints

| # | 제약 / Constraint | 라우터 / Router | 스마트폰 / Phone |
|---|---|---|---|
| 1 | **상시 가동과 전력 / uptime and power** | 연중 꺼지지 않고 기기 전체가 5–15 W | 늘 충전 중이거나 큰 배터리로 버팀, 유휴 시 밀리와트 수준 |
| 2 | **여유 자원 / headroom** | 구형은 128–256 MB, 단일 코어 MIPS/ARM — Node 런타임을 올릴 자리가 없음; 최근 ARM64 + 512 MB 이상은 컨테이너가 돎 | 8–16 GB, 일상 사용 후에도 몇 GB가 남음 |
| 3 | **유지보수성 / maintainability** | 런타임과 의존성이 벤더 펌웨어에 묶여 Node/Python 버전이 수년 뒤처짐 | chroot 안에서 apt/npm이 완전히 동작, 무엇이든 설치 가능 |
| 4 | **정전 복구 / power-loss recovery** | 전원이 돌아오면 스스로 기동 — 설정해 두었다면 | 자동 기동 목록이 끌어올림, 수십 초 느림 |

#### 이 구성에서 스마트폰에 두는 이유 / Why this setup hosts it on the phone

솔직히 말하면 **스마트폰이 게이트웨이로 더 나아서가 아니라, 이 라우터가 너무 낡았기 때문입니다.** 남은 메모리로는 수십 MB짜리 상주 프로세스조차 감당하지 못합니다 — 기동하자마자 회수되거나, 아예 돌릴 런타임이 없습니다. 스마트폰에 두는 것은 **하드웨어에 밀려난 선택**이지, 이 형태의 미덕이 아닙니다.

**To be honest: not because a phone makes a better gateway, but because this router is too old.** Its remaining memory cannot hold a resident process of a few tens of MB — it gets reclaimed on start, or there is no runtime that runs at all. Hosting on the phone is a **choice forced by hardware**, not a virtue of the form factor.

스마트폰 쪽의 실측 비용:

| 항목 / Item | 판독값 / Reading |
|---|---|
| 게이트웨이 RSS | 수십 MB |
| 유휴 CPU | < 1%, 요청이 올 때만 깨어남 |
| 기기 전체 유휴 | 밀리와트 수준(전력 절 참조) |
| 배터리의 역할 | 내장 UPS: 짧은 정전에도 서비스가 끊기지 않음 |

대가도 똑같이 솔직하게 적습니다:

| 대가 / Cost | 설명 / Note |
|---|---|
| 유지보수 중단 | 재부팅과 업그레이드가 서비스를 내림; 호출자는 재시도해야 함 |
| 만충 배터리 | 상시 충전은 셀을 늙게 함; 냉각과 충전 정책을 계획할 것 |
| 유지보수 결합 | 업그레이드 주기가 스마트폰과 하나로 묶여 함께 고장 남 |
| 부하 시 발열 | 지속적인 동시 요청은 발열을 키움; 동시성과 로그량을 제한할 것 |

#### 라우터로 옮겨야 할 때 / When to move it to the router

- 집의 기기가 늘어날 때: 게이트웨이가 한 기기의 부속에서 온 가족이 함께 쓰는 계정으로 바뀝니다
- 스마트폰이 오랫동안 오프라인이 될 때
- 최근 라우터나 소프트 라우터로 바꿀 때: ARM64, 512 MB–2 GB, 컨테이너나 네이티브 바이너리가 도는 기기

**이전 점검 목록, 클라이언트 변경 없음:**

1. 새 호스트가 **같은 가상 주소와 같은 포트**를 그대로 씁니다 — 이것이 모든 클라이언트의 설정 수정을 면제하는 조건입니다
2. 런타임을 설치하고 계정과 설정을 가져옵니다(먼저 민감 정보를 가린 사본을 백업)
3. 24시간 동안 둘을 함께 돌리며 성공률과 지연을 비교합니다
4. 클라이언트의 DNS/레코드를 전환하고, 이전 호스트는 롤백용으로 일주일 남깁니다
5. 롤백 조건을 미리 고정합니다: 오류율 상승이나 첫 token 지연 두 배면 되돌립니다

#### 결론 / The conclusion

"라우터냐 스마트폰이냐"는 취향의 문제가 아니라 네 가지 제약의 함수입니다. **라우터는 상시 가동과 네트워크 위치에서 이기고, 스마트폰은 여유 자원과 도구에서 이깁니다.** 이 특정 라우터는 둘 다 지므로 여기서는 게이트웨이가 스마트폰에 있습니다; 라우터를 바꾸면 같은 설정이 통째로 옮겨가고 클라이언트는 한 줄도 고치지 않습니다.

**"Router or phone" is not a matter of taste — it is a function of four constraints. The router wins on uptime and network position; the phone wins on headroom and tooling.**

---

## 데스크톱 agent와의 협업 / Cooperating with a desktop agent

앞 절은 "폰이 다른 기계에 닿는" 이야기였습니다. 이 절은 더 나아갑니다: **양쪽 agent가 서로 말하고 함께 일합니다.**

### 왜 나누어야 하는가 / Why split, instead of doing it all on one side

폰도 agent를 돌릴 수 있지만, 모든 것을 돌려야 하는 것은 아닙니다. 잘하는 것이 다릅니다:

| 축 / Dimension | 폰 / Phone | 데스크톱 / Desktop |
|---|---|---|
| 연산 / compute | 충분하지만 한계. 무거운 작업엔 뜨거워짐 | 다중 코어, 큰 메모리, dGPU |
| 상시성 / uptime | 항상 휴대, 항상 켜짐(몸에 붙어 있음) | 절전, 꺼질 수 있음 |
| 입력 / input | 누워서 한 손으로 | 책상 앞에 앉아야 함 |
| 저장 / storage | 수백 GB | 수 TB |
| 강점 / good at | 지시, 확인, 가벼운 작업, 어디서나 | 컴파일, 인덱싱, 장시간 작업, 배치 |

**결론은 "누가 대체하느냐"가 아니라 분업입니다: 폰이 판단하고 명령하며, 데스크톱이 힘을 냅니다.**

**The conclusion is a division of labour: the phone decides and instructs, the desktop supplies the muscle.**

### 세 가지 협업 방식 / Three ways to cooperate

| 방식 / Mode | 경로 / Link | 맞는 상황 / Use when |
|---|---|---|
| **SSH 직결** | 폰에서 SSH로 명령 실행 | 단발 작업, 대화 불필요 |
| **agent 대 agent** | 폰 agent가 원격 제어 프로토콜로 데스크톱 DSH를 구동 | 왕복 확인이 필요한 다중 턴 |
| **두 agent 릴레이** | 폰이 분할 → 데스크톱이 실행 → 결과 반환 | 장시간 작업, 야간 실행 |

> **세 가지 모두 같은 LAN을 요구하지 않습니다.** 모두 앞 절의 오버레이 위를 달립니다: 같은 서브넷이면 직결, 넘으면 홀 펀칭이나 릴레이입니다.

**두 번째가 핵심입니다.** 데스크톱에 DSH 인스턴스를 하나 띄우고 폰에서 원격 제어로 붙습니다 — 메시지를 보내고, 답을 읽고, 상태를 봅니다. 손에서 조작하는 것과 다르지 않습니다. 당신은 침대에서 폰을 만지고 있고, 실제로 일하는 것은 데스크톱의 십수 코어입니다.

**The second one is the crux.**

### 실제 사용 방식 / One real pattern

```
당신(누워서, 폰): "이 이미지들을 내용으로 분류하고 중복을 골라줘"
  ↓
폰 agent: 먼저 장수 확인 → 800장, 여기서 돌리면 오래 걸림
  ↓
폰 agent → 데스크톱 agent: "<경로>에 800장. 내용으로 클러스터링하고 중복 목록을 내줘"
  ↓
데스크톱 agent: 20분 실행, 진행을 나눠서 보고
  ↓
폰 agent: 결과를 받아 목록으로 정리해 전달
  ↓
당신: "3·7·12 묶음은 남기고 나머지 삭제"
  ↓
폰 agent → 데스크톱 agent: 실행, 영수증
```

**당신이 판단한 것은 전체에서 두 번뿐입니다.** 그 사이 20분은 자고 있었거나 영상을 보고 있었습니다. **이것이 "모델을 밀어붙인다"의 실제 의미입니다 — 당신이 힘을 쓰는 것이 아니라, 작업이 돌아가고 당신은 요점에서 고개만 끄덕입니다.**

**You made two judgments in the whole loop.**

### 기억도 따라온다 / Memory follows you

가치 있는 부산물: **폰 쪽 기억 계층에 "지난번 데스크톱이 무엇을 했는지"가 남습니다.** 다음 날 폰에서 "어제 그 분류 끝났어?"라고 물으면 답합니다. 결과가 이미 기억에 쓰였기 때문입니다.

그래서 기억 계층이 모델 선택보다 중요합니다: **모델을 바꿔도 연속성은 안 끊기지만, 기억이 끊기면 전부 끊깁니다.**

**Swapping models does not break continuity; breaking memory breaks everything.**

### 대가와 경계 / Costs and boundaries

| 항목 / Item | 설명 / Note |
|---|---|
| 회선 품질 / link quality | 양쪽이 온라인이어야 함. 데스크톱이 절전이면 닿지 않음 |
| 지연 / latency | 망을 넘으면 한 왕복에 수백 ms~수 초. 밀리초 대화엔 부적합 |
| 문맥 이중화 / doubled context | 양쪽이 각자 대화를 유지. 중요한 결론은 명시적으로 기억에 되써야 갈라지지 않음 |
| 권한 / permissions | 데스크톱 agent는 데스크톱의 전권을 가짐. **되돌릴 수 없는 동작은 사람에게 돌려줘야 함** |

**가장 사고나기 쉬운 것은 네 번째입니다.** 데스크톱 agent는 파일을 지우고, 스크립트를 돌리고, 설정을 바꿀 수 있습니다. 폰에서 나온 지시가 끝까지 자동으로 통과하면, 이해의 어긋남 한 번이 사고 한 번입니다. **그래서 협업 설계에는 "멈추고 묻는" 단계가 있어야 합니다** — 매번은 아니되, 결과가 큰 동작에는 반드시.

**The fourth one is where things go wrong.**

### 앞 절과의 관계 / How it relates to the previous section

원격 제어는 **사람**이 기계에 닿는 이야기, 이 절은 **agent**가 agent에 닿는 이야기. 둘 다 같은 계층 위에 올라갑니다 — EasyTier가 망을 만들고, SSH가 인증하고, 그 위에서 agent 프로토콜이 돕니다.

한 번 구성하면 셋을 동시에 얻습니다: 사람이 로그인하고, agent가 연결되고, 파일이 양방향으로 흐릅니다.

---
### 같은 형태의 또 다른 실례: 데스크톱 쌍둥이

아키텍처 그림에는 "데스크톱 DSH" 노드가 있습니다. 여기서 펼칩니다: **그것은 평범한 개발기가 아니라, 같은 형태가 x86에 놓인 두 번째 실례입니다.**

**이 절의 일부는 기록에 기반하며 현재 실측이 아닙니다** — 집필 시 그 기계는 전원이 꺼져 있었습니다. 미검증 부분은 그렇게 표시했습니다.

#### 하드웨어와 시스템 형태

| 항목 | 값 |
|---|---|
| 호스트 | Windows PC |
| 가상화 | WSL2 (진짜 Linux 커널) |
| 아키텍처 | x86_64 |
| 배포판 | Ubuntu 26.04 |
| 네트워크 | WSL mirrored 모드(호스트와 IP 공유) + EasyTier 노드 |

**폰과의 분업**: x86_64의 Ghidra와 컴파일 툴체인은 arm64보다 훨씬 빠릅니다 — 무거운 작업은 이쪽으로, 판단과 상시 휴대는 폰으로.

#### 안에 들어 있는 것

- **DSH(같은 Harness)**: 같은 `--profile web`, 같은 플러그인 구성(메모리+인증 생략). 메모리 시스템도 같은 3계층 — **두 실례의 메모리는 각자 독립**이며, 중요한 결론은 명시적으로 되써야 갈라지지 않습니다.
- **EasyTier 노드**: 같은 오버레이 참여, 가상 주소 고정. 두 대는 서로 SSH 가능하고(`ssh -p <port> root@<virtual-ip>`, 각자 상대 전용 키 보유), agent끼리도 서로 구동할 수 있습니다.
- **리버스 툴체인**: x86_64판 Ghidra, jadx 일체. arm64에서도 돌지만 큰 분석은 이쪽이 빨리 끝납니다.
- **컴파일 능력**: 완전한 타깃 툴체인. 폰은 검증에, 데스크톱은 산출에.

#### 자동 기동과 보유: 폰과 같은 형태, 다른 방법

**문제는 같은 근원**: WSL 인스턴스는 상시 가동이 아닙니다 — Windows가 유휴 VM을 서스펜드하고, 서스펜드 중에는 네트워크가 전부 끊기며 오버레이의 이 노드는 "사라집니다". 폰이 막는 것은 "터미널 종료가 mount ns를 끌고 죽이는 것", 여기서 막는 것은 "호스트의 유휴 회수가 VM 전체를 삼키는 것"입니다.

두 방어선(둘 다 설정 수준의 일반 수단):

1. **`.wslconfig`에서 유휴 서스펜드 비활성화**(`vmIdleTimeout`을 서스펜드 없음으로). VM은 상주하고 네트워크는 끊기지 않습니다.
2. **mirrored 네트워크 모드**(`networkingMode=mirrored`): WSL이 호스트의 인터페이스를 공유해 EasyTier와 SSH 포트가 호스트에 직접 드러나므로 포트 포워딩이 필요 없습니다.

WSL에는 systemd가 있어 서비스 자동기동은 일반 systemd unit으로 충분합니다 — **폰의 `service.d`와 달리 자작 데몬이 필요 없습니다**. mount ns 문제가 애초에 없기 때문입니다: WSL의 파일시스템은 hypervisor가 보유하며 어느 터미널에도 걸려 있지 않습니다.

**터미널 비의존 보유와의 대조**: 폰에는 `setsid + sleep infinity` holder가 필요하지만 데스크톱에는 등가물이 필요 없습니다 — 다만 **양쪽 모두 키 규율은 같습니다**: 전용 키는 각자의 기계에서 나가지 않고, `authorized_keys`는 발신지를 제한합니다.

#### 폰과의 협업

| 방향 | 내용 |
|---|---|
| 폰 → 데스크톱 | 긴 작업 투입: 대용량 리버스, 배치 컴파일, 인덱스 구축 |
| 데스크톱 → 폰 | 폰 게이트웨이의 모델 할당량으로 코드 작성(계정은 폰 쪽에서 관리) |
| 양방향 | 파일 상호 전송(scp, 제3자 경유 없음); agent 프로토콜로 상호 구동 |

#### 상태 투명성

**집필 시 이 기계의 상태: 전원 꺼짐, 도달 불가.** 이것 자체가 "다중 실례 형태"의 실상입니다 — 노드는 온오프되고, 오버레이의 의의는 바로 **온라인이면 자동으로 돌아오고 오프라인이면 아무도 방해하지 않는다**는 것입니다. 폰 쪽 기억에 이 기계의 주소와 역할이 남아 있습니다. 부팅해서 입망하면 모두 예전대로입니다.

> 다음 절은 '작업 넘기기'를 끝에서 끝까지 풀어냅니다: 상대를 어떻게 찾는지, 같은 LAN이 아니어도 왜 통하는지, 결과가 어디에 남는지.

---

## 다중 기기 harness 협업: 서로에게 작업 넘기기 / Multi-device harness cooperation: dispatching work to each other

앞 절은 양쪽 agent가 함께 일할 수 있다는 것까지 말했습니다. 다만 메커니즘은 열어 두었습니다: **어떻게 연결되는지, 누가 먼저 말을 거는지, 결과가 어디에 남는지.** 이 절이 바로 그 부분입니다. 같은 harness를 깐 기기 몇 대는 서로를 보고, 작업을 곧바로 넘기며, 받은 쪽은 자기 세션을 열어 처리한 뒤 결과를 다시 넘깁니다. **SSH 로그인도, 사람이 중계할 필요도 없습니다.**

### '연결'에서 '위임'으로 / From logging in to handing over

다른 기기에 일을 시키는 세 가지 방식입니다. 차이는 **누가 맥락을 들고 있느냐**입니다:

| 방식 / Approach | 누가 조작하는가 / Who acts | 맥락 비용 / Context cost | 맞는 상황 / Use when |
|---|---|---|---|
| **SSH 직결** | 당신 또는 로컬 agent가 명령을 침 | 전부 로컬에 얹힘: 명령, 출력, 오류 모두 회수해야 함 | 명령 한 줄로 끝나는 일 |
| **원격 제어 세션** | 로컬 agent가 상대 세션을 구동 | 로컬이 상대 세션 상태를 유지해야 함, 턴이 늘수록 무거워짐 | 여러 턴의 되묻기, 한 줄씩 확인 |
| **작업 위임** | 상대 agent가 방법을 스스로 정함 | 로컬에는 작업과 결과만 남고, 중간 과정은 로컬 맥락을 쓰지 않음 | 목표가 분명하고 과정을 맡겨도 될 때 |

**세 번째의 차이는 '넘긴다'는 것입니다.** 당신이 말하는 것은 어떤 결과인지이고, 어떻게 한 단계씩 할지가 아닙니다. 상대가 어떤 명령을 쓰고, 얼마나 걸리고, 중간에 몇 번 실패해 다시 시도했는지는 당신의 맥락에 들어오지 않습니다.

### 토폴로지: 한 망 안의 대등한 노드 / A mesh of peers, not a star

```
        <node-a> ──┐
                   ├── mesh · 임의의 두 노드 직결 · 양방향 · 주종 없음
        <node-b> ──┤
                   │
        <node-c> ──┘
```

세 가지 요점입니다:

1. **중심 노드가 없습니다.** 폰은 스케줄러가 아니라, 우연히 가장 자주 켜져 있는 노드일 뿐입니다. 데스크톱이 서버로 넘기고 서버가 다시 폰으로 넘기는 것도 똑같이 성립합니다.
2. **모든 노드가 보내는 쪽이자 실행하는 쪽입니다.** 깔린 것은 같은 harness이고, 역할은 그 순간 누가 무엇을 필요로 하느냐가 정합니다.
3. **연쇄가 됩니다.** A가 B로 컴파일을 넘기고, B가 끝나면 C로 배포 검증을 넘기고, 결과는 그 경로를 따라 A로 돌아옵니다 — **중간의 매 홉은 상대가 스스로 시작한 것**이고, A가 C를 알 필요는 없습니다.

### 발견: IP도, 포트도 채우지 않습니다 / Discovery without addresses

페어링에 필요한 것은 이름 하나입니다:

- **같은 근거리 통신망**: 노드끼리 멀티캐스트로 알려 몇 초 안에 서로 나타납니다. 채울 주소가 없습니다.
- **멀티캐스트가 막힌 경우**(적지 않은 공유기가 기본으로 막습니다): '근거리망 탐색'을 누르면 이 세그먼트를 직접 훑습니다. 포트만 열려 있으면 찾아내고, **멀티캐스트에 기대지 않습니다**.
- **세그먼트·지역을 넘는 경우**: 다음 절에서 다룹니다. 오버레이 망이나 내장 인터넷 모드를 씁니다.
- **포트 충돌**: 한 기기에서 여러 인스턴스를 돌리면 자동으로 임의 포트로 물러나고, 멀티캐스트는 그대로 찾아냅니다 — **그러니 포트를 외워 기기를 찾지 마십시오.**

**이 점이 핵심입니다: 주소는 구현의 세부 사항이지 설정 항목이 아닙니다.** 기기에 이름을 붙이면, 그다음부터는 이름으로 씁니다.

### 같은 근거리망이 아니어도 협업됩니다 / It does not require the same LAN

가장 자주 오해받는 항목이라 따로 풉니다: **'같은 근거리망'은 최단 경로일 뿐, 전제 조건이 아닙니다.**

| 경로 / Path | 어떻게 통하는가 / How it connects | 전제 / Prerequisite |
|---|---|---|
| 같은 근거리망 | 멀티캐스트로 발견, 직결 | 없음 — 깔면 바로 |
| 오버레이 망 | 앞서 말한 EasyTier가 두 대를 같은 가상 세그먼트로 끌어들임 | 양쪽이 같은 망에 참여 |
| 내장 인터넷 모드 | 패널에 인증 코드를 한 번 넣으면 플러그인이 사용자 공간 노드를 스스로 띄움 | 인증 한 번, 클라이언트 설치도 Go 툴체인도 필요 없음 |
| 수동 명함(설정 계층) | 설정에 상대 주소와 포트를 나열 | 상대에 닿을 수 있어야 함(포트 개방 또는 중계) |

**망을 넘어도 기능은 같은 등급입니다.** 발견, 위임, 결과 회수, 작업 기록이 근거리망에서와 똑같습니다 — **'근거리망은 전 기능, 외부는 어설프게'가 아닙니다.** 차이는 지연과 대역폭뿐입니다: 근거리망은 밀리초 단위, 망을 넘으면 턴당 수백 밀리초에서 수 초입니다.

**NAT 뒤에서도 통합니다.** 홀 펀칭이 되면 직결, 되지 않으면 중계 — 그래서 '집 회선에 고정 공인 주소가 없다', '폰이 셀룰러 망에 있다'는 장애가 되지 않습니다. 진짜 전제는 하나뿐입니다: **양쪽이 주소를 가진 통로를 하나라도 세울 수 있을 것.**

**이 경로는 원격 제어와 같은 망 계층을 씁니다.** 앞선 절들의 EasyTier, SSH, agent 프로토콜이 여기서는 한길 위의 세 가지입니다: 사람이 들어갈 수 있고, agent가 접속할 수 있고, 작업을 서로 넘길 수 있습니다.

### 작업 하나를 넘기는 전체 경로 / One dispatch, end to end

```
당신(폰, 누워서): "이 이미지들을 내용으로 분류하고, 중복을 골라내라"
  ↓
로컬 agent: 먼저 세어 봄 → 800장, 로컬에서는 너무 느림
  ↓
위임 → <node-b> (함께 보냄: 원하는 결과, 작업할 디렉터리, 이 작업의 스레드 식별자)
  ↓
상대 agent: 수신 → 세션 하나 열기 → 분류 방법을 스스로 결정 → 20분 실행
  ↓
상대가 결과를 다시 넘김: 목록 + 종료 코드 + 산출물 경로
  ↓
로컬: 결과가 작업 기록에 남음 → 당신에게 목록 한 장으로 정리
  ↓
당신: "3, 7, 12조는 남기고 나머지는 지워"
  ↓
다시 위임(같은 스레드) → 상대 실행 → 영수증
```

**핵심 의미: 전달은 완료가 아닙니다.** 위임이 성공했다는 반환값은 상대가 **받았다**는 것뿐입니다. 끝난 결과는 상대가 **다시 한 번 위임**해 돌려주고, 작업 기록에 남습니다. 그 사이 상대는 실패할 수도, 다시 시도할 수도, 되물을 수도 있습니다 — 전부 그쪽 세션 안에서 일어나는 일이고, 당신은 최종 영수증만 봅니다.

### 작업은 일급 시민입니다 / Tasks are first-class

| 개념 / Concept | 역할 / What it does |
|---|---|
| **스레드 식별자** | 같은 작업의 여러 메시지가 한 세션을 재사용, 상대가 앞선 턴의 결론을 기억하므로 배경을 매번 다시 말하지 않음 |
| **작업 디렉터리** | 상대가 어느 디렉터리에서 일할지 못 박음, 당신이 모르는 곳에서 파일을 고치는 일을 막음 |
| **새 세션 스위치** | 같은 작업인데 맥락을 깨끗하게 비우고 다시 열고 싶을 때; 스레드는 그대로, 이력만 비움 |
| **작업 기록** | 보낸 것과 받은 것을 모두 남김: 누가 보냈는지, 언제, 결과가 무엇인지, 왜 실패했는지 |
| **연쇄 위임** | 상대가 다시 다음 기기로 넘길 수 있음, A가 C를 미리 알 필요 없음 |

**스레드를 왜 재사용하는가.** 재사용하지 않으면 매번 요구 사항을 처음부터 다시 설명해야 합니다 — '맥락을 아낀다'는 취지와 정반대입니다. 재사용하면 두 번째 턴은 '3, 7, 12조는 남겨'로 충분합니다.

### 권한과 경계 / Permissions and boundaries

| 항목 / Item | 기본값 / Default | 설명 / Note |
|---|---|---|
| 수신 작업의 쓰기 권한 | 제한 쓰기 | 디스크 전체 권한은 주지 않음; LAN과 인터넷이 각각 프리셋을 가질 수 있고, 넓힌 대가는 스스로 감수 |
| 페어링 | 꺼짐 | 켜면 양쪽이 같은 코드를 쓰고, 코드가 맞지 않는 요청은 곧바로 거부 |
| 페어링 코드의 강도 | — | 헤더는 평문으로 오갑니다. 잘못 붙은 낯선 기기는 막습니다. 오버레이를 거치면 링크 전체가 암호화되며, **맨 세그먼트로 직접 연결할 때만 같은 세그먼트의 도청을 막지 못합니다** |
| 상태 파일 손상 | 페어링 강제 켜기 | 읽을 수 없으면 조이는 쪽으로, 파일이 깨졌다고 조용히 열어 두지 않음 |
| 원클릭 차단 | — | 근거리망과 인터넷 모드를 따로 멈출 수 있고, 즉시 적용되며 지속됨 |

**세 가지 강규칙입니다:**

1. **내 기기만 올립니다.** 이 망에는 당신의 폰, 당신의 데스크톱, 당신의 서버만 있어야 합니다. 남의 기기를 넣지 말고, 소유하지 않은 망을 잇지 마십시오.
2. **콘솔은 호스트 밖으로 나가지 않습니다.** 로컬 harness의 웹 콘솔은 루프백만 듣습니다 — agent 전체를 구동할 수 있으니 세그먼트에 노출할 이유가 없습니다.
3. **위험한 동작은 사람에게 남깁니다.** 보내는 쪽이 전송 방식별로 상대 권한을 넓힐 수 있지만, **데이터 삭제, 시스템 설정 변경, 운영 서비스 조작** 같은 동작은 위임 지시에 '먼저 멈추고 물어보라'를 명시해야지, 끝까지 달리게 두어서는 안 됩니다.

### 위임하지 말아야 할 때 / When not to dispatch

| 상황 / Situation | 이유 / Why | 대신 / Instead |
|---|---|---|
| 상대가 오프라인 | 위임은 줄을 세울 뿐, 기기를 깨워 주지 않음 | 먼저 깨우거나, 켜져 있는 다른 노드로 |
| 밀리초 단위 왕복 | 망을 넘으면 턴당 수백 밀리초에서 수 초 | 로컬에서 하거나, SSH 일회 실행 |
| 큰 파일 옮기기 | 작업 채널은 지시와 결과용이지 GB급 산출물용이 아님 | `scp` / `rsync`로 같은 망을 씀 |
| 단계마다 당신이 판단해야 함 | 상대는 자율로 실행하고 중간에 묻지 않음 | 원격 제어 세션으로 한 턴씩 확인 |
| 일회성 명령 한 줄 | 위임 비용이 이득보다 큼 | SSH 직결 |

**마지막 줄이 가장 자주 무시됩니다: 모든 기기 간 동작이 작업 채널을 탈 가치는 없습니다.** 판단 기준은 '상대가 과정을 스스로 정해야 하는가'입니다 — 그렇다면 위임하고, 아니라면 SSH입니다.

### 앞뒤 두 절과의 관계 / How it fits

- **앞앞 절(원격 제어)**: 사람이 기기에 닿습니다 — 망 계층 + SSH.
- **앞 절(데스크톱 agent와의 협업)**: 'agent 대 agent'를 제기했지만 아직 발상 단계.
- **이 절**: 그 발상을 기구로 만듭니다 — 발견, 망 넘기, 넘김, 반송, 기록.
- **다음 절(분산 에이전트 연동)**: 상주 인스턴스 두 대 사이의 네 채널 — 오버레이, SSH와 포워딩, 태스크 채널, MCP 브리지.

망을 한 번 세우면 세 가지가 같이 옵니다: **사람이 들어갈 수 있고, agent가 접속할 수 있고, 작업을 서로 넘길 수 있습니다.** '다중 기기'가 기기 몇 대를 붙여 놓는 일이 아니라 **각자가 판단력을 그대로 쥐고 필요할 때만 결과를 주고받는 일**이라는 설명도 여기서 나옵니다.

---

## 분산 에이전트 연동: 원격 연산·네 채널·MCP 도구 브리지 / Distributed agent interlink: remote compute, four channels and an MCP bridge

앞의 두 절은 사람이 다른 기기에 닿는 방법과 작업을 넘기는 방법을 다뤘습니다. 이 절은 그 아래층을 채웁니다: **둘 다 상주하는 두 인스턴스 사이에 실제로 무엇이 걸려 있는가.** 스마트폰 쪽 인스턴스를 **C**, 데스크톱 쪽을 **W**라고 부릅니다. 어느 쪽도 주인이 아닙니다 — C는 곁에 있음, 봄, 탭함, 판단함에서 이기고, W는 연산, GPU, 큰 파일에서 이깁니다. 어느 쪽이든 상대의 도구를 부를 수 있고, 방향은 그때의 작업이 정합니다.

**The last two sections covered how a human reaches another machine and how tasks get dispatched. This section fills in the layer underneath: what is actually strung between two instances that both stay resident.** Call the phone-side instance **C** and the desktop-side one **W**. Neither is the master — C wins on being present, seeing, tapping and judging; W wins on compute, GPU and large files. Either can call the other's tools, and direction is decided by the task at hand.

### "둘 다 상주"가 성질을 바꾸는 이유 / Why "both resident" changes the nature of it

| 구성 / Setup | 장애를 다루는 방식 / How failure is handled | 결과 / Consequence |
|---|---|---|
| 가끔 연결 / connect occasionally | 다음에 다시 시도 / retry some other time | 링크는 자원이지 인프라가 아님 / the link is a resource, not infrastructure |
| 둘 다 상주 / both resident | 스스로 돌아와야 하고 의미는 그대로 / it must come back by itself, semantics unchanged | 링크가 인프라가 됨: 고정 주소, 자기 치유, 관측 가능 / the link becomes infrastructure: stable addresses, self-healing, observable |

**따라서 설계 목표가 "연결된다"에서 "스스로 돌아온다"로 바뀝니다.** 아래 네 채널은 각자 재연결과 생존 확인을 갖고 있고, 어느 것도 사람이 찔러 줄 필요가 없습니다.

**The design goal therefore shifts from "it connects" to "it comes back by itself".** Each of the four channels below carries its own reconnect and liveness checks; none needs a human to poke it.

### 계층별 상세: 그림 3의 확장 / Layered detail: Diagram 3 expanded

```
C · 스마트폰 (Android + Ubuntu chroot)
├─ 진입    로컬 DSH :3080 (메인 화면 / 타일 / 캡슐); W 패널을 보려면 → 로컬 :<fwd-b> (루프백만, W:3080으로 전달)
├─ 도구    MCP server :<mcp-port> (tun만) · 캡처 / 입력 / 파일 / 셸 / 센서
├─ 태스크  mesh 채널 :<mesh-port> (token 헤더) · 전달 / 스레드 / 반환 / 기록
├─ 모델    게이트웨이 :<gw-a> :<gw-b>
├─ 메모리  런타임 / 문서 / 장기 저장소
└─ 키퍼    부팅 목록 → 워치독 60s → 포워드 키퍼 (flock + 백오프)
                 │
                 │  EasyTier 오버레이 (노드 간 암호화 · 홀 펀칭/릴레이)
                 │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
                 │
W · 데스크톱 (Windows + WSL2)
├─ 진입    로컬 DSH :3080; C 패널을 보려면 → 로컬 :<fwd-a> (루프백만, C:3080으로 전달)
├─ 도구    MCP server :<mcp-port> (tun만) · 빌드 / GPU / 대용량 파일 / 트랜스코딩
├─ 태스크  mesh 채널 :<mesh-port> (token 헤더)
├─ 접속    sshd :<ssh-port> (키 인증 · 출처 제한)
├─ 메모리  세 계층 (C와 독립)
└─ 키퍼    systemd · 유휴 중지 없음 · 미러링 네트워크
```

**이것은 서로 경쟁하는 네 가지 설계가 아니라 한 링크 위의 네 가지 능력입니다.** ①이 없으면 나머지 셋은 말할 주소조차 없습니다. ②가 없으면 뭔가 깨졌을 때 사람이 들어갈 수 없습니다. ③이 없으면 모든 작업을 한 단계씩 타이핑해야 합니다. ④가 없으면 상대의 특정 능력이 필요한 모든 일이 맞춤 스크립트가 됩니다.

**These are not four competing designs but four capabilities on one link.** Without ①, the other three have no addresses to speak of. Without ②, a human cannot get in when something breaks. Without ③, every task has to be typed step by step. Without ④, anything that needs one specific capability on the far side turns into a bespoke script.

### 네 채널은 각각 무엇을 위한 것인가 / What each channel is for

| # | 채널 / Channel | 운반 / Carrier | 대표 포트 / Typical port | 인증 / Auth | 끊길 때 / On loss |
|---|---|---|---|---|---|
| ① | 오버레이 / overlay | L3 가상 서브넷 / an L3 virtual subnet | — | 오버레이 자체의 노드 키 / the overlay's own node keys | keeper가 백오프로 재연결 / keeper reconnects with backoff |
| ② | SSH와 포워딩 / SSH and forwards | 사람 로그인, 콘솔 포워딩 / human login, console forwarding | `:<ssh-port>` · `:<fwd-a>` · `:<fwd-b>` | 방향마다 키 하나, 소스 제한 / one key per side, source-restricted | 포워드 keeper가 재연결 / forward keeper reconnects |
| ③ | 태스크 채널 / task channel | 위임, 스레드, 결과, 로그 / dispatch, threads, results, logs | `:<mesh-port>` | `X-Dsh-Mesh-Token` | 큐에 넣거나 명시적으로 실패 / queue or fail explicitly |
| ④ | MCP 브리지 / MCP bridge | `tools/list` · `tools/call` · 파일 다운로드 | `:<mcp-port>` | 같은 token / the same token | 크게 실패, 조용한 다운그레이드 없음 / fail loudly, never silently downgrade |

### 채널 1 · 먼저 안정된 주소 / Channel 1 · a stable address first

기기 간 설계에서 가장 먼저 죽는 것은 서비스가 아니라 주소입니다. WiFi 전환, DHCP 갱신, WSL 재시작이 모두 "지난번 그 IP"를 무효로 만듭니다. 해법은 하나뿐입니다: **주소를 LAN이 아니라 오버레이가 나눠 주게 하는 것.**

- 모든 노드가 하나의 망에 참여하고, 물리 망이 바뀌어도 살아남는 고정 가상 IPv4를 받습니다
- 노드는 이름으로 서로를 부르고, 설정에 IP를 하드코딩하지 않습니다
- 노드는 서로에게 영향 없이 들고 납니다: W의 전원이 꺼져도 C는 계속 일하고, 그 채널만 끊깁니다
- 생존 확인은 "아까 봤다"가 아니라 "가상 주소에 닿고 포트가 응답한다"입니다

**주소가 그래도 흔들릴 때.** 프로세스는 시작할 때 이름이 붙은 인터페이스에서 IPv4를 **새로 읽어** 두고, 찾으면 거기에 바인딩하고 없으면 루프백으로 떨어집니다 — `0.0.0.0`에 묶고 기대하는 것보다, 한 라운드를 못 쓰는 편이 낫습니다. 이 규칙은 노출의 마스터 스위치이기에 채널 4에서 다시 나옵니다.

**When the address drifts anyway.** On start, the process reads the IPv4 **fresh** from a named interface, binds it if found, and falls back to loopback otherwise — better a round that is unavailable than binding `0.0.0.0` and hoping. This rule returns in channel four, because it is the master switch for exposure.

### 채널 2 · SSH: 사람이 들어가는 뒷문, 그리고 콘솔 포워딩 / Channel 2 · SSH: a human back door, and consoles forwarded

여기서 SSH는 원격 로그인만이 아니라 세 가지 일을 합니다:

1. **사람이 들어가는 뒷문** — 뭔가 깨졌을 때 자기 치유를 기다리지 않고 들어가 프로세스, 포트, 로그를 봅니다
2. **콘솔 포워딩** — 양쪽 웹 콘솔은 루프백만 듣습니다; 상대 패널을 보려면 인터페이스에 바인딩하지 말고 **로컬 루프백으로 포워딩**합니다
3. **파일과 일회성 명령** — 태스크 채널을 점유하면 안 되는 작은 전송과 단발 명령

| 항목 / Item | 실제 / Practice |
|---|---|
| 리슨 / listen | 가상 서브넷이 닿는 곳에만 바인딩, 공인 쪽은 절대 아님 / bind only where the virtual subnet can reach it, never the public side |
| 인증 / auth | 방향마다 **전용** 키(일상 키가 아님); `authorized_keys`는 소스로 제한 / a **dedicated** key per direction (not your everyday key); `authorized_keys` restricted by source |
| 콘솔 / console | 양쪽 모두 `127.0.0.1`에 바인딩; 상대 콘솔은 `-L`로 접근 / both sides bind `127.0.0.1`; reach the far console with `-L` |
| 유지 / keep-alive | keeper가 잠금을 쥐고 백오프로 재연결, 터미널에 묶이지 않음 / a keeper holds a lock and reconnects with backoff; never tied to a terminal |
| 생존 확인 / liveness | `pgrep -f`가 아니라 `/proc/<pid>/cmdline`과 `comm`을 읽음 / read `/proc/<pid>/cmdline` and `comm`, not `pgrep -f` |

**콘솔이 실제 인터페이스에 바인딩되면 안 되는 이유.** 그 포트는 agent 전체를 구동합니다 — 기계의 완전한 제어와 같습니다. 서브넷에 바인딩하면 그 제어를 서브넷에 닿는 모든 것에 넘깁니다; 루프백 + 포워딩은 **키를 가진 사람이 연결을 시작할 때만** 넘깁니다. 설계 전체에서 가장 양보할 수 없는 규칙입니다.

**Why the console must not bind a real interface.** That port drives the whole agent — it is equivalent to full control of the machine. Binding it to a subnet hands that control to anything that can reach the subnet; loopback plus a forward hands it **only to whoever holds a key and initiates the connection**. This is the least negotiable rule in the whole design.

**포워딩은 양방향입니다.** C는 W의 패널이 필요하고 W는 C의 패널이 필요합니다: 방향마다 터널 하나, 키 하나, keeper 하나. 한쪽 재부팅은 그 터널만 죽이고 다른 쪽은 계속 돕니다 — **양방향은 대칭이 아니라 두 다리가 독립**입니다.

**Forwards run both ways.** C needs W's panel and W needs C's: one tunnel, one key and one keeper per direction. A reboot on either side kills only that one tunnel while the other keeps running — **bidirectional is not symmetric; the two legs are independent**.

### 채널 3 · 컨텍스트를 태우지 않고 위임하기 / Channel 3 · dispatching without burning context

앞 절이 기구를 다뤘습니다. 상주가 세 가지 규칙을 더합니다:

| # | 규칙 / Rule | 이유 / Why |
|---|---|---|
| 1 | **작업마다 스레드 id 하나를 재사용** / **reuse one thread id per job** | 상대가 앞선 라운드를 기억하므로 2라운드에서 배경을 다시 설명할 필요가 없음 / the far side remembers earlier rounds; round two need not restate the background |
| 2 | **정정·취소·손절은 새 스레드를 엽니다** / **corrections, cancellations and stop-losses open a new thread** | 옛 스레드 안의 늦은 취소는 "여전히 유효"로 읽힘 / a late cancellation inside an old thread gets read as "still valid" |
| 3 | **페이로드에 상한(대략 2천 자)** / **payloads are capped (roughly two thousand characters)** | 긴 설명은 잘려서 상대가 절반만 실행함 / long descriptions get truncated and the far side executes half of it |

**사람들이 걸려 넘어지는 것은 두 번째 규칙입니다.** 실측 사례: 옛 스레드 안에서 보낸 취소를, 상대는 원래 작업을 계속 돌렸고 누가 알아채기까지 30분이 넘게 걸렸습니다. **결론: 정정은 항상 새 스레드로 열고, 첫 줄은 "이전 스레드는 무효이니 실행을 멈추라"입니다.**

**Rule two is the one people trip on.** A measured case here: a cancellation sent inside the old thread, and the far side kept running the original job for over half an hour before anyone noticed. **Conclusion: corrections always open a new thread, whose first line is "the previous thread is void, stop executing it".**

**큰 페이로드를 태스크 채널로 밀어 넣지 마십시오.** 그 채널은 지시와 결과용이고, GB급 산출물은 파일 엔드포인트(채널 4)나 `rsync`로 갑니다 — 아니면 잘리거나 상대의 메모리를 먹습니다.

**Do not squeeze large payloads through the task channel.** It is for instructions and results; gigabyte artefacts go through the file endpoint (channel four) or `rsync`, otherwise they are either truncated or they eat the far side's memory.

### 스마트폰이 빌드를 감당하지 못할 때 / When the phone cannot hold the build

이것은 "데스크톱을 잠깐 빌리는" 일이 아니라 이 형태의 가장 단단한 요구입니다: **스마트폰은 판단하고 검증할 수 있지만, 큰 빌드는 그 일이 아닙니다.** 메모리 피크, 전 코어 처리량, 열 상한, 지속 쓰기 — 넷 중 스마트폰은 최소 셋을 집니다.

**This is not "casually borrowing the desktop" — it is the hardest requirement of the whole form factor: the phone can judge and verify, but large builds are not its job.** Peak memory, all-core throughput, thermal ceiling, sustained writes: the phone loses at least three of the four.

| 작업 / Task | 스마트폰 가능 여부 / Feasible on the phone | 실제 병목 / Real bottleneck | 데스크톱 / On the desktop |
|---|---|---|---|
| 대형 C/C++(커널, 네이티브 라이브러리, AOSP 모듈) / large C/C++ (kernel, native libs, AOSP modules) | 불가 / no | 20 GB급 피크, 몇 시간의 전 코어 작업 / 20 GB-class peaks, hours of all-core work | 30–90분 / 30–90 min |
| 다중 모듈 JVM(Gradle) / multi-module JVM (Gradle) | 겨우, 그리고 스로틀링 / barely, and it throttles | 빌드 데몬만 3 GB 이상 / the build daemon alone eats 3 GB+ | 5–15분 / 5–15 min |
| Rust와 크로스 빌드 / Rust and cross builds | 돌지만 느림 / runs, slowly | 의존성 다운로드와 빌드 캐시 / dependency downloads and build caches | 2–10분 / 2–10 min |
| 대형 파일 리버스 엔지니어링 / large-file reverse engineering | 약 1.5시간, 그리고 뜨거워짐 / ~1.5 h and it gets hot | 힙 크기와 CPU 시간 / heap size and CPU time | 훨씬 빠름 / much faster |
| 트랜스코딩, 배치 이미지 / transcoding, batch images | 돌지만 버거움 / runs, struggles | 쓸 만한 하드웨어 인코딩 경로가 없음 / no usable hardware encode path | GPU 가속 / GPU-accelerated |
| GB급 산출물 / GB-scale artefacts | 저장 공간과 쓰기 수명이 모두 문제 / storage and write endurance both count | 지속 쓰기 증폭 / sustained write amplification | 디스크는 저렴 / disks are cheap |

**세 가지 방아쇠 — 하나라도 걸리면 위임입니다:**

1. **피크 메모리가 스마트폰의 여유를 넘음** — "느리다"가 아니라 "끝나지 않는다"
2. **스마트폰이 필요한데 10분을 넘김** — 열 스로틀링이 10분을 40분으로 만듭니다
3. **산출물이 여유 저장 공간보다 큼** — 안 들어가면 안 들어가는 것입니다

**Three triggers — any one of them means dispatch:** ① peak memory above what the phone has free; ② longer than ten minutes while you need the phone; ③ artefacts larger than free storage.

#### 위임 템플릿 / The dispatch template

```
Goal:    무엇을 빌드하고, 산출물이 어느 디렉터리로 가는가
Env:     어떤 툴체인, 어떤 버전, 어떤 환경 변수
Limits:  /work/<job> 아래에만 씁니다; 기존 프로젝트와 전역 캐시는 건드리지 않음
Accept:  종료 코드 + 산출물 목록(경로, 크기, 해시) + 마지막 로그 100줄을 반환
Failure: 원본 오류의 처음 200줄을 붙여 넣기; 의존성을 바꾸거나 다운그레이드하지 말 것
```

사람들이 빠뜨리는 두 줄은 **수용 기준(Accept)**과 **실패(Failure)**입니다. 결과는 구체적입니다: 상대는 "끝냈다"는데 산출물 경로를 못 받았거나; 실패했는데 의존성을 제멋대로 바꿔 두 번째 실행이 생각하는 그 버전이 아닙니다. **위임은 소원이 아니라 수용 기준이 붙은 발주입니다.**

**The two lines people drop are acceptance and failure.** The consequences are concrete: the far side "finished" but you never got the artefact path; or it failed, changed a dependency on its own, and the second run is not the version you think it is. **Dispatch is not a wish — it is a commission with acceptance criteria.**

#### 전체 경로: 원격 빌드 한 번 / The full path: one remote build

```
C 판단: 여기 메모리가 부족하다, 위임한다
  ▼  위임 (스레드 하나 + 네 부분 템플릿)
W 수신 → 스스로 빌드 시작 → 한 번 실패 → 재시도 → 성공
  ▼  반환: exit 0 · 산출물 /work/job-1203/out.tar · 12.4 MB · sha256:…
C 파일 엔드포인트로 청크 다운로드 → 크기와 해시 확인 → 지난 산출물과 비교
  ▼  당신: "설치해서 한번 봐"
C 산출물을 스마트폰 쪽 테스트 환경으로 밀어 넣기 → 스모크 테스트 → 통과
  ▼  결론을 메모리로: 이 빌드를 어떻게 만들었고 어느 단계가 우리를 물었는지
```

**두 가지에 주목하십시오:** 산출물은 **태스크 채널로 가지 않습니다**(그건 지시용) — 파일 엔드포인트나 `rsync`로 갑니다; 그리고 **검증은 스마트폰에 남습니다** — 스마트폰이 실제 사용에 가장 가깝고, 데스크톱은 생산만 합니다.

**Note two things:** artefacts **never travel through the task channel** (that is for instructions) but through the file endpoint or `rsync`; and **verification stays on the phone** — the phone is closest to the real usage, the desktop only produces.

#### 그냥 SSH로 돌리면 안 되는 이유 / Why not just SSH and run it

| 접근 / Approach | 맞는 것 / Fits | 맞지 않는 것 / Does not fit |
|---|---|---|
| SSH 직접 / direct SSH | 명령 하나, 출력 한 줄 / one command, one line of output | 다단계 빌드, 재시도, 수백 줄의 로그 / multi-stage builds, retries, hundreds of log lines |
| 위임 / dispatch | 명확한 목표, 프로세스가 자율 가능 / clear goal, process can be autonomous | 밀리초 단위 왕복, 단계별 확인 / millisecond turnarounds, step-by-step confirmation |

**빌드는 자연히 두 번째 종류입니다.** 실패하고, 재시도하고, 수백 줄과 중간 산출물을 만들며, 그것을 전부 스마트폰의 컨텍스트로 끌어오는 것은 아낀 연산을 컨텍스트를 태우는 것과 맞바꾸는 일입니다.

**Builds are naturally the second kind.** They fail, retry, produce hundreds of lines and intermediate artefacts; pulling all of that back into the phone's context trades saved compute for burned context.

### 채널 4 · MCP 브리지: 능력을 도구로 / Channel 4 · the MCP bridge: capability as tools

#### 이 층이 존재하는 이유 / Why this layer exists

이게 없으면 C가 W의 GPU를 원할 때 맞춤 스크립트 하나, W가 C의 스크린샷을 원할 때 또 하나입니다. **양쪽에 N개씩 능력이 있으면 N×M개의 스크립트**가 됩니다. MCP는 "상대가 무엇을 할 수 있나"를 하나의 도구 목록으로 접습니다: 나열, 호출, 반환 — 의미는 고정입니다.

**Without it, C wanting W's GPU means one bespoke script, and W wanting a screenshot from C means another. With N capabilities on each side you get N×M scripts.** MCP collapses "what the far side can do" into one tool list: list, call, return — fixed semantics.

| 쪽 / Side | 노출하는 것 / What it exposes | 읽기 전용인가 쓰기인가 / Read-only or writable |
|---|---|---|
| C(스마트폰) / C (phone) | 스크린샷, 뷰 트리, 탭과 입력, 파일 IO, 셸, 알림, 센서 / screenshots, view tree, taps and input, file IO, shell, notifications, sensors | 캡처와 읽기는 읽기 전용; 탭과 쓰기는 별도 도구 / capture and reads are read-only; taps and writes are separate tools |
| W(데스크톱) / W (desktop) | 빌드, GPU 추론, 배치 트랜스코딩, 대형 파일 인덱싱, OCR / builds, GPU inference, batch transcoding, large-file indexing, OCR | 산출물은 합의된 디렉터리에 떨어지고 도구는 경로를 반환 / artefacts land in agreed directories, tools return paths |

**공통 규칙: 도구 이름은 로컬 경로를 누설하지 않고, 인자는 합의된 디렉터리 안의 상대 경로만 담습니다.** 상대는 호출자를 깨뜨리지 않고 기계나 디렉터리를 바꿀 수 있습니다.

**Shared rule: tool names never leak local paths, and arguments carry only relative paths inside agreed directories.** The far side can change machines or directories without breaking callers.

#### 바인딩: 터널 인터페이스에만 / Binding: the tunnel interface only

```
시작 ─▶ MCP_BIND_IFACE에 지정된 인터페이스에서 IPv4 읽기
           ├─ 찾음 ─▶ 그 주소에 바인딩
           └─ 못 찾음 ─▶ 127.0.0.1에 바인딩 (이번 라운드는 불가, 그러나 노출은 없음)
```

세 가지 금지: 절대 `0.0.0.0` 금지(물리 세그먼트와 호스트 위의 모든 것에 노출); 절대 공인 주소 금지(전제가 공인 포트 없음); 절대 "지난번 그 IP" 금지(드리프트 후 낡은 값은 죽은 인터페이스에 묶여, 프로세스는 멀쩡해 보이면서 시작에 실패).

**Three prohibitions:** never `0.0.0.0` (that exposes it to the physical segment and anything on the host); never a public address (the premise is no public ports at all); never "the IP from last time" (after drift, the stale value binds a dead interface and the process fails to start while looking fine).

#### 인증: 같은 token 재사용 / Auth: reuse the same token

| 항목 / Item | 실제 / Practice |
|---|---|
| 헤더 / header | `X-Dsh-Mesh-Token: <secret>`, 태스크 채널과 같은 시크릿 / the same secret as the task channel |
| 소스 / source | 시크릿을 가진 노드만; 익명 모드 없음 / only nodes holding the secret; no anonymous mode |
| 회전 / rotation | 회전 후 양쪽 keeper 재시작; 옛 연결은 죽음 / after rotation, restart both keepers; old connections die |
| 감사 / audit | 호출마다: 소스, 도구, 소요 시간, 결과 코드 / per call: source, tool, duration, result code |

**MCP에 별도 자격 증명을 쓰지 않는 이유.** 두 번째 자격 증명은 동기화가 어긋날 두 번째 대상입니다; 태스크 채널과 브리지는 항상 같은 가상 서브넷 안에서만 호출되므로 **시크릿 하나 + 망 하나**가 이미 최소 노출면입니다.

**Why not a separate credential for MCP.** A second credential is a second thing to fall out of sync; the task channel and the bridge are only ever called from inside the same virtual subnet, so **one secret plus one network** is already the minimal surface.

#### 인스턴스 하나, 잠금 하나 / One instance, one lock

브리지는 단일 인스턴스입니다. 한 포트를 두고 경쟁하는 두 프로세스는, 진 쪽이 "시작됨"처럼 보이면서 아무것도 바인딩하지 않은 상태로 남을 수 있고, 호출자는 없는 서비스와 대화하게 됩니다. 그래서 파일 잠금입니다: 시작 시 `flock`, 실패하면 "이미 인스턴스가 실행 중"으로 종료; 잠금은 프로세스와 함께 살고 죽습니다; **실행 중에 잠금 파일을 지우지 마십시오** — 지우면 두 번째 인스턴스가 포트를 잡습니다.

**The bridge is single-instance.** Two processes racing for one port can leave the loser looking "started" while bound to nothing, and callers then talk to a service that does not exist. Hence a file lock: `flock` on start, exit with "an instance is already running" if it fails; the lock lives and dies with the process; **do not delete the lock file while running** — deleting it lets a second instance grab the port.

#### 큰 페이로드: 파일 엔드포인트 / Large payloads: the file endpoint

JSON-RPC 안의 Base64는 틀렸습니다: 3분의 1이 더 늘고, 단일 메시지 한도에 잘립니다. 그래서 도구는 **경로와 요약을 반환**하고 산출물은 HTTP로 갑니다:

```
GET /file?name=<상대 경로>
  ├─ 경로는 화이트리스트 디렉터리 안에 머물러야 함; 절대 경로 없음, `..` 없음
  ├─ 읽기 전용; 기존 파일을 절대 덮어쓰지 않음
  └─ 한도를 넘는 요청은 실제 크기와 함께 거부
```

**한 줄로: 지시는 JSON으로, 산출물은 엔드포인트로, 절대 섞지 않습니다.**

**In one line: instructions over JSON, artefacts over the endpoint, never mixed.**

#### 실패 의미론 / Failure semantics

브리지는 **조용히 타협하지 않습니다**: 상대에 닿지 않으면 로컬에서 몰래 더 나쁜 일을 하는 대신 "닿지 않음"을 보고합니다. 이유는 실용적입니다 — **타협한 결과도 여전히 맞아 보입니다**, 그리고 누가 알아챌 때에는 이미 메모리와 결론에 들어가 있습니다; 그것을 청소하는 비용이 명시적 실패 한 번보다 훨씬 큽니다.

**The bridge never degrades silently**: if the far side is unreachable, it reports "unreachable" instead of quietly doing a worse job locally. The reason is practical — **a degraded result still looks correct**, and by the time anyone notices it is already in memory and in the conclusions; cleaning that up costs far more than one explicit failure.

### 서로를 밖에서 고치기 / Repairing each other from the outside

두 상주 인스턴스의 가장 실용적인 이득은 연산이 아니라 **중복성**입니다: 한쪽 agent가 뜨지 않을 때 다른 쪽이 밖에서 문을 열 수 있습니다. 전제는 셋 — 들어갈 길(SSH), 서비스를 어떻게 띄우는지 아는 사람(자동 기동 목록), 무엇을 바꿨는지의 기록(태스크 로그).

**The most practical benefit of two resident instances is not compute but redundancy**: when one side's agent will not start, the other can open the door from outside. Three preconditions — a way in (SSH), someone who knows how to start services (the boot list), and a record of what was changed (the task log).

| 고장 / Fault | 고치는 쪽 / Fixed from | 방법 / How | 한계 / Limit |
|---|---|---|---|
| chroot가 뜨지 않음, 의존성 깨짐 / chroot will not start, broken deps | W → C | 로그인해 부팅 로그를 읽고, 의존성을 복구하고, 서비스를 띄움 / log in, read the boot log, restore deps, start services | Android 파티션은 절대 건드리지 않음 / never touch Android partitions |
| 게이트웨이 죽음 / gateway dead | W → C | 프로세스, 포트, 업스트림 확인 후 재시작 / check process, port, upstreams; restart | C 쪽 자동 기동 목록이 필요 / needs the boot list on C |
| 포워드 죽음, 패널 접근 불가 / forwards dead, panel unreachable | 어느 쪽이든 / either side | keeper를 죽이고, 잠금을 지우고, 재시작; 읽기 전용 확인 먼저 / kill keeper, clear lock, restart; read-only checks first | 살아 있는 잠금은 지우지 말 것 / do not delete a live lock |
| WSL 절전, 노드 사라짐 / WSL suspended, node gone | C → W | 위임이나 SSH로 깨우고, 유닛 확인 / wake by dispatch or SSH; check units | Windows 호스트가 협조해야 함 / the Windows host must cooperate |
| 빌드 의존성 깨짐 / broken build deps | C → W | MCP나 태스크 채널로 복구 스크립트 실행 / run a repair script over MCP or the task channel | Windows 호스트는 절대 건드리지 않음 / never touch the Windows host |
| token 만료, 시계 드리프트 / expired token, clock drift | 어느 쪽이든 / either side | 시계 동기화, 회전, 양쪽 keeper 재시작 / sync clocks, rotate, restart both keepers | 회전 시각을 기록 / record the rotation time |

**복구의 네 규칙:**

1. **읽기 전용 진단 먼저.** 세 개의 명령으로 무엇이 잘못됐는지 알 수 있다면, 재부팅부터 시작하지 마십시오.
2. **런타임을 고치고, 상대의 데이터는 절대 건드리지 않습니다.** 의존성 복구는 괜찮고, 프로젝트 삭제는 아닙니다.
3. **모든 복구는 기록을 남깁니다**: 누가, 어느 파일, 어느 검증 명령, 무슨 결과.
4. **복구 스크립트도 같은 암호화 채널로 다닙니다.** 제3자 점프 호스트도, 잠깐 연 공인 포트도 없습니다 — **경계는 불이 났을 때 가장 깨지기 쉬우므로 미리 고정해야 합니다.**

**Four rules for repair:** ① read-only diagnosis first; ② fix the runtime, never the other side's data; ③ every repair leaves a record; ④ repair scripts travel the same encrypted channel.

**실제 방향 감각:** 스마트폰이 고장 나면 데스크톱이 대기 콘솔이고, 데스크톱이 고장 나면 스마트폰이 그렇습니다. 둘이 동시에 고장 나는 일은 어느 한쪽보다 훨씬 드물고, 원인도 거의 겹치지 않습니다 — 하나는 Android 업데이트, 다른 하나는 Windows 절전입니다. **그래서 상주 인스턴스 두 대가 상주 하나 + 관리 대상 기기 더미보다 낫습니다.**

**A real sense of direction:** when the phone breaks, the desktop is the standby console; when the desktop breaks, the phone is. **That is why two resident instances beat one resident plus a pile of managed devices.**

### 기기 간 도구 호출 하나, 처음부터 끝까지 / One cross-machine tool call, end to end

```
당신(스마트폰): "이 이미지 배치를 데스크톱 GPU로 돌려줘"
  ▼
C의 agent: 로컬이 부적합하다고 판단 → W의 도구를 고름
  ▼
C ── tools/call(gpu_batch, {dir: "inbox/2026-12", out: "out/1203"}) ──▶ W:<mcp-port>
  ▼
W: token과 경로 검증 → 자기 프로세스에서 GPU 실행 → 산출물 기록
  ▼
W ── {count, out_dir, summary} 반환 ──▶ C
  ▼
C ── GET /file?name=out/1203/summary.json ──▶ W        (청크 다운로드)
  ▼
C: 결과를 메모리에 기록 → "완료, 중복 그룹 37개"
  ▼
W: 프로세스 종료, VRAM 반환 (필요할 때 시작하고, 끝나면 해제)
```

**마지막 단계에 주목하십시오.** 도구 호출은 상주 서비스가 아닙니다: GPU는 이 호출 동안만 잡히고 종료 시 반환됩니다. **능력은 상주하고, 점유는 상주하지 않습니다.** 둘을 혼동하면 잊힌 프로세스 하나가 데스크톱에 무기한 진을 칩니다.

**Note the last step.** A tool call is not a resident service: the GPU is held for this call only and released on exit. **The capability is resident; the occupancy is not.** Confusing the two lets one forgotten process camp on the desktop indefinitely.

### 하나의 암호화 망 위의 다섯 가지 용법 / Five uses of one encrypted overlay

따로 풀어 쓸 가치가 있습니다. 이 층이 다섯 가지를 동시에 나르는데, 사람들은 다섯 개의 스택이 필요하다고 생각하기 때문입니다. **실제로는 한 링크의 다섯 가지 용법입니다:**

**Worth spelling out separately, because this layer carries five things at once and people assume five separate stacks. It is really five uses of one link:**

| # | 용법 / Use | 프로토콜과 형태 / Protocol and shape | 채널 / Channel | 인증 / Auth | 대표 사례 / Typical case |
|---|---|---|---|---|---|
| 1 | **token 호출과 데이터 전송** / **token calls and data transfer** | HTTP JSON + 청크 다운로드 / HTTP JSON plus chunked download | 태스크 채널, 파일 엔드포인트 / task channel, file endpoint | `X-Dsh-Mesh-Token` | 위임, 결과, GB급 산출물 / dispatch, results, GB-scale artefacts |
| 2 | **게이트웨이 연동** / **gateway interlink** | OpenAI 호환 `/v1` / OpenAI-compatible `/v1` | 게이트웨이 포트 / gateway port | 호출자마다 API key 하나 / one API key per caller | 데스크톱이 스마트폰의 할당량을; 스마트폰이 데스크톱의 로컬 모델을 / desktop uses the phone's quota; phone uses the desktop's local model |
| 3 | **MCP 상호 호출** / **MCP mutual calls** | JSON-RPC `tools/list` · `tools/call` | MCP 포트 / MCP port | 같은 token / the same token | GPU, 빌드, 캡처, 뷰 트리 / GPU, builds, capture, view tree |
| 4 | **양방향 SSH** / **SSH both ways** | SSH와 포워딩 / SSH and forwards | `:<ssh-port>` | 방향마다 키 하나 / one key per direction | 문제 해결, 일회성 명령, 콘솔 포워딩 / troubleshooting, one-off commands, console forwarding |
| 5 | **상호 복구** / **mutual repair** | 1과 4의 혼합 / a mix of 1 and 4 | SSH와 태스크 채널 / SSH and the task channel | 키 + token / keys plus token | 한쪽이 죽으면 다른 쪽이 고침 / one side down, the other fixes it |

#### 암호화와 관통이 각각 덮는 것 / What encryption and traversal each cover

| 계층 / Layer | 해결하는 것 / Solves | 해결하지 않는 것 / Does not solve |
|---|---|---|
| **오버레이 / overlay** | NAT 관통(홀 펀칭, 실패 시 릴레이), 노드 간 링크 암호화, 고정 가상 주소 / NAT traversal (hole punching, relay on failure), link encryption between nodes, fixed virtual addresses | 누가 그 포트를 부를 수 있는가 — 그건 애플리케이션 계층 / who may call a port — that is the application layer |
| **애플리케이션 / application** | token, 키, 소스 제한, 터널 인터페이스에만 바인딩 / tokens, keys, source restriction, binding the tunnel interface only | 링크 수준 도청 — 그건 네트워크 계층 / link-level interception — that is the network layer |

**기억할 두 문장: 암호화는 인가가 아니고, 홀 펀칭은 공인 포트가 아닙니다.** 오버레이는 도달성을 풀고; token과 키가 권한을 정하고; 바인딩이 노출면을 정합니다(터널 인터페이스만 — 절대 `0.0.0.0`, 절대 공인 쪽).

**Two sentences worth keeping: encryption is not authorisation, and hole punching is not a public port.** The overlay solves reachability; token and keys decide permission; binding decides exposure (tunnel interface only — never `0.0.0.0`, never the public side).

#### 왜 포트 포워딩이 아닌가 / Why not port forwarding

| 접근 / Approach | 노출 / Exposure | 실패 방식 / Failure mode |
|---|---|---|
| 공인 IP + 포트 포워딩 / public IP plus port forwarding | 인터넷 전체가 시도 가능; 스캐너가 매일 시도 / the whole internet can try; scanners try daily | 약한 자격 증명 하나가 침해 / one weak credential is a breach |
| 제3자 터널 서비스 / third-party tunnel service | 트래픽이 남의 상자를 지남 / traffic crosses someone else's box | 벤더가 종료하거나, 조이거나, 차단됨 / the vendor shuts down, throttles, or gets blocked |
| 오버레이 + 앱 계층 인증 / overlay plus app-layer auth | 키를 가진 노드만 도달 / only nodes with keys can reach | 노드가 끊겨도 재연결하고 재개 / a node drops, reconnects, resumes |

**세 번째 줄은 더 안전한 포트 포워딩이 아니라 전제를 바꾸는 것입니다: 망 경계를 더는 신뢰하지 않습니다.** 모든 연결이 인증을 지나고, 모든 서비스가 마땅한 것만 바인딩하며, 망 전체를 한 번에 끌 수 있습니다 — 포트 포워딩은 어느 것도 허용하지 않습니다.

**The third row is not a safer port forward; it changes the premise: the network boundary is no longer assumed trustworthy.**

#### 한 줄로 / In one line

**관통은 길을 찾고, 암호화는 길을 가리고, token과 키는 문에서 암호를 확인하며, 바인딩은 문이 어느 벽에 있는지를 정합니다.** 네 가지 일, 네 명의 주인; 하나를 빼면 연동이 더는 서지 않습니다.

**Traversal finds the way, encryption hides the road, tokens and keys check the password at the door, and binding decides which wall the door is on.** Four jobs, four owners; drop one and the interlink no longer holds.

### 단선, 재부팅, 주소 드리프트 / Disconnects, reboots, address drift

| 고장 / Fault | 증상 / Symptom | 복구 / Recovery | 검증 / Verify |
|---|---|---|---|
| 오버레이 다운 / overlay down | 가상 주소에 닿지 않음 / virtual address unreachable | keeper가 재연결, 백오프 5초–5분 / keeper reconnects, backoff 5 s to 5 min | `ping <virtual-ip>`, 다음에 노드 목록 / then the node list |
| 터널 다운 / tunnel down | 로컬 포워드 포트 죽음 / local forward port dead | keeper가 재연결; 키는 그대로 / keeper reconnects; keys untouched | 로컬 `curl`이 상대 페이지 반환 / local `curl` returns the far page |
| 브리지 종료 / bridge exited | `tools/call`이 연결 거부 / `tools/call` gets connection refused | 슈퍼바이저가 재시작; flock이 중복 방지 / supervisor restarts it; flock prevents doubles | 포트가 `0.0.0.0`이 아니라 터널 주소에 바인딩됨 / port bound to the tunnel address, not `0.0.0.0` |
| 상대 재부팅 / far side reboots | 한동안 전면 중단 / total outage for a while | 자동 기동 목록이 서비스를 올림; 호출자는 재시도 / boot list brings services up; callers retry | 스레드 유지, 옛 결과 조회 가능 / thread intact, old results fetchable |
| 주소 드리프트 / address drift | 프로세스는 떠 있으나 잘못 바인딩 / process up, bound wrong | 시작 시 인터페이스 주소를 읽고, 없으면 루프백 / read the interface address at start, fall back to loopback | `ss -lntp`가 바인딩된 주소를 보여줌 / `ss -lntp` shows the bound address |

**부팅 순서는 중요하지 않습니다.** 어느 쪽이 먼저든: 먼저 뜬 쪽이 기다리고, 다른 쪽이 뜨면 도달 가능해집니다. **순서 독립성은 강한 요구 사항입니다** — "이쪽을 먼저 띄워야 한다"가 필요한 것은 인프라가 아닙니다.

**Boot order does not matter.** Either side first: the early one waits, and once the other is up it becomes reachable. **Order independence is a hard requirement** — anything that needs "start this one first" is not infrastructure.

### 포트 맵과 자체 점검 / Port map and self-check

```sh
# 1. 오버레이: 노드가 있고 주소가 맞는가
easytier-cli node | grep -E '<c-name>|<w-name>'

# 2. 노출면: MCP와 태스크 포트가 터널 주소에만 나타나는가
ss -lntp | grep -E ':(<mcp-port>|<mesh-port>)'
#    기대: 10.<a>.<b>.<c>:<mcp-port> ...  0.0.0.0 이나 *:<mcp-port> 아님

# 3. 인증: token 없이는 거부되어야 함
curl -s -o /dev/null -w '%{http_code}\n' http://10.<a>.<b>.<w>:<mcp-port>/tools/list
#    기대: 401

# 4. 도구 목록: token이 있으면 나열됨
curl -s -H "X-Dsh-Mesh-Token: <secret>" http://10.<a>.<b>.<w>:<mcp-port>/tools/list | head

# 5. 단일 인스턴스: 잠금을 쥔 프로세스가 정확히 하나
ls -l /run/<bridge>.lock && ps -o pid,args -p "$(cat /run/<bridge>.lock)"
#    잠금 파일에 pid가 없으면 fuser나 ss -lntp로 점유자를 찾습니다
```

**엔드포인트 경로는 구현에 따라 다릅니다** — 위의 `/tools/list`는 예시이며, 실제로 노출하는 경로로 바꾸십시오. 판정 기준은 "token 없이 401, 있으면 200"이고 경로 이름이 아닙니다.

**Endpoint paths depend on your implementation** — `/tools/list` above is illustrative; use the path you actually expose. The criterion is "401 without a token, 200 with one", not the path name.

**점검 목록의 요점은 실행 자체가 아니라, 다음에 뭔가 깨졌을 때 증거를 갖는 것입니다.** 이 다섯 줄이 모든 계층을 덮고, 어느 것이 실패하든 고장을 국소화합니다.

**The point of the checklist is not the run itself but having evidence next time something breaks.** These five lines cover every layer; whichever fails localises the fault.

### 경계와 규율 / Boundaries and discipline

| 항목 / Item | 기본값 / Default | 비고 / Note |
|---|---|---|
| 내 기기만 / own devices only | 강제 / hard | 이 망에는 당신의 스마트폰, 데스크톱, 서버만 있음 / this mesh holds only your phone, desktop and server |
| 익명 호출 / anonymous calls | 없음 / none | 두 채널이 token 하나를 공유; 인증 없는 스위치는 없음 / both channels share one token; there is no no-auth switch |
| 쓰기 도구 / writable tools | 이름을 명시 / explicit names | 읽기와 캡처는 별도 도구; 쓰기는 호출 전에 보임 / reads and captures are separate tools; a write is visible before it is called |
| 큰 페이로드 / large payloads | 파일 엔드포인트 / file endpoint | 화이트리스트 디렉터리만, 절대 경로 없음, `..` 없음 / whitelisted directories only, no absolute paths, no `..` |
| 결과가 큰 동작 / consequential actions | 사람에게 남김 / left to the human | 데이터 삭제, 시스템 설정 편집, 운영 서비스 조작은 지시에 "멈추고 물어보라"를 담아야 함 / deleting data, editing system config, touching production services must carry "stop and ask" in the instruction |

**세 가지 강규칙:** 능력은 공유하되 권한은 아니다; 깨진 채널은 즉흥적으로 때우지 말고 크게 실패해야 한다; 그리고 브리지는 공인 인터넷에 절대 닿지 않고, `0.0.0.0`에 절대 바인딩하지 않으며, 인증 없이 절대 돌지 않는다 — 예외 없음, "잠깐만 열기"라는 구멍도 없음.

**Three hard rules:** capability is shared, authority is not; any broken channel must fail loudly rather than improvise; and the bridge never touches the public internet, never binds `0.0.0.0`, and never runs without auth — no exceptions, no "temporarily open" loophole.

### 앞뒤 절과의 관계 / How it fits

- **앞앞 절(원격 제어)**: 사람이 기기에 닿습니다 — 망 + SSH. 이 절은 그것을 양방향으로 넓힙니다.
- **앞 절(다중 기기 협업)**: 작업을 어떻게 넘기는가. 이 절은 능력을 직접 부르는 방법을 더합니다.
- **이 절**: 채널별 재연결, 바인딩, 인증, 실패 의미론 — "연결된다"를 "믿을 만하다"로 바꿉니다.
- **다음 절(호스트 공존)**: 다시 단일 기기로 돌아와, 이 모든 것이 일상용 폰과 어떻게 공존하는지.

- **Two sections back (remote control)**: a human reaches devices — network plus SSH. This section extends it to both directions.
- **Previous section (multi-device cooperation)**: how a task is handed over. This section adds how a capability is called directly.
- **This section**: per-channel reconnect, binding, auth and failure semantics — turning "it connects" into "it is dependable".
- **Next section (host coexistence)**: back to one machine, on how all of this coexists with a daily phone without fighting it.

링크를 한 번 세우면 네 가지가 옵니다: **안정된 주소, 사람이 들어가는 뒷문, 태스크 채널, 도구 브리지.** 데모와 인프라의 차이는 정확히 위의 네 열 — 바인딩, 인증, 단일 인스턴스, 실패 의미론입니다.

**Set the link up once and you get four things: stable addresses, a human back door, a task channel, and a tool bridge.** The difference between a demo and infrastructure is exactly the four columns above — binding, auth, single instance, and failure semantics.

## 호스트 공존 설계 / Host coexistence design

이 이중 구성의 어려운 점은 '돌리는 것'이 아니라 '돌린 뒤에도 호스트를 평범한 스마트폰으로 쓸 수 있는 것'입니다. 세 가지 공학적 결정:

1. **데이터와 모듈 디렉터리 분리 / Data decoupled from the module dir** — 런타임 데이터를 모듈 디렉터리 밖에 둡니다. 따로 백업할 수 있고, 다중 인스턴스가 가능하며, 업그레이드해도 데이터가 사라지지 않습니다 / Runtime data lives outside the module directory — independently backupable, multi-instance capable, survives upgrades
2. **권한 부여 면의 수렴 / Narrowed authorization surface** — root 권한 부여는 전용 브리지를 거칩니다. 호스트 계층에 범용 `su` 바이너리를 남기지 않고, 승격마다 감사할 수 있습니다 / Root authorization flows through a dedicated bridge; no generic `su` binary on the host, every elevation auditable
3. **서비스 형태 자동 기동 / Service-mode autostart** — 호스트 측 구성 요소는 상주 시스템 서비스로 동작하고 부팅 시 자동으로 뜹니다. 수동 조작이 필요 없습니다 / Host-side components run as persistent system services, auto-started at boot, with zero manual user action

셋 다 공학적으로 정당한 이유(백업 가능·감사 가능·재현 가능)로 성립합니다. 부수 효과로 '환경 베이스라인이 모두에게 주어지는 기본값이 아니게' 되므로, 기본 베이스라인을 기준으로 판정하는 앱이 오판하지 않게 되고 일상 앱과 워크스테이션이 **한 기기에서 공존**합니다. 결제, QR 스캔, Ghidra 빌드가 서로 방해하지 않습니다.

**이 세 가지 결정의 진짜 목적은 '완성형'입니다**: 끝나고 나면 '이상한 것을 넣은 시험기'가 아니라 일상의 주력 기기가 됩니다. 내야 할 결제는 통하고, 읽어야 할 QR은 읽히고, 돌려야 할 빌드는 돌아갑니다 — 같은 한 대 위에서 동시에. 이것이 이 구성의 종점이고, 만지는 일 자체가 목적이 아닙니다.

**What these three decisions are really for is the finished form**: afterwards it is no longer "a test phone with odd things installed" but an everyday primary device. That is the end state, not the tinkering.

절차는 아래 '조립 절차 상세' §4를 참고하세요.

---

## 실측 소비전력 / Measured power profile

배터리 인터페이스 직접 판독(8300 mAh, 건강도 100%):

| 시나리오 / Scenario | 전류 / Current | 전력 / Power | 예상 가동 / Runtime est. |
|---|---|---|---|
| 깊은 대기(에이전트 상주, 화면 꺼짐) / Deep idle (agent resident, screen off) | 250–650 µA | 1–3 mW | 수 주 / weeks |
| AI 세션 중(편성 + 네트워크 왕복) / Active AI session (orchestration + network) | 약 400–600 mA | 1.5–2.5 W | 3–5 h |
| 단일 코어 최대 부하(컴파일/분석) / Single-core full load (compile/analysis) | 약 900 mA | 약 4 W | — |
| Ghidra 중분석(멀티코어 JVM) / Ghidra heavy analysis (multi-core JVM) | — | 4–6 W | 약 1.5 h |

**요점 / Key takeaways:**

- **이 구성의 전력 이점: 상주해 있되 아무 일도 하지 않는 에이전트의 소모는 밀리와트급** — 에이전트 프로세스가 살아 있어도 아무것도 하지 않으면 기기는 원래의 깊은 대기 하한으로 돌아갑니다. 일반 기기보다 전기를 더 먹지 않습니다 / The form factor's power advantage: a resident-but-idle agent costs milliwatts — the phone returns to deep-idle baseline, no more drain than a stock phone
- **무거운 작업에만 전력을 씁니다** — Ghidra나 컴파일은 1.5시간 정도의 한 방입니다. 이는 '워크스테이션 모드'로, 전원을 꽂아 끝내고, 끝나면 뽑습니다. 상시 상태가 아닙니다 / Heavy power only for heavy work: Ghidra/compile jobs last ~1.5 h bursts — workstation mode, plug in, finish, exit; not a persistent state
- 일상적 사용(AI 세션 + 대기 혼합)이면 하루 종일 갑니다. 지속적 중분석에는 외부 전원을 권합니다 / Mixed daily usage (AI sessions + idle) lasts a full day with ease; sustained heavy analysis wants external power

---

## 대가(솔직하게) / The costs (honest)

- **공존 조정 전에는** 일부 금융 앱이 정상적으로 시작되지 않을 수 있습니다. §4의 세 가지 결정은 바로 이를 해결하기 위한 것이고, 끝나면 평소대로 쓸 수 있습니다. 다만 결과는 모델·OS 버전·앱 버전에 따라 다르므로 **직접 검증하세요**. 검증하지 않은 기기에서 일상 주 사용을 바로 대체하지 마세요 / **Before coexistence tuning**, some finance apps may refuse to start. Once §4 is done they work normally — but results vary by model, OS version and app version. **Verify yourself.**
- 유지보수는 본인 몫입니다. 커널 호환성, 의존성 관리, 메모리 회수 전부 / Maintenance is yours: kernel compatibility, dependency governance, memory reclamation
- 두 번째 상주 인스턴스는 두 번째 업그레이드 경로, 키 세트, token 로테이션을 뜻합니다. 기기 간 링크는 고장 지점이 늘어나므로 자체 점검과 기록은 선택이 아닙니다 / A second resident instance means a second upgrade path, key set and token rotation; the cross-machine link adds failure surface, so self-checks and logs are not optional
- 사례가 드물어 StackOverflow에 답이 없습니다. 전부 직접 파고들어야 합니다 / Rarity means no StackOverflow answers — you debug everything yourself
- **벽돌이 될 수 있는 기기입니다.** 주 사용 기기에서는 시도하지 말고, 예비 기기에서 복구 절차를 한 번 직접 밟아 두세요 / **It is a device that can brick.** Keep it off your daily driver, and rehearse the recovery chain on the spare unit first

---

## 조립 절차 / Build walkthrough

0에서 1까지. 절차는 모두 공개 기술이고, 어려운 점은 통합의 규율입니다.

1. **호스트 측 모듈 계층 / Host-side module layer** — 모듈 관리자에서 두 개 설치: chroot 수명주기 관리와 이 구성의 호스트 브리지
   ![모듈 관리자(chroot 관리와 브리지)](docs/screenshots/01-module-manager.jpg)
2. **chroot 수명주기 / chroot lifecycle** — 시작/중지/백업을 전용 앱에서 관리. 마운트와 네임스페이스 로그가 실시간 출력되고, 부팅 자동 기동은 체크 하나
   ![Ubuntu chroot 관리자](docs/screenshots/02-ubuntu-chroot-manager.jpg)
3. **공존 조정 / Host coexistence tuning** — 위 세 항목(데이터 경로 분리, 권한 브리지, 서비스 자동 기동)을 조정
4. **가상 디스플레이 테스트 / Virtual display for testing** — 대상 앱을 격리된 보조 화면에서 띄워 관찰·조작. 메인 화면은 점유되지 않습니다
   ![가상 디스플레이 모니터 패널이 있는 웹 UI](docs/screenshots/04-web-ui-virtual-display.jpg)
5. **호스트는 일상 스마트폰 그대로 / The host stays a daily phone** — 런처, 상용 앱, 시스템 모니터링 그대로. AI는 상태 표시줄 캡슐로 상주
   ![상태 캡슐이 있는 호스트 홈 화면](docs/screenshots/11-host-home-a.jpg)
6. **브라우저 내 워크벤치 / Browser-based workbench** — 폰 브라우저로 에이전트의 웹 콘솔을 엽니다. 지시·파일·세션이 한 화면에
   ![웹 UI 시작 화면](docs/screenshots/03-web-ui-start.jpg)
7. **모델 연결 / Model onboarding** — 여러 제공자(로컬 집계 게이트웨이 포함)를 설정하고 언제든 교체
   ![모델 제공자 설정](docs/screenshots/08-model-providers.jpg)
8. **세션 실행 / Sessions in flight** — 컨텍스트 통계, 에이전트 편성 뷰, 명령 팔레트, 플러그인 마켓, 주문형 도구 로딩
   ![명령 팔레트](docs/screenshots/10-command-palette.jpg)
   ![컨텍스트 통계](docs/screenshots/05-context-stats.jpg)
   ![에이전트 편성 뷰](docs/screenshots/06-agent-fleet.jpg)
   ![플러그인 마켓](docs/screenshots/07-plugin-market.jpg)
   ![주문형 도구 상자](docs/screenshots/09-lazy-toolbox.jpg)

---

## 전체 배포 절차 / Full deployment walkthrough

이것은 0에서 1까지의 실행 가능한 절차입니다. 첫 모듈 설치부터 마지막 검증 명령까지. 각 단계마다 확인 명령이 있습니다 — **이전 단계가 통과하지 않으면 다음으로 가지 마세요.** 중간에 반쯤 만든 상태로 막히는 것이 처음부터 다시 하는 것보다 시간이 더 듭니다.

> **먼저 경계를 분명히 합니다.** 아래는 **대략적인 흐름**이며, 글자 하나까지 그대로 돌아가는 설치 스크립트가 아닙니다. 모듈명, 패키지명, 포트, 경로, 자동 기동 방식은 모두 이 기기에서의 선택입니다 — 기종, OS 빌드, 취향이 바뀌면 전부 바뀝니다. **이 흐름이면 같은 형태를 복제할 수 있지만, 모든 결정을 대신해 주지는 않습니다.** 어디가 직접 정할 부분인지는 각 절에 「교체 가능」으로 표시합니다.
>
> **Read this first.** What follows is a **rough flow**, not a character-for-character install script.

### 순서가 중요합니다 / The order matters

```
0단계    예비 기기 + 복구 경로 연습
0.5단계  네트워크 도달성 자체 측정 (안 되면 미러／오프라인)
1단계    호스트 모듈: chroot 컨테이너
2단계    chroot 내부: Node.js 22
3단계    chroot 내부: DSH 본체
4단계    DSH 플러그인: 로컬 인증 생략 → 메모리
5단계    호스트 모듈: AI Mobile Use (타일 + 캡슐 + 가상 디스플레이)
6단계    자동 기동: 위를 부팅 시점에 연결
7단계    공존 조정 (아래 §4)
8단계    수용 체크리스트
```

**왜 이 순서인가**: 1~4단계는 chroot 내부만 건드립니다. 실패해도 호스트는 무사하고, 통째로 지우고 다시 할 수 있습니다. 5단계부터 호스트 측 서비스와 진입점을 건드리므로 실패가 기기 전체에 미칩니다. **위험을 층으로 나누고, 되돌리기 쉬운 것부터 합니다.**

**Why this order**: steps 1–4 touch only the inside of the chroot — mistakes leave the host untouched. From step 5 you touch host-side services and entry points, where mistakes affect the whole device. **Layer the risk.**

---

### 사전 준비 · 네트워크와 의존성 확보 / Prerequisite · network and dependency sources

**이 절은 1단계보다 먼저 읽으세요.** 배포 과정에서는 세 종류의 호스트에서 파일을 받습니다. 도달성은 네트워크 환경에 따라 크게 달라서, 같은 명령이 어떤 곳에서는 10초, 다른 곳에서는 몇 분 타임아웃이 됩니다. 설치 전에 받을 수 있는지부터 확인하세요.

| 받는 것 / What | 기본 주소 / Default | 용도 / Used for |
|---|---|---|
| Node.js 바이너리 | `nodejs.org/dist` | 2단계 |
| DSH 및 플러그인 | `registry.npmjs.org` | 3~4단계 |
| 모듈과 Releases | `github.com` | 1·5단계 |

**먼저 자체 측정, 추측 금지**

```sh
for u in https://nodejs.org/dist/ https://registry.npmjs.org/ https://github.com; do
  printf "%-32s " "$u"
  curl -s -o /dev/null -m 10 -w "%{http_code} %{time_total}s\n" "$u"
done
```

읽는 법:

- **`200` + 2초 미만** — 직결 가능. 기본 주소로 진행
- **`200` + 10초 초과** — 통하지만 느림. 미러로 바꾸지 않으면 설치 중 타임아웃이 납니다
- **`000` 또는 타임아웃** — 이 환경에서 도달 불가. 해당 계통만 교체
- **셋 다 통할 필요는 없습니다.** 실패한 것만 바꾸세요

---

#### Node.js: 미러 / Node.js mirrors

공식 주소가 느리거나 막히면 동일 내용 미러를 씁니다. 모두 Node 공식 배포 파일을 그대로 복제하는 공개 미러입니다.

| 미러 / Mirror | 베이스 URL / Base URL |
|---|---|
| Aliyun | `https://mirrors.aliyun.com/nodejs-release/` |
| Huawei Cloud | `https://mirrors.huaweicloud.com/nodejs/` |
| Tencent Cloud | `https://mirrors.cloud.tencent.com/nodejs-release/` |
| Tsinghua TUNA | `https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/` |
| npmmirror | `https://npmmirror.com/mirrors/node/` |

사용법: 공식 URL의 접두부를 통째로 미러 베이스로 바꾸고, 경로와 파일명은 그대로 유지합니다.

**`curl`에는 `-L`이 필수입니다.** 일부 미러(npmmirror 등)는 실제 파일로 302를 반환합니다. `-L`을 빼면 수백 바이트짜리 리다이렉트 페이지만 받고, 나중에 압축 해제에서 "유효한 xz 파일이 아님"으로 실패합니다 — 이 오류는 진짜 원인을 가리키지 않습니다.

```sh
curl -fL -o node.tar.xz "https://<미러 베이스>/v22.19.0/node-v22.19.0-linux-arm64.tar.xz"
```

**미러 간 속도 차이는 몇 배에 이릅니다.** 목록의 첫 번째를 그냥 쓰지 말고, 같은 시각에 재서 가장 빠른 것을 고르세요.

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

앞 100 KB만 받으므로(`--range`) 몇 초 만에 결과가 나오고 트래픽도 아끼게 됩니다. `--range` 요청의 기대 상태 코드는 **`206`**(부분 콘텐츠)이며 `200`이 아닙니다. `206`에 시간이 짧으면 좋은 미러입니다.

작성 시점 참고값: 네 미러 모두 첫 100 KB를 0.2~0.5초에 반환했고, 30 MB 전체는 6~11초 걸렸습니다 — **첫 패킷이 빠르다고 전체가 빠른 것은 아닙니다.** 두 지표를 함께 보세요.

```sh
# 공식 / official
https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
# 미러 (칭화 예) / mirror (TUNA example)
https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
```

**다운로드 후 반드시 검증하세요.** 미러는 늦거나 잘못 동기화될 수 있고, 해시가 가장 저렴한 확인 수단입니다.

```sh
curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/SHASUMS256.txt -o SHASUMS256.txt
grep "linux-arm64.tar.xz" SHASUMS256.txt
sha256sum node-v22.19.0-linux-arm64.tar.xz
```

두 해시는 **한 글자도 다르지 않아야** 합니다. 다르면 재다운로드, 그래도 다르면 미러를 바꾸세요. 불확실한 바이너리를 들고 진행하지 마세요.

---

#### npm: 레지스트리 전환 / npm: switching registry

`npm i -g @deepseek-ai/dsh`는 기본으로 `registry.npmjs.org`를 씁니다. 느리거나 막히면 응답이 빠른 공개 레지스트리로 돌립니다.

```sh
# 일회성 (이 명령만) / one-off
npm i -g @deepseek-ai/dsh --registry=https://registry.npmmirror.com

# 또는 전역 설정 / or global
npm config set registry https://registry.npmmirror.com
```

현재 값 확인 / check:

```sh
npm config get registry
```

**설치가 끝나면 공식으로 되돌리길 권합니다.** 그러지 않으면 이후 모든 npm 작업이 미러를 거치고, 상류보다 버전이 늦을 수 있습니다.

```sh
npm config set registry https://registry.npmjs.org
```

**미러 운영은 `npx`와 `dsh plugin add`에도 적용해야 합니다.** 아니면 "패키지는 깔렸는데 플러그인을 못 받는" 반쯤 설치된 상태가 됩니다.

```sh
export npm_config_registry=https://registry.npmmirror.com
dsh plugin add dsh-mnemon
unset npm_config_registry
```

---

#### GitHub: 모듈 다운로드 / GitHub module downloads

모듈 zip은 Releases에 있습니다. 속도는 환경차가 커서, 전형적인 증상은 **페이지는 열리는데 파일이 수십 KB/s로만 진행**되는 것입니다.

시도 순서:

1. **시간을 바꿔 본다** — 같은 파일도 시간대에 따라 크게 다릅니다
2. **Releases 직링크를 쓴다** (웹 버튼 대신)
3. **도달 가능한 환경에서 받아 기기로 옮긴다** — 다음 절
4. 그래도 안 되면 경로 자체의 문제입니다. **오프라인으로 끝까지 설치**하고 여기서 멈추지 마세요

---

#### 오프라인 배포 / Offline deployment

가장 확실한 방법이며, **스마트폰 네트워크에 전혀 의존하지 않는 유일한 방법**입니다. 폰에 외부망이 없거나, 데이터가 제한적이거나, 반복 타임아웃이 날 때 씁니다.

방식: 네트워크가 되는 기계에서 셋을 모두 받아 한 번에 기기로 보냅니다.

**도달 가능한 기계에서 / On a connected machine:**

```sh
mkdir ai-host-offline && cd ai-host-offline

# 1) Node.js 바이너리 + 체크섬
curl -fLO https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
curl -fLO https://nodejs.org/dist/v22.19.0/SHASUMS256.txt
sha256sum -c --ignore-missing SHASUMS256.txt

# 2) DSH를 tgz로 (기기에서 의존성 해석을 하지 않게)
npm pack @deepseek-ai/dsh
```

**기기로 보내기 / push to the phone:**

```sh
adb push ai-host-offline /data/local/tmp/
```

또는 파일 관리자로 `/sdcard/Download/`에 두고 chroot 안에서 접근합니다 — 이 기기의 chroot는 `/sdcard`를 내부에 bind 해서 양쪽에서 보입니다.

**기기에서 설치 / install on the phone:**

```sh
mkdir -p /opt && tar -xJf /data/local/tmp/ai-host-offline/node-v22.19.0-linux-arm64.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm

npm i -g --offline /data/local/tmp/ai-host-offline/deepseek-ai-dsh-*.tgz
```

**오프라인 방식의 두 가지 주의점:**

- `npm pack`의 tgz는 **해당 패키지 단독**이며 의존성 트리는 포함하지 않습니다. 의존성도 함께 pack 하거나 `node_modules`째로 가져오세요
- 오프라인 설치는 **그날 묶은 버전**입니다. 업그레이드하려면 같은 과정을 다시 밟아야 합니다. 온라인이 되면 온라인이 편한 이유가 이것입니다

---

#### 그 밖에 막히기 쉬운 지점 / Other things that stall

**시각 오차는 HTTPS를 즉시 깨뜨립니다.** 인증서 검증은 시스템 시각에 의존하고, 갓 뜬 chroot는 어긋나 있을 수 있습니다. 증상은 "https가 이유 없이 전부 실패".

```sh
date -u                          # 현재 UTC 확인
```

**용량은 배수로 잡으세요.** rootfs 전개 + Node + npm 캐시 + DSH 의존성은 다운로드 용량을 훨씬 넘습니다.

```sh
df -h /data /opt
```

**최소 2 GB**는 비워 두세요. 용량 부족의 전형적 증상은 "전개 도중 실패"이고, 메시지가 디스크를 가리키지 않습니다.

**컴파일 성격의 작업은 전원을 꽂고 하세요.** 의존성 설치·대용량 전개·최초 인덱싱은 전력을 계속 쓰고, 중간에 꺼지면 반쯤 쓰인 디렉터리가 남습니다.

**SELinux와 마운트 권한**: chroot 안의 `/sdcard` 바인드는 예상 밖 권한이 되기 쉽고, "파일은 있는데 읽히지 않는다"로 나타납니다.

```sh
ls -ld /sdcard /data/local/tmp
id
```

애매하면 임시 파일은 `/sdcard` 대신 `/data/local/tmp`(호스트에서도 쓰고 chroot에서도 닿음)에 두세요.

**npm 캐시는 조용히 몇 GB를 먹습니다.** 용량이 빠듯하면 지워도 되지만, **설치 도중에는 절대 지우지 마세요**.

```sh
npm cache clean --force          # 모든 설치가 끝난 뒤에만
du -sh ~/.npm
```

---

#### 세 줄 요약 / Three-line summary

1. **먼저 도달성을 자체 측정**하고, 실패한 계통만 교체한다 (전체를 바꾸지 않는다)
2. **미러를 쓰면 반드시 해시 검증**. 편의를 위해 불확실한 바이너리를 들이지 않는다
3. **안 되면 오프라인으로 전환**. 받기와 설치를 나누는 편이 타임아웃과 싸우는 것보다 빠르다

### 1단계 · chroot 컨테이너 모듈 / Step 1 · the chroot container module

**무엇을 쓰나**: ARM64 Android용 Magisk/KernelSU 모듈 형식의 Ubuntu chroot 배포 도구. 이 기기에서는 [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android)(모듈 id `auto_ubuntu`, Ubuntu 26.04 ARM64 rootfs 동봉)를 씁니다.

**What**: a Magisk/KernelSU module that unpacks and boots a full Ubuntu chroot on ARM64 Android. This device uses [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android).

> 주의: 이 저장소는 **라이선스를 명시하지 않았습니다**(GitHub상 no license). 라이선스 미명시는 기본적으로 모든 권리 보유를 뜻하며, 엄밀히는 개인 용도에 한합니다. 재배포 전에 작성자에게 확인하세요.
>
> Note: this repository **declares no license**. Contact the author before redistributing.

**설치**:

1. 저장소 Releases에서 모듈 zip을 받습니다(또는 `git clone` 후 디렉터리를 zip으로).
2. 모듈 관리자에서 "로컬에서 설치"를 골라 zip을 지정합니다.
3. **재부팅하지 마세요.** 설치 스크립트가 하는 일은 하나뿐 — rootfs를 모듈에 하드코딩된 경로로 푸는 것.
4. 터미널에서 `su`로 권한을 얻고 실행 명령(이 모듈은 `Ubuntu`)을 입력합니다. 처음엔 `Login:`이 뜨면 `root`로 로그인.

```sh
su
Ubuntu
# Login: root
```

**확인**:

```sh
mount | grep -c "chroot\|Ubuntu"
cat /proc/mounts | grep -E "(dev|proc|sys).*(Ubuntu|chroot)"
```

chroot 디렉터리에 `/dev`, `/proc`, `/sys`가 bind 되어 있으면 뜬 것입니다. 없으면 안 뜬 것입니다.

**이 단계의 함정**

이 모듈의 실행 스크립트는 rootfs 경로를 **내부에 하드코딩**합니다(`/data/Ubuntu`). 모듈 디렉터리의 `PATH` 파일은 설치 시에만 읽힙니다. 즉:

- 위치를 바꾸려면 `PATH` 파일이 아니라 실행 스크립트 쪽 변수를 고쳐야 합니다(또는 §4.1대로 이동/링크)
- 바꾸기 전에 `grep -rn`으로 **모든** 하드코딩 지점을 나열하세요

```sh
# 건드리기 전에 경로를 쓰는 파일 전부 확인
grep -rn "/data/Ubuntu" /data/adb/modules/*/system/bin/ /data/adb/service.d/ 2>/dev/null
```

**먼저 돌리고 나서 옮기세요.** 첫 배포에서 경로 변경을 동시에 하지 마세요. "안 뜬다"와 "경로를 바꿨다"가 동시에 존재하면 원인 분리가 지옥이 됩니다.

**Get it running before you relocate it.** Never change the path during the first deployment.

---

### 2단계 · chroot 안에 Node.js / Step 2 · Node.js inside the chroot

DSH는 Node.js 22를 요구합니다. chroot 안의 배포판 Node는 대개 너무 낡았습니다. `apt install nodejs`로 버전을 걸지 마세요.

```sh
# chroot 안에서
uname -m                       # aarch64 여야 함
apt update && apt install -y curl xz-utils
curl -fsSL https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz -o /tmp/node.tar.xz
mkdir -p /opt && tar -xJf /tmp/node.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm
```

**확인**:

```sh
node -v     # v22.x 가 나와야 함
npm -v
```

**glibc가 낡은 경우**

Node 22 공식 바이너리는 비교적 최신 glibc를 요구합니다. `node -v`가 `GLIBC_2.xx not found`로 죽으면:

```sh
ldd --version | head -1        # 현재 glibc 확인
```

요구 버전보다 낮으면 두 가지 중 하나입니다. glibc 호환 Node 빌드를 쓰거나, chroot 안의 배포판을 올리세요(이 기기는 Ubuntu 26.04라 glibc가 충분히 새롭습니다). **출처 불명의 서드파티 빌드로 덮지 마세요** — 버전 불일치는 설치를 안 한 것보다 원인 파악이 어렵습니다.

---

### 3단계 · DSH 배포 / Step 3 · deploy DSH

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

세 인자 모두 필수입니다:

- `--profile web` — 웹 UI용 플러그인 묶음을 로드
- `--port 3080` — 고정 포트. 타일·캡슐·워치독이 모두 3080을 찾습니다
- `--no-open` — 폰 chroot 안에는 띄울 기본 브라우저가 없습니다. **빼면 브라우저를 열려는 단계에서 멈추고, 프로세스는 살아 있는데 절대 바인딩하지 않습니다**

**먼저 수동으로 돌리세요.** 수동이면 출력이 전부 보여서 어디서 실패했는지 한눈에 보입니다. 서비스에 맡기는 건 6단계에서.

**Run it by hand first.** Manual runs print everything.

**확인**(다른 chroot 터미널):

```sh
ss -ltnp | grep 3080
# 기대: LISTEN 127.0.0.1:3080  users:(("node",...))
```

연결되면 계속:

```sh
curl -sI http://127.0.0.1:3080 | head -1
```

**기본값 `127.0.0.1`은 정확하니 그대로 두세요.** "밖에서도 접속하고 싶다"고 `--host 0.0.0.0`을 넣지 마세요 — 기기의 AI 제어권을 LAN에 두는 것이고, 같은 서브넷의 누구나 에이전트를 조작할 수 있습니다.

**Leave it on `127.0.0.1`.** Do not add `--host 0.0.0.0`.

---

### 4단계 · 플러그인 두 개 / Step 4 · two plugins

웹 콘솔에서 플러그인 마켓을 열고 순서대로 설치합니다:

**① 로컬 인증 생략 / local no-auth**

```sh
dsh plugin add github:zhj9709/dsh-local-no-auth
```

효과: `127.0.0.1`에 바인딩된 동안 콘솔에 들어갈 때마다의 로그인 왕복을 생략합니다.

**안전 전제는 단 하나: 루프백에서만 대기할 것.** 공인 또는 LAN 바인딩으로 바꾼 날에는 가장 먼저 이것을 제거하세요. 그러지 않으면 3080은 누구에게도 자격 증명을 요구하지 않습니다.

**Its one and only precondition: loopback only.**

**② 메모리 / memory**

```sh
dsh plugin add dsh-mnemon
```

효과: 3계층 메모리 — 매 턴 주입되는 런타임 계층(약 10 KB 상한), 필요 시 검색하는 문서 계층, 의미 검색의 장기 계층.

**설치 후 DSH를 재시작**하세요. 둘 다 다시 읽어야 합니다.

**두 가지 확인**:

```sh
dsh plugin list | grep -E "no-auth|mnemon"
```

두 번째는 명령으로 확인할 수 없습니다. **새 세션을 열고 지난주에 내린 결정을 물어보세요.** 답하면 메모리 계층이 도는 것입니다.

**두 번째가 압도적으로 중요합니다.** 인증 생략은 10초 아끼는 것에 불과합니다. 메모리 계층은 "이 에이전트에 연속성이 있는가"를 결정합니다. 기억 없는 에이전트는 매번 0에서 시작하고, 영원히 똑똑한 채팅창일 뿐입니다. 그래서 "어떤 모델을 고를까"보다 앞에 옵니다.

**The second matters far more than the first.** No-auth saves ten seconds; memory decides whether the agent has continuity at all.

---

### 5단계 · AI Mobile Use 모듈 / Step 5 · the AI Mobile Use module

**무엇을 쓰나**: `agent_mobile_use_0.8.6_fluidcloud`(패키지명 `com.agent.mobileuse`). 업스트림은 [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android) (MIT).

**What**: module `agent_mobile_use_0.8.6_fluidcloud` (package `com.agent.mobileuse`), upstream [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android) (MIT).

세 가지를 합니다. 하나가 빠지면 구성이 불완전합니다:

| 능력 / Capability | 구성 요소 / Component | 보이는 것 / What you see |
|---|---|---|
| 타일 진입점 / tile entry | 퀵 설정 타일 | 컨트롤 센터에서 한 번 눌러 콘솔 |
| 상태 캡슐 / status capsule | `GlowService` + 캡슐 렌더링 | 상태 표시줄 상주, 탭하면 페이지 넘김 카드 |
| 가상 디스플레이 / virtual display | `vd_server` | 에이전트는 보조 화면에서 조작, 메인 화면은 점유하지 않음 |

**설치**:

1. 모듈 관리자에서 "로컬에서 설치".
2. **설치 직후 재부팅하지 마세요.** 먼저 수동으로 서비스를 한 번 띄워 동작을 확인:

```sh
su -c 'am start-service com.agent.mobileuse/.GlowService' 2>&1 | head -3
```

3. 서비스가 running 인 것을 확인한 뒤 설정에서 타일을 추가.

**함정: 설치 직후 재부팅은 최초 초기화가 안 끝난 상태를 밟을 수 있습니다.** 순서는 "설치 → 수동으로 한 번 기동 → 검증 → 재부팅". **"설치 → 재부팅 → 기도"가 아닙니다.**

**The trap: rebooting right after install can hit an unfinished first-run init.**

**확인**:

```sh
dumpsys activity services com.agent.mobileuse | grep -c "ServiceRecord"
```

0보다 크면 서비스 등록 성공.

---

### 6단계 · 부팅 시 자동 기동 / Step 6 · wire it into boot

여기까지 세 개 모두 수동으로 돕니다. 하지만 **한 번 재부팅하면 전부 사라집니다.** 이 단계에서 연결합니다.

**호스트 측에 씁니다. chroot 안에 쓰지 않습니다.** 이유: chroot 안의 데몬은 마운트 네임스페이스와 함께 죽고, `/dev`도 가져갑니다(§5 참조).

**It goes on the host side, never inside the chroot.** A daemon inside the chroot dies with the mount namespace and takes `/dev` with it.

```sh
# /data/adb/service.d/start-ai-host.sh
#!/system/bin/sh

ROOTFS="/data/Ubuntu"          # 1단계의 실제 경로와 일치시킬 것
DSH_PORT=3080

log() { echo "[$(date '+%F %T')] $*" >> /data/local/tmp/ai-host.log; }

# chroot가 실제로 마운트될 때까지 기다린다 — sleep으로 걸지 말 것
i=0
while [ $i -lt 60 ]; do
  [ -d "$ROOTFS/usr/bin" ] && grep -q "$ROOTFS/proc" /proc/mounts && break
  i=$((i+1)); sleep 2
done

# 멱등: 이미 dsh가 돌고 있으면 두 번째를 띄우지 않는다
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

**세 가지 필수 요건**(§5에서 자세히. 이 스크립트는 자주 깨지므로 다시 적습니다):

1. **멱등** — 생존 확인 후 기동. 아니면 dsh 두 개가 3080을 두고 싸웁니다
2. **스스로 기다림** — 부팅 직후 chroot는 미마운트. `sleep 5`는 도박입니다
3. **스스로 로그를 쓰고 로테이션** — 무인으로 한 달 돌리면 파티션이 찹니다

**확인(이 단계는 재부팅이 필요합니다)**:

```sh
reboot
# 1분 후 다시 접속해서:
ss -ltnp | grep 3080
cat /data/local/tmp/ai-host.log
```

로그에 `dsh started`가 있고 포트가 대기 중이면 자동 기동이 통한 것입니다.

**중요한 함정: `service.d`가 실행하는 것은 최상위 `*.sh`뿐입니다.** 하위 디렉터리 스크립트는 절대 실행되지 않습니다. 잘 정돈된 하위 디렉터리는 잘 정돈된 채로 한 번도 뜨지 않는 구성입니다.

**Critical: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run.**

---

### 7~8단계 / Steps 7–8

공존 조정은 §4, 수용 체크리스트는 §6. 둘 다 끝나야 비로소 일상 기기로 쓸 수 있는 상태가 됩니다.

---

### 일괄 점검 / One-shot check

전부 설치한 뒤, 이것을 실행해 전체가 연결됐는지 봅니다:

```sh
echo "=== chroot ==="        ; grep -c "$ROOTFS" /proc/mounts
echo "=== node ==="          ; nsenter -t 1 -m -- chroot "$ROOTFS" /usr/local/bin/node -v 2>/dev/null
echo "=== dsh 대기 ==="       ; ss -ltnp 2>/dev/null | grep 3080
echo "=== dsh 프로세스 ==="   ; ps -A 2>/dev/null | grep -c "[d]sh --profile"
echo "=== mobileuse ==="     ; dumpsys activity services com.agent.mobileuse 2>/dev/null | grep -c ServiceRecord
echo "=== 자동 기동 ==="       ; ls -l /data/adb/service.d/*.sh 2>/dev/null
```

여섯 줄 모두 타당한 출력이 있으면 체인은 연결된 것입니다. 빈 줄이 있으면 그 단계로 돌아가세요.

---
## 조립 절차 상세 / Build notes

위 여덟 단계는 골격입니다. 여기서부터는 각 단계에서 실제로 사람이 막히는 지점을 씁니다. **시작 전에 0절을 읽으세요.**

> **위는 절차서, 이 절은 그 이유입니다.** 어디서 막히는지, 왜 그런 취사선택인지.
>
> **The walkthrough above is the manual; this section is the reasoning.**

### 0. 예비 기기에서 조립하고, 안정되면 그 기기가 일상 기기가 됩니다 / Build on a spare — then it becomes the daily phone

먼저 목표를 분명히 합니다: **제대로 마무리하면, 최종적으로는 안정적이고 안전하며 주 사용 기기로 쓸 수 있는 일상 기기가 됩니다.** 결제, QR 스캔, 은행, 연락처, 채팅 — 전부 들고 다니는 그 한 대 위에서 돌아갑니다. 이 문서의 OnePlus Ace 6T는 §4 조정과 수용 체크리스트를 모두 마친 뒤 기존 주력기를 대체했습니다. 지금은 이것이 유일한 스마트폰입니다.

다만 **구축 단계**와 **운영 단계**는 다릅니다. 구분하세요:

- **구축 단계**: 루팅, 모듈 설치, 마운트 변경, 워치독 — 벽돌이 될 수 있는 기기에서의 실험입니다. 실수 한 번이면 잃는 것은 연락처와 채팅 기록. 그래서 구축은 예비 기기에서 하고, 주 사용 기기는 건드리지 않습니다.
- **운영 단계**: §4의 세 가지 공존 결정을 끝내고 수용 체크리스트를 모두 통과하면, 기기는 '일상의 주력' 상태로 돌아갑니다. 주머니에 넣는 것은 이 단계입니다.

**이 문서의 기기**: OnePlus Ace 6T. 구축과 조정 동안은 예비 기기로, 완성 후에는 일상 기기로 사용합니다.

**The device documented here**: a OnePlus Ace 6T, used as the spare during build and tuning, then used as a daily phone afterwards.

**Use a spare phone.** The device documented here is a OnePlus Ace 6T kept exclusively as the test unit. The daily driver was never touched.

구체적으로:

- 예비 기기에서 플래싱·fastboot·복구까지 전 경로를 한 번 직접 통과하세요. 스스로 복구할 수 없는 기기는 예비 기기가 아니라 수고만 늘어난 주 사용 기기입니다
- 잃을 수 없는 것은 두지 마세요. 주 계정을 올리지 말고, 유일한 2단계 인증 기기로 쓰지 마세요
- 복구 절차를 종이에 적어 두세요(복구 패키지, fastboot 명령, 필요한 키 조합). 새까만 화면을 앞에 두고 검색할 기분은 나지 않습니다

- Walk the whole recovery chain on the spare phone once — flashing, fastboot, unbrick. A phone you can un-brick yourself is a spare phone; anything less is your daily driver with extra steps.
- Never put anything you cannot lose on it: no primary account, not the sole second-factor device.
- Write the recovery steps down before you start (unbrick package, fastboot commands, key combos). You will not be in the mood to search for them while staring at a black screen.

**이 문서의 기기 / The device documented here**

| 항목 / Item | 값 / Value |
|---|---|
| 모델 / Model | **OnePlus Ace 6T** |
| 위치 / Role | **예비 기기·전용 시험기**. 일상 통신과 결제를 싣지 않음 / **spare unit, dedicated test device** — no daily comms, no payment apps |
| OS | ColorOS (OPPO 계열 / OPPO family) |
| root | KernelSU 계열(SukiSU 브랜치), 커널 수준 / KernelSU family (SukiSU branch), kernel level |

**다른 브랜드는 직접 응용하세요 / Other brands: adapt, don't copy**

이 문서의 구현은 OPPO 계열의 세 가지에 묶여 있습니다. 다른 기기에서는 셋 다 바뀝니다.

| 능력 / Capability | OPPO 계열(이 문서) | 다른 브랜드 / Other brands |
|---|---|---|
| 상태 표시줄 캡슐 / status capsule | Fluid Cloud(유체운) | Xiaomi/Redmi=포커스 알림, vivo/iQOO=아톰 알림, Huawei/Honor=라이브 윈도, Samsung=Now Bar. **API가 제각각이고 공통 계층이 없습니다** / Different APIs, no common layer |
| 모듈 관리자 / module manager | KernelSU 계열(SukiSU / ReSukiSU / APatch 호환) | Magisk 계열은 명령이 같아도 경로와 SELinux 정책이 다릅니다. `service.d`를 비활성화한 커스텀 ROM도 있습니다 / Magisk uses the same commands but different paths and SELinux policy; some custom ROMs disable `service.d` |
| 자동 기동 시점 / autostart timing | 커널 `service.d`가 이른 시점에 실행 | 일부 기기는 벤더 서비스 덮어쓰기 순서가 추가되어 실행 지점을 실기에서 확인해야 합니다 / some devices add vendor service override ordering — verify on hardware |

**응용 방법 / How to adapt**

범용 안내서를 찾지 마세요. 없습니다. 다음 순서로 실기에서 확인합니다.

1. **애초에 루팅이 되는가** — 커널 소스가 공개되었는지, 기존 GKI나 제3자 커널 빌드가 있는지. 없으면 시작하지 않습니다 / **Can it be rooted at all?** Is the model's kernel source available, is there an existing GKI or third-party kernel build. If not, stop.
2. **캡슐을 넘겨받을 수 있는가** — 캡슐 알림 구조를 한 번 관찰하고, 제3자 앱이 등록할 수 있는지 시험합니다. 안 되면 '타일 + 웹 콘솔'로 물러납니다. 진입점 하나를 잃을 뿐 본체는 상하지 않습니다 / **Can the capsule be taken over?** Inspect one capsule notification and test whether a third-party app can register one. If not, drop to tile + web console — you lose one entry point, not the system.
3. **자동 기동이 되는가** — `service.d`가 안 먹으면 `init.d` 상당으로 바꾸거나 포그라운드 서비스 앱으로 대체합니다(대가는 배터리와 상주 유지 난이도) / **Does autostart work?** If `service.d` does nothing, move to an `init.d` equivalent, or fall back to a foreground service app (at the cost of battery life and keep-alive complexity).

**'이 문서와 똑같이' 만들려고 기기를 억지로 비틀지 마세요.** 타일로 콘솔이 열리고, 브라우저로 3080에 닿고, 닫았다 열어도 새 세션이 지난주의 결정을 기억한다 — 이 셋이 성립하면 구성은 성립합니다. 캡슐 이름이 Fluid Cloud인지, APK 이름이 무엇인지는 본질에 영향이 없습니다.

**Do not contort the device to match this document.** Tile opens the console, browser reaches 3080, a new session remembers last week's decisions — those three working is the form factor. Whether the capsule is called Fluid Cloud, and what the APK is named, does not affect the core.

### 1. 호스트 측 두 모듈 / Two host-side modules

이 계층에는 두 구성 요소가 필요하고, 책임은 겹치지 않습니다.

| 구성 요소 / Component | 업스트림 / Upstream | 역할 / Role |
|---|---|---|
| **Ubuntu Chroot** v4.x | 모듈 관리자에서 설치 / module manager | 완전한 ARM64 Linux 유저랜드, 시작/중지/백업/부팅 자동 기동 / full ARM64 Linux userspace; start/stop/backup/boot autostart |
| **AI Mobile Use** (`agent_mobile_use_0.8.6_fluidcloud`) | `guzhou079-arch/deepseek-harness-android` (vd_server·GlowService·ToolMain 포함) | 웹 콘솔의 서비스화 + 타일 진입점 + 상태 캡슐 + 가상 디스플레이 / console-as-a-service, tile entry, status capsule, virtual display |

패키지명은 `com.agent.mobileuse`, 모듈 파일은 `agent_mobile_use_0.8.6_fluidcloud`입니다. 관리자에 보이는 디렉터리 이름은 패키징한 사람에 따라 달라집니다 — 이 기기에서는 `harness_fluid_cloud_unified`로 개명되어 있고, 워치독 스크립트의 `MODDIR`도 맞춰야 템플릿 복원이 조용히 실패하지 않습니다.

세 개의 진입점 / Three entry points:

- **퀵 설정 타일 / Quick-setting tile** — 컨트롤 센터에서 한 번 눌러 콘솔 열기 / one tap in the control centre opens the console
- **상태 표시줄 캡슐 / Status-bar capsule** — 서비스 상태를 상시 표시하고 탭으로 열기. 에이전트 작업 중에는 페이지를 넘길 수 있는 답장 카드가 떠오름 / persistent service state, tap to open; a paged reply card surfaces while the agent works
- **가상 디스플레이 / Virtual display** — 에이전트는 격리된 보조 화면에서 대상 앱을 조작하고, 메인 화면은 점유하지 않음 / the agent drives target apps on an isolated secondary display; your main screen stays yours

**둘은 반드시 함께 설치하고 함께 부팅 자동 기동해야 합니다.** chroot가 유저랜드를, 셸이 진입점과 기동 순서를 맡습니다. 하나만 있으면 반쪽입니다.

**They ship together.** chroot owns the userspace; the shell owns entry points and launch ordering. Either one alone is broken.

이 기기에서는 업스트림을 개조했습니다. `com.agent.mobileuse`는 여기서 **상호작용 기반 시설**을 맡습니다: 워치독, su 브리지, 웹 윈도, 캡슐, 가상 디스크가 모두 여기 관할이고, 가끔 화면을 가져가는 것은 설계된 동작이지 버그가 아닙니다. 다만 뒤집어 말하면, **에이전트가 adb나 접근성으로 메인 화면을 가져가서는 안 됩니다.** 전자는 호스트 구성 요소 자신의 동작이고, 후자는 에이전트의 월권입니다.

### 2. chroot 안에 DSH 설치 / Installing DSH inside the chroot

chroot가 올라오면 내부에 Node.js 22를 설치한 뒤:

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

`--no-open`은 필수입니다. 폰 chroot 안에는 띄울 기본 브라우저가 없습니다. 붙이지 않으면 기동이 '브라우저를 열려는' 단계에서 멈춥니다.

콘솔은 `127.0.0.1`에서만 대기합니다. 폰 자체 브라우저로 `http://127.0.0.1:3080`을 열거나, 타일/캡슐로 바로 들어갑니다.

### 3. 먼저 설치할 두 플러그인 / Two plugins to install first

| 플러그인 / Plugin | 목적 / Purpose |
|---|---|
| **dsh-local-no-auth** | 루프백에서만 재로그인 생략 / skip repeated login on loopback only |
| **dsh-mnemon** | 3계층 메모리: 런타임 주입 → 문서 → 장기 저장소 / three-tier memory: runtime injection → documents → long-term store |

**dsh-local-no-auth는 `127.0.0.1`에서 대기하는 동안에만 의미가 있습니다.** 공인 바인딩을 켠 날에는 먼저 이것을 끄세요. 그러지 않으면 같은 서브넷의 누구나 당신의 에이전트를 조작할 수 있습니다.

**dsh-local-no-auth only makes sense while bound to `127.0.0.1`.** The day you enable public binding, disable it first — otherwise anyone on the subnet can drive your agent.

두 번째는 어떤 모델을 고르는지보다 훨씬 중요합니다. 오늘 연 세션이 지난주의 결정을 기억하는지를 결정하는 것이 이것입니다. 이 구성에서 가장 많이 간과되고, 실제 경험을 가장 크게 바꾸는 계층입니다.

설치 후 `dsh --profile web`을 재시작하세요. 생존 확인 방법: 새 세션의 시스템 프롬프트에 런타임 메모리 스냅숏 절이 나와야 합니다. 없으면 로드되지 않은 것입니다.

### 4. 공존을 위한 조정 / Coexistence tuning

이 구성에서 가장 먼저 부딪히는 벽입니다.

순정 Ubuntu Chroot 모듈은 '클린 설치'를 전제로 설계되었습니다: 고정된 하나의 경로, 범용 마운트 세트, 표준 인가 경로. 단일 기기 실험이라면 문제없습니다. 폰을 **실사용 워크스테이션**으로 만드는 순간 두 가지 충돌이 나타납니다.

- **모듈 업그레이드와 데이터 소유권의 충돌** — 데이터가 모듈 디렉터리 안에 있어 업그레이드 시 덮어써집니다. 백업도 떼어낼 수 없습니다 / **Module upgrades vs. data ownership** — data sits inside the module directory and gets overwritten on upgrade; backups cannot be separated out
- **무결성 베이스라인을 가진 상용 앱** — 많은 앱이 '알려진 경로/알려진 마운트 서명/알려진 인가 산출물'을 환경 베이스라인으로 삼고, 일치하지 않으면 기동을 거부합니다 / **Commodity apps with integrity baselines** — many apps treat "known path / known mount signature / known authorization artifact" as the environment baseline, and refuse to start when the baseline does not match

나머지 절반은 '앱이 심술을 부리는' 것이 아니라, 앱이 자기들 베이스라인으로 판정하는 것뿐입니다. 바꿀 수 있는 쪽은 내 쪽뿐입니다.

#### 4.1 데이터를 모듈 디렉터리에서 분리하기 / Decouple data from the module directory

**이유**: 모듈 디렉터리는 '코드', `rootfs`는 '데이터'입니다. 둘을 묶으면 업그레이드에 데이터가 사라지고, 백업은 모듈 전체 복사가 되고, 다중 인스턴스는 불가능해집니다.

**The reason**: the module directory is code; `rootfs` is data. Bundling them means upgrades destroy data, backups require whole-module copies, and multiple instances become impossible.

```sh
# 1) 서비스 정지(chroot 먼저, 그다음 워치독. 반대로 하면 chroot를 다시 띄웁니다)
<module-manager> stop

# 2) rootfs 이전(소유권과 권한 유지)
mkdir -p /data/ws
mv /data/adb/ubuntu-chroot/rootfs /data/ws/rootfs

# 3) 하드코딩된 경로 전부 수정 — 가장 많이 빠지는 단계
grep -rn "ubuntu-chroot/rootfs" /data/adb/service.d /data/adb/modules

# 4) 기동 후 마운트 지점이 새 경로를 가리키는지 확인
<module-manager> start
mount | grep /data/ws/rootfs
```

**가장 많이 빠지는 것은 3번입니다.** 경로는 모듈 자체의 `chroot.sh`에만 있는 것이 아니라, 워치독·자동 기동 스크립트·백업 스크립트가 각각 하드코딩하고 있습니다. 옮기기 전에 `grep -rn`으로 전체를 훑으세요. 하나를 놓치면 '서비스는 뜨는데 절반이 죽어 있는' 상태가 됩니다.

**Step 3 is the one people skip.** The path is not only in the module's own `chroot.sh` — watchdogs, autostart scripts and backup scripts each hardcode their own copy. `grep -rn` the whole thing before moving. Miss one and the service comes up with half its features dead.

**부산물로서**: 이전 후 런타임 데이터는 '모두가 설치하는 기본 위치'가 아니게 됩니다. 이것은 추가 수단이 아니라 경로 분리의 자연스러운 결과입니다. 어차피 유지보수를 위해 옮기는 것이니, 베이스라인 불일치도 덤으로 사라질 뿐입니다.

**A side effect, not a technique**: after the move, runtime data no longer sits at the one location everyone installs to. You were moving it anyway for maintainability; the baseline mismatch simply stops happening as a consequence.

**롤백**: `mv`로 되돌리고, 경로를 복원하고, 재시작. 상태가 없어 언제든 되돌릴 수 있습니다.

**Rollback**: `mv` it back, restore the paths, restart. Stateless, reversible at any point.

#### 4.2 인가 면 좁히기 / Narrow the authorization surface

**이유**: 호스트 계층에 범용 `su` 바이너리를 두는 것은 기기 위 모든 프로세스에 감사되지 않는 root 진입점을 열어 두는 것입니다. 그 바이너리를 찾은 앱은 누구나 승격할 수 있고, 나중에 누가 했는지도 추적할 수 없습니다. 전용 브리지로 바꾸면 인가 면이 하나의 경로로 모이고, 로그가 남고, 호출자를 특정할 수 있고, 언제든 끊을 수 있습니다. 최소 권한 원칙 그 자체입니다.

**The reason**: a generic `su` binary on the host is an unaudited root entry point for every process on the device — any app that finds it can elevate, and you cannot reconstruct who did. Replace it with a dedicated bridge and the authorization surface collapses to one channel: loggable, attributable, switchable. This is ordinary least-privilege.

| 요점 / Point | 방법 / How |
|---|---|
| 단일 진입 / single entry | 브리지만 승격 가능. PATH에 범용 `su` 없음 / only the bridge elevates; no generic `su` on PATH |
| 호출자 신뢰 / caller trust | 패키지명과 서명으로 호출자 검증 / the bridge validates callers by package name and signature |
| 전량 감사 / full audit | 승격마다 시각·호출자·명령·결과 기록 / timestamp, caller, command and result per elevation |
| 킬 스위치 / kill switch | 스위치 하나로 모든 승격 차단. 제거 불필요 / one switch cuts all elevation, no uninstall needed |
| 최소 능력 / least capability | 필요한 동작(명령 실행, 파일 읽기/쓰기)만 노출. 완전한 셸은 노출 안 함 / expose only the actions you need, never a full shell |

실제로는 보통 이렇게 됩니다: 상주 서비스가 root를 보유하고 로컬 소켓 또는 `127.0.0.1`에서만 대기하며, 클라이언트는 `su -c` 대신 그것을 호출합니다. 브리지 자체는 §4.3과 같은 방식으로 상주시킵니다.

**주의**: 브리지의 허용 목록은 보안 경계이지 편의 설정이 아닙니다. '아무 호출자나 통과'로 열면, 방금 좁힌 인가 면을 그대로 되돌려주는 셈입니다.

**Note**: the bridge's allowlist is a security boundary, not a convenience setting. Opening it to "any caller" hands back the entire surface you just narrowed.

#### 4.3 서비스 형태 자동 기동 / Service-mode autostart

**이유**: 수동 탭, 포그라운드 상주 유지, 'N분마다 재시작'은 모두 자동 기동이 아닙니다. 한 번 재시작하면 전부 사라집니다. 커널의 서비스 디렉터리는 가장 먼저 실행되고 어떤 앱에도 의존하지 않습니다.

**The reason**: manual taps, foreground keep-alive and "restart every N minutes" are not autostart — one reboot clears all of it. The kernel's service directory runs earliest and depends on no app.

```sh
# 여기에 두면 init이 부팅 시 직접 실행합니다. 어떤 앱도 관여하지 않습니다
/data/adb/service.d/<your-name>.sh
chmod 755 /data/adb/service.d/<your-name>.sh
```

세 가지 필수 요건 / Three hard requirements:

1. **멱등이어야 합니다** — 생존 확인 후 기동. 부팅 시 이미 돌고 있을 수 있습니다(수동으로 띄운 것, 지난번 잔여). 무조건 하나 더 띄우면 두 인스턴스가 포트를 두고 싸웁니다 / **Idempotent** — check liveness, then start. Something may already be running; blindly starting another gives two instances fighting for the port.
2. **스스로 기다려야 합니다** — 부팅 직후에는 chroot가 아직 마운트되지 않았습니다. 준비 완료를 폴링하세요. `sleep 5`로 걸면 안 됩니다 / **Self-waiting** — the chroot is not mounted yet at boot. Poll for readiness; never `sleep 5` and hope.
3. **스스로 로그를 쓰고 로테이션해야 합니다** — 무인으로 한 달 돌리면 로그가 파티션을 채웁니다 / **Self-logging with rotation** — a month unattended will fill the partition.

**디렉터리 함정**: `service.d`가 실행하는 것은 **최상위** `*.sh`뿐입니다. 하위 디렉터리에 둔 스크립트는 결코 실행되지 않습니다. 잘 정돈된 하위 디렉터리 구성은 잘 정돈된 채로 한 번도 뜨지 않는 구성입니다. 최상위에 두거나, 전달 스크립트를 최상위에 남기세요.

**Directory gotcha**: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run. A tidy subdirectory layout is a tidy way to never start. Put it at the top level, or leave a forwarder there.

**순서가 중요합니다**: 4.1(경로) → 4.3(자동 기동) → 마지막에 4.2(인가). 반대로 하면 처음 두 개를 편집할 경로가 자신에게 없어집니다.

**Order matters**: 4.1 (path), then 4.3 (autostart), finally 4.2 (authorization). Reverse it and you will find yourself with no usable channel to edit the first two.

**결과는 자기 책임입니다.** 이 셋은 부팅 체인과 인가 체인을 건드립니다. 실패의 모습은 '부팅이 안 된다' 또는 '아무것도 안 뜬다'입니다. 먼저 백업하고, 한 단계씩 검증하고, 셋을 동시에 바꾸지 마세요.

**You own the consequences.** These three touch the boot chain and the authorization chain; the failure mode is "does not boot" or "nothing starts". Back up first, verify each step, and do not change all three at once.

### 5. 워치독의 실제 작성법 / Writing the watchdog

상시 유지는 '일정 간격 재시작'으로 되지 않습니다. 이 기기의 워치독(`bin/watchdog.sh`, host-side guard)이 치른 대가를 먼저 공유합니다.

**아키텍처 철칙: chroot 안에 데몬을 두지 않는다.** 자동 기동, 상시 유지, 생존 확인, 마운트 복구는 모두 Android 측에서 실행하고 `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s`로 들어갑니다. chroot 안에 데몬을 두면 마운트 네임스페이스가 풀리는 순간 함께 죽고, `/dev`도 가져갑니다.

**Architectural rule: zero daemons inside the chroot.** All autostart, keep-alive, liveness checks and mount repairs run on the Android side, entering via `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s`. A daemon living inside the chroot dies with the mount namespace — and takes `/dev` with it.

**단일 인스턴스 잠금은 `mkdir`로. pidfile은 쓰지 않는다.** pidfile은 재부팅을 넘어 남고, PID가 재사용되고, `kill -0`이 성공하고, 다음 인스턴스는 '이미 돌고 있다'고 판단해 종료합니다 — 아무것도 아무것도 감시하지 않는 상태입니다. `mkdir`은 원자적이어서 동시에 하나의 프로세스만 만들 수 있습니다. 만료된 잠금을 빼앗을 때는 `trap`으로 자기 잠금만 지워야 합니다. 그러지 않으면 오래된 인스턴스가 새 인스턴스의 잠금을 지우고 세 번째가 들어옵니다. 실제로 세 개의 워치독이 동시에 돌며 각자 서비스를 띄운 사례가 있습니다.

**Single-instance lock via `mkdir`, never a pidfile.** A stale pidfile survives reboot; the PID gets reused; `kill -0` succeeds; the next instance concludes "already running" and exits — leaving nothing watching anything. `mkdir` is atomic: exactly one process can create it. When seizing an expired lock, the `trap` must remove only your own lock, or the old instance deletes the new instance's lock and a third one walks in.

**생존 확인에 맨 `pgrep -f`를 쓰지 않는다.** 패턴이 자기 자신의 프로세스에 일치합니다. `/proc/$pid/cmdline`을 읽거나, `[b]in/watchdog.sh`의 대괄호 표기로 자기 일치를 피하세요.

**Never run bare `pgrep -f` for liveness.** The pattern matches its own process. Read `/proc/$pid/cmdline`, or use the `[b]in/watchdog.sh` bracket trick to dodge self-matching.

**마운트 복구는 모든 네임스페이스를 돌아야 한다.** 터미널에서 수동으로 띄운 DSH는 holder의 네임스페이스 밖에 있습니다. holder만 고치면 아무것도 안 고친 것입니다. holder, 3080을 대기하는 node, 모든 `dsh --profile` 프로세스를 확인하고 불건전한 것을 고치세요. 각 `mount`에 `timeout 5`를 붙이세요. 그러지 않으면 하나 걸린 네임스페이스가 순회 전체를 멈춥니다.

**Mount repair must walk every namespace.** A DSH started manually from a terminal lives outside the holder's namespace; repairing only the holder repairs nothing. Check the holder, the node listening on 3080, and every `dsh --profile` process — fix whichever is unhealthy. Wrap each `mount` in `timeout 5`, or one hung namespace freezes the whole sweep.

**로그는 스스로 로테이션한다.** 512 KB를 넘으면 마지막 500줄 유지. 무인으로 한 달 돌리면 로그가 파티션을 채웁니다.

**Rotate your own logs.** Above 512 KB keep the last 500 lines. A month of unattended running will fill the partition otherwise.

#### 터미널에 묶이지 않는 마운트 네임스페이스 보유자 / The holder: an unbound mount-namespace keeper

"시스템이 chroot를 죽였다"는 미신이 아니라 Linux의 한 규칙입니다: **마운트 네임스페이스는 프로세스가 보유하며, 마지막 참조가 사라지면 커널이 그 일체를 언마운트한다.** 따라서 chroot를 어느 터미널에서 시작했는지가 생명줄입니다 — 터미널이 닫히면(adb 종료, 터미널 앱 회수, SSH 단절) 터미널의 프로세스 그룹이 자식들과 함께 죽고, bind 되어 있던 `/proc` `/dev` `/sys`가 그 자리에서 사라집니다. 환경은 죽지 않았지만 절름발이가 된 것입니다: 프로세스는 돌아가는데 `/dev/null`이 없어 아무것도 쓸 수 없습니다.

**해법은, 어떤 터미널에게도 소유되지 않는 전용 보유자를 마운트 ns에 주는 것입니다:**

```sh
# chroot 기동 후, 그 mount ns 안에 영구 대기·세션 비의존 프로세스를 둔다
setsid /data/adb/ubuntu-chroot/bin/busybox sleep infinity &
echo $! > /data/adb/ubuntu-chroot/holder.pid
```

이 한 줄이 세 가지를 해냅니다:

1. **`sleep infinity`는 절대 반환되지 않습니다** — 프로세스가 무기한 대기하며, 네임스페이스에 스스로 끝나지 않는 참조가 생깁니다.
2. **`setsid`가 제어 터미널에서 분리합니다** — 어느 터미널의 프로세스 그룹에도 속하지 않습니다. 터미널이 닫혀도 상관없습니다.
3. **부모가 init(ppid=1)** — Android의 앱 프로세스 관리 밖에 있습니다. 시스템은 프로세스 그룹 단위로 앱을 회수하지만, init에게 입양된 root의 busybox는 그 경로에 없습니다.

**이 기기 실측(살아 있는 holder):**

```sh
$ ps -A | grep busybox
 1971 ?    00:00:00 busybox          # ← holder：cmdline = "busybox sleep infinity", ppid=1

$ awk '{print "ppid:",$4}' /proc/1971/stat
ppid: 1

# chroot의 마운트를 누가 보유하는가? 이것뿐입니다:
$ grep -l "ubuntu-chroot/rootfs" /proc/*/mounts
/proc/1971/mounts
```

**생존 판정은 pid 재사용을 견뎌야 합니다.** holder가 죽고 pid가 다른 프로세스에 재할당되면, `holder.pid`의 숫자만 보면 `kill -0`은 성공합니다 — holder가 살아 있다고 믿지만 실제로는 무관한 프로세스입니다. 네 가지 검증, 전부 필수:

| # | 검증 / Check | 막는 것 / What it prevents |
|---|---|---|
| 1 | `/proc/$pid` 존재 | 프로세스 사망 |
| 2 | `comm` = `busybox` | pid가 다른 프로그램으로 재사용됨 |
| 3 | `cmdline`에 `sleep infinity` 포함 | busybox이지만 holder가 아님 |
| 4 | `readlink /proc/$pid/root` = `/` | Android 루트에 있고 chroot 내부 프로세스가 아님 |

네 번째가 가장 많이 간과됩니다: holder는 chroot의 마운트를 보유한 채 **Android 전역 mount ns**에 서 있어야 합니다 — 후보 pid가 실은 chroot 내부의 프로세스라면 `nsenter`가 잘못된 네임스페이스로 들어가고, 이후 모든 "수복"이 엉뚱한 환경에 착지합니다.

**따라오는 두 가지 규율, 둘 다 실제 사고에서 왔습니다:**

1. **워치독 자신도 Android 전역 ns에서 시동합니다**(`nsenter -t 1 -m -- setsid sh bin/watchdog.sh`). chroot 안에서 데몬을 돌리면, chroot 마운트가 떨어질 때 데몬도 함께 죽습니다. 그럼 누가 chroot를 재시동합니까?
2. **마운트 수복은 절대 언마운트하지 않습니다.** 잘못된 네임스페이스에서 `umount -l /dev` 한 방이면 정상 환경(심지어 Android 전역)의 마운트가 뒤바뀌고, 돌아가던 java/node가 즉시 `/dev/null`을 잃습니다. 이 기기는 이 때문에 "게이트웨이든 DSH든 자동기동을 안 한다"는 현상이 있었습니다. 원인은 수복이 옛 chroot의 잔여 ns에 착지한 것이었습니다.

**검증은 이것 하나면 충분합니다: 모든 터미널을 닫아도 chroot가 살아 있는가.**

```sh
# 기동 후, adb 셸과 터미널 앱을 전부 닫은 뒤:
$ ps -A | grep "sleep infinity"     # holder가 남아 있다
$ ss -ltnp | grep 3080              # DSH가 아직 대기 중이다
```

holder가 없는데 3080이 대기 중이라면, 당신의 chroot는 아직 어느 터미널의 프로세스 그룹에 올라탄 것입니다. 그 터미널이 죽는 순간 절름발이가 됩니다.


### 6. 수용 체크리스트 / Acceptance checklist

- 타일 한 번으로 콘솔이 열리고, 캡슐이 서비스 상태를 표시한다 / the tile opens the console in one tap; the capsule shows service state
- 폰 브라우저로 `127.0.0.1:3080`에 재인증 없이 들어간다 / the phone browser reaches `127.0.0.1:3080` without re-authenticating
- 닫고 새 세션을 열면 지난주의 결정이 돌아온다 / close it, open a new session, and last week's decisions come back
- 일상 앱과 chroot 안 빌드가 서로 방해하지 않고 공존한다 / everyday apps and in-chroot builds coexist without interrupting each other
- 일상에서 쓰는 금융 앱이 정상적으로 시작·사용된다(하나씩 직접 검증하고, 통과하지 못하면 §4로 돌아간다) / the finance apps you actually use start and work normally (verify each one yourself; if not, go back to §4)
- 화면을 끄고 10분이면 대기가 밀리와트급으로 돌아간다 / ten minutes screen-off drops back to milliwatt idle
- 전원을 뽑고 재부팅해도 전 체인이 수동 조작 없이 뜬다 / unplug, reboot, and the whole chain comes up with no manual taps

---

## FAQ

**Q: 왜 PC를 쓰지 않는가? / Why not a PC?**

이분법이 아닙니다. 스마트폰은 "현장에 있음·판단·확인"을 맡고, **무거운 작업은 데스크톱으로 넘깁니다** — 빌드, 컴파일, GPU 추론, 배치 처리 — 산출물은 스마트폰으로 돌아와 검증합니다. 두 상주 인스턴스가 서로의 도구를 호출하는 이야기는 「분산 에이전트 연동」 절에 있습니다.

**Q: 두 기기 사이에는 무엇을 놓아야 하나? / What has to be strung between two machines?**

암호화 오버레이와 네 채널입니다: 태스크 채널(전달과 반환), MCP 도구 브리지(능력 상호 호출), SSH(사람이 들어가는 뒷문·콘솔 상호 포워딩), 포트 포워딩. 여기에 두 가지 규율: 터널 인터페이스에만 바인딩하고, 자기 기기만 연결합니다.

**Q: 양산 'AI 스마트폰'과의 차이는? / How is this different from commercial "AI phones"?**

양산기의 AI는 벤더가 파견한 기능 모듈입니다: 능력의 경계는 OTA로 정해지고, 메모리는 벤더 클라우드에 있고, 서비스 중단이면 기억상실이 됩니다. 이 구성에서 AI는 기계의 상주 운영자입니다: 권한은 시스템 수준, 메모리는 로컬에서 꺼낼 수 있고, 생사는 단일 벤더에 매이지 않습니다.

**Q: 재현할 수 있는가? / Can this be replicated?**

됩니다. 위의 '조립 절차'가 완전한 경로입니다: 호스트 모듈 계층 → chroot → 공존 조정 → 가상 디스플레이 → 웹 콘솔 → 모델 연결. 모두 공개 기술이고, 어려운 점은 통합과 유지보수의 규율입니다.

---

## 실측 증거 / Live evidence

문서만으로는 설득력이 없으니, 이 기기의 그 순간 실측값을 올립니다. 그림이 아니라 재현 가능한 명령 출력입니다.

**수집 시각 / Captured**: `2026-12-08T00:32:27+08:00` (Asia/Shanghai)

| 항목 / Item | 값 / Reading | 명령 / Command |
|---|---|---|
| 커널 / Kernel | `6.12.38-android16-5` | `uname -r` |
| 콘솔 대기 / Console listener | `LISTEN 127.0.0.1:3080  pid=22906 (node)` | `ss -ltnp \| grep 3080` |
| 에이전트 가동 / Agent uptime | `PID 22906  ELAPSED 02:55:38  RSS 726884 KB` | `ps -o pid,etime,rss,comm -p 22906` |
| 호스트 메모리 / Host memory | `total 15141 MB  used 10336 MB  available 4804 MB` | `free -m` |
| 배터리 / Battery | `current_now=406  voltage_now=4250000 µV  capacity=86%  health=Good` | `cat /sys/class/power_supply/battery/*` |
| 저장소 / Storage | `218G total  102G avail  54% used` | `df -h /` |

**읽는 법 / How to read this:**

- 콘솔은 **루프백에서만** 대기합니다. 설정 예시가 아니라 그 순간의 `ss` 출력입니다. LAN의 다른 기기에서는 3080에 닿지 않습니다 / The console listens on **loopback only**. That is live `ss` output, not a config example — no other device on the LAN can reach 3080.
- 에이전트 RSS는 약 710 MB, `ELAPSED 02:55:38`은 연속 가동 시간입니다. 도중에 재시작하지 않았으니 상시 유지 경로가 살아 있다는 뜻입니다 / Agent RSS is roughly 710 MB with **02:55:38 of continuous elapsed time** — no mid-run restart, so the keep-alive chain works.
- `current_now=406`은 원시값이며 단위(µA인지 mA인지)는 커널 구현에 따라 다릅니다. 이 문서는 와트로 환산하지 않습니다. 만들어 낸 숫자는 숫자가 없는 것보다 나쁩니다. 자기 기기에서 같은 명령을 돌려 대조하세요 / `current_now=406` is a raw interface value; its unit varies by kernel implementation. This document does **not** convert it to watts, because a fabricated wattage is worse than no number.
- `capacity=86% / health=Good`은 배터리 자체의 건강도이며 소프트웨어 상태와는 무관합니다 / describes battery health only; it says nothing about software state.

**재현 방법 / Reproducing this.** 위 각 줄은 자기 기기에서 실행할 수 있습니다. 숫자는 일치하지 않지만(모델, 부하, 배터리 노화도가 다름) **모양**은 일치해야 합니다. 3080이 루프백만, 에이전트 프로세스 상주, 배터리 값 연속, 저장소 여유. 모양이 안 맞으면 어딘가 연결되지 않은 것입니다.

**'이게 진짜인가'에 대하여 / On whether this is real.** 스크린샷으로 무엇을 증명할 생각은 없습니다. 이미지는 편집되고 글은 지어낼 수 있습니다. 검증 방법은 하나뿐, **자기 기기에서 돌려 보는 것**입니다. 위 표의 역할은 대조용 베이스라인을 주는 것뿐입니다. 만약 OnePlus Ace 6T에서 이 구성이 정말 돌고 있다면, 그 값은 이렇게 나온다 — 그 기준입니다.

---

## 실측 영상 / A recorded run

글 밖에 약 **2분**짜리 화면 녹화가 있습니다([보기](docs/video/demo-virtual-display.mp4)). 두 가지를 다룹니다.

1. **검출 도구가 보는 환경 상태** —— 일반적인 환경 체커(Momo 등)를 돌려 이 기기가 어떻게 보이는지.
2. **agent가 가상 화면에서 독서 앱을 여는 과정** —— 전 과정에서 메인 화면은 점유되지 않고, 조작은 보조 화면에서 일어납니다.

**이 영상이 보여주는 것 / What it shows**

| 보여줌 / Proves | 보여주지 않음 / Does not prove |
|---|---|
| 체커가 돌고 기기가 실사용 상태다 | 모든 검사 항목을 통과한다(도구·버전별로 결과가 다름) |
| agent가 실제 앱을 가상 화면에서 구동한다 | 모든 앱이 이렇게 동작한다(일부는 보조 화면을 거부) |
| 그동안 메인 화면이 한 번도 점유되지 않았다 | 빠르다(아래 참조) |

**속도에 대하여, 솔직히 / On speed, honestly**

**그 독서 앱을 여는 것은 느립니다.** "AI가 고민해서"가 아니라 각 계층마다 비용이 있기 때문입니다:

| 단계 / Stage | 비용 / Cost |
|---|---|
| 대상 앱 콜드 스타트 | 앱 크기에 따라 수 초~십수 초 |
| 매 단계 스크린샷 | 가상 화면 합성과 인코딩 |
| 인지 | 트리 덤프 또는 OCR, 회당 수백 ms |
| 주입 | 탭 + UI 안정화 대기 |
| **직렬로 연결** | "실행→진입점 탐색→진입"이 십여 번 왕복이 될 수 있음 |

**그래서 맞는 것은 "지금은 내가 하고 싶지 않다"이고, "3초 안에 끝내라"가 아닙니다.** 숙련된 사람이 손으로 들어가면 5초, agent는 수십 초. 아끼는 것은 시간이 아니라 주의력입니다.

**왜 한 편뿐인가 / Why only one clip**

연결이 된다는 것을 보여주는 데 2분이면 충분하지만, 전 경로가 안정적이라는 것을 보여주려면 턱없이 부족합니다 — 수십 개 앱, 수백 회 조작에서 무너지지 않아야 합니다. **이 영상의 위치는 "종이 위 설계가 아니다"이지, "이걸로 검수하라"가 아닙니다.**

**이 영상에 가한 처리 / What was done to it**

원본은 77 MB라, 그대로 넣으면 clone할 때마다 짊어지게 됩니다. 그래서 두 가지를 했습니다:

- **2.5 MB로 재압축**: 원본은 83 fps(화면 녹화는 고프레임레이트로 찍힘)였습니다. 15 fps로 낮추니 부피가 30분의 1이 되고 화면 글자도 여전히 읽힙니다.
- **커널 식별자 마스킹**: 영상 일부에 커널 버전과 커널 커밋 번호가 나옵니다. 특정 빌드로 역추적 가능한 지문이라 덮어씌웠습니다.

## 링크와 공유에 대하여 / On links and sharing

이 절은 "왜 링크를 이렇게 절제해서 주는가"에 답합니다.

**저장소 홈페이지를 걸었지, 패키지 직링크가 아닙니다.** 모든 모듈은 GitHub 저장소를 가리키고, 독자가 Releases에서 직접 받습니다. 이유는 둘: 직링크는 버전마다 썩고, Releases 페이지를 직접 열면 버전 번호와 갱신 이력이 보입니다 — 설치 전에 배포일을 보는 편이, 설치 후에 원인을 파는 것보다 쌉니다.

**Repository home pages, not direct package links.** Direct links rot with every version, and walking the Releases page shows the version and history.

**링크는 작성자 본인의 저장소만.** 모든 링크는 원저자 또는 업스트림 프로젝트의 홈페이지를 가리킵니다. 재업로드, 미러, "올인원 묶음", 어떤 형태의 재배포도 하지 않습니다.

**Only the author's own repositories.** No re-hosting, no mirrors, no "all-in-one packs", no redistribution in any form.

**이 저장소에는 실행 가능한 도구가 없습니다.** 문서와 스크린샷뿐입니다 — 명령은 본문에 있고, 독자는 자기 기기에서 실행합니다. 그래서 누구든 제가 어느 날 묶어둔 스냅숏이 아니라, 작성자가 공개한 최신 버전을 받게 됩니다.

**This repository ships no executable tools.** Only documentation and screenshots — everyone gets the author's current release.

**설치 전에 직접 확인하세요:**

- 그 저장소의 라이선스가 당신의 용도를 허용하는지
- 마지막 커밋 날짜(1년째 움직이지 않았다면 먼저 예비 기기에서 검증)
- 설치 스크립트가 무엇을 하는지(`cat customize.sh` / `service.sh`, 2분이면 됨)

**Before installing, check for yourself:** the license, the date of the last commit, and what the install script does.

**마지막으로: 이 절차 어디에도 그대로 베껴야 하는 곳은 없습니다.** 모듈을 바꿔도 되고, 포트를 바꿔도 되고, 자동 기동 방식도 바꿔도 됩니다. 지켜야 할 것은 셋뿐 — chroot가 돌고, 3080이 루프백에서 대기하고, 닫았다 열어도 오늘 한 일을 기억한다. 나머지 세부는 자기 기기에 맞추는 편이 오히려 더 안정적입니다.

**Last thing: none of this is mandatory to copy.** Three things must survive: the chroot runs, 3080 listens on loopback, and reopening a session still remembers what you did today.

---
## 연락 / Contact

**먼저 Issues를 써 주세요.** 질문·오류·개선 제안은 [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues)로. 공개되어 검색되므로 같은 문제를 겪는 다음 사람이 답을 찾고, 두 번 답할 필요도 없습니다.

**Use Issues first.** Questions, errors and suggestions belong in [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues) — publicly searchable, so the next person with the same problem finds the answer and nobody answers twice.

직접 연락 / Direct contact:

| 채널 / Channel | 값 / Value |
|---|---|
| QQ 그룹 / QQ group | `1080174640` |

들어올 때 용건을 바로 적어 주세요. "계세요?"만으로는 답하지 않습니다. 그룹은 이 구성 자체의 주제로 한정하며 광고와 홍보는 삭제합니다.

**범위 / Scope** — 이 구성의 기술적 주제만(모듈 선택, chroot 마운트, 워치독 설계, DSH 설정, 타 브랜드 응용).

**제공하지 않는 것 / Not offered** — 대행 구축, 수주 제작, 완성품 판매, 계정이나 구독 제공. 설치할 것, 살 것, 쓸 계정은 공식 창구에서 각자 처리하세요.

**마지막 한마디 / One warning** — 구축 단계에서는 주 사용 기기를 쓰지 마세요. 조립하고 검증한 뒤에 교체하세요. 이 구성의 종점은 일상 주력 기기이지만, **'쓸 수 있다'는 조정해서 만드는 것이지 설치하면 나오는 것이 아닙니다**. 중간 어디서든 어긋나면 대가는 손에 있는 유일한 기기 안의 전부입니다. 먼저 예비 기기에서 수용 체크리스트를 통과시키고, 그다음 교체를 이야기하세요.

---

## 라이선스 / License

CC BY-NC-SA 4.0 (문서 / documentation)

전문은 [LICENSE](LICENSE)를 참고하세요.

