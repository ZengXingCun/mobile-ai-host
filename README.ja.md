# スマホ AI ホスト / Mobile AI Host

**一台の OnePlus を、AI が動く Linux ワークステーションに変えた — 今はこれが唯一のスマホです。**

**I turned a OnePlus into an AI-capable Linux workstation — and now it is the only phone I carry.**

> root 化した Android スマートフォンで、完全な Ubuntu chroot・AI エージェント実行環境・ローカル記憶層を動かす。
> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

[简体中文](README.md) | [English](README.en.md) | **日本語** | [한국어](README.ko.md) | [Русский](README.ru.md)

本リポジトリは、この自作案の構成と判断基準を記録したものです。文書のみで、実行可能なツールは含みません。

---

## 目次 / Contents

### 一 · これは何か / What it is

| # | Section | In one line |
|---|---|---|
| 1 | [「本物の AI スマホ」とは](#本物の-ai-スマホとは--what-makes-a-phone-a-real-ai-phone) | 四つの検証可能な基準 |
| 2 | [アーキテクチャ](#アーキテクチャ--architecture) | 全構成要素を一枚で |
| 3 | [主要な設計判断](#主要な設計判断--key-design-decisions) | なぜその選択か |
| 4 | [この構成でできること](#この構成でできること--what-this-form-factor-can-do) | できることの一覧 |

### 二 · 何ができるか / What you do with it

| # | Section | In one line |
|---|---|---|
| 5 | [仮想ディスプレイ：あなたは動画、AI は出前](#仮想ディスプレイあなたは動画ai-は副画面で出前を頼む--the-virtual-display-you-watch-videos-it-orders-food) | あなたは動画、AI は副画面で |
| 6 | [仮想画面をデバッグ用サンドボックスに](#仮想画面をデバッグ用サンドボックスにする--the-virtual-display-as-a-debug-sandbox) | メイン画面を占領しないデバッグ |
| 7 | [遠隔操作](#遠隔操作スマホは持ち歩ける運用端末--remote-control-the-phone-as-a-pocket-ops-terminal) | ルーター・サーバー・NAS |
| 8 | [デスクトップ側 agent との協調](#デスクトップ側-agent-との協調--cooperating-with-a-desktop-agent) | ベッドから動かす |
| 9 | [多設備 harness 協調：互いに仕事を投げる](#多設備-harness-協調互いに仕事を投げる--multi-device-harness-cooperation-dispatching-work-to-each-other) | LAN が違っても投げられる |
| 10 | [分散エージェント連携：リモート演算・四つのチャネル・MCP ツールブリッジ](#分散エージェント連携リモート演算四つのチャネルmcp-ツールブリッジ--distributed-agent-interlink-remote-compute-four-channels-and-an-mcp-bridge) | 常駐二台の双方向連携、四つのチャネル、ツールブリッジ |

### 三 · どう組むか / How to build it

| # | Section | In one line |
|---|---|---|
| 11 | [ホストとの共存設計](#ホストとの共存設計--host-coexistence-design) | 日常機にするために |
| 12 | [実測した消費電力](#実測した消費電力--measured-power-profile) | 場面ごとの電流 |
| 13 | [コスト（正直に）](#コスト正直に-the-costs-honest) | 正直な側面 |
| 14 | [組立手順](#組立手順--build-walkthrough) | 八段階の骨組み |
| 15 | [完全な導入手順](#完全な導入手順--full-deployment-walkthrough) | 検証コマンド付きのゼロから一 |
| 16 | [組立手順の詳細](#組立手順の詳細--build-notes) | 各段階で詰まる場所 |

### 四 · 参考 / Reference

| # | Section | In one line |
|---|---|---|
| 17 | [FAQ](#faq) | よくある四つの質問 |
| 18 | [実測の証拠](#実測の証拠--live-evidence) | 本機の実測値 |
| 19 | [実測動画](#実測動画--a-recorded-run) | 動く証拠：検出環境＋仮想画面の実アプリ |
| 20 | [リンクと共有について](#リンクと共有について--on-links-and-sharing) | リンクを控えめにする理由 |
| 21 | [連絡先](#連絡先--contact) | Issues 優先 |

---

## 「本物の AI スマホ」とは / What makes a phone a *real* AI phone?

宣伝文句ではなく、検証可能な四つの基準で判断します。

| # | 基準 / Criterion | 意味 / Meaning |
|---|---|---|
| 1 | **システムレベルの実行権限 / System-level agency** | AI が root シェル経由でファイル・プロセス・サービスを直接操作する。UI のタップ操作の模擬ではない / The AI acts through a root shell — files, processes, services — not by simulating taps on a UI |
| 2 | **持ち出せる永続記憶 / Exportable persistent memory** | 記憶はローカルディスク上にあり、梱包して移せる。ベンダーのクラウド内に閉じ込められていない / Memory lives on local disk and can be packaged and moved, not locked inside a vendor cloud |
| 3 | **自己修復 / Self-repair** | AI が自身の実行環境の故障（依存関係・パッチ・サービス再起動）を診断し修復できる / The AI can diagnose and fix faults in its own runtime: dependencies, patches, service restarts |
| 4 | **ベンダー非依存 / Vendor independence** | 単一ベンダーの存続に依存しない。ハードウェアを替えても構成ごと移行できる / The stack outlives any single vendor; hardware can be swapped and the whole thing moves with you |

本稿の端末は四項目すべてを満たしています。

---

## アーキテクチャ / Architecture

二枚に分けて読みます：**まず一台のスマホの中身、次に複数機器の繋がり。**

### 図一 · 単機 / Diagram 1 · one phone

```
                         あなた                         
        メイン画面 · タイル · ステータスカプセル        
                           │                            
                           ▼                            
┌──────────────────────────────────────────────────────┐
│  Android (rooted)                                    │
│                                                      │
│  仮想ディスプレイ  ← AI がここでアプリを操作         │
│  タイル / カプセル  ← コンソールへの入口             │
│  service.d + watchdog  ← chroot の生存維持           │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │  Ubuntu chroot (ARM64)                         │  │
│  │                                                │  │
│  │    認識                                        │  │
│  │     UIツリー → OCR → 視覚モデル                │  │
│  │                                                │  │
│  │    DSH Web :3080                               │  │
│  │     ├── 記憶  実行時 / 文書 / 長期             │  │
│  │     ├── ツールチェーン  Ghidra·jadx·frida      │  │
│  │     └── モデルGW :<gw-a> :<gw-b>               │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**この図が答えるのは「一台で何ができるか」。** 三段構成：ホストが権限を与え、chroot が完全な Linux を提供し、DSH がその中で働く。仮想画面が agent 専用の作業台になり、メイン画面を占有しません。

**This answers "what can one phone do".** Three stages: host provides privilege, chroot provides a full Linux, DSH works inside it.

### 図二 · 複数機器 / Diagram 2 · several machines

```
                  スマホ                  
        ┌────────────────────────────────┐
        │ DSH      :3080                 │
        │ モデルGW :<gw-a> :<gw-b>       │
        └────────────┬───────────────────┘
                     │
          EasyTier オーバーレイ           
             10.<a>.<b>.0/24              
       双方向：どちらからでも呼べる       
                     │
   ┌─────────┬─────────┬──────────┬──────┐
   │         │         │          │      │
    ルーター  サーバー    デスク     NAS
       :GW                  :GW    未検証
           （ノードは追加可能）           
```

**この図が答えるのは「これらの機器がどう協調するか」。** 三点：

**This answers "how these machines cooperate".** Three points:

1. **描かれているのはスマホ視点で、実際のトポロジは mesh。** 任意の二ノードが直接届きます——星型は読みやすさのためだけ。
2. **双方向。** スマホはルーター・サーバー・デスクトップを呼べ、デスクトップはスマホのゲートウェイを呼べます。方向はその瞬間に誰が何を必要とするかで決まり、「ホスト／クライアント」の区別はありません。
3. **モデルは別の道。** 機器間はオーバーレイ、モデル要求は各自が公衆 API へ。二つの道は混ざりません。

> **図中の `:<gw-a>` `:<gw-b>` `10.<a>.<b>` はプレースホルダです。** ポートもセグメントも設定で自分が決めるもので、両端が一致していれば何でも構いません。本稿では伏せています——実際のポートとセグメントは環境の指紋であり、書いても読者に参考価値がなく、照合に使われうるからです。

### 図三 · 常駐二台の四つのチャネル / Diagram 3 · four channels between two resident instances

```
C · スマホ（常駐・携帯）
├─ ツール  本機操作 · 仮想画面 · 撮影
├─ モデル  ゲートウェイ :<gw-a> :<gw-b>
└─ 記憶    実行時 / 文書 / 長期ストア
        │
        │  1  オーバーレイ（暗号化 · 穴あけ/中継 · 固定アドレス）
        │  2  SSH + ポート転送（人の後門、コンソール相互）
        │  3  タスクチャネル（token ヘッダ · スレッド再利用 · 結果）
        │  4  MCP ツールブリッジ（能力を tools に · 成果物は HTTP）
        │
        │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
        │
W · デスクトップ（常駐・演算）
├─ ツール  ビルド · GPU · 大容量ファイル · トランスコード
├─ モデル  ローカルモデル（任意）
└─ 記憶    三層（C とは独立）
```

**この図が答えるのは「二台の間になにがあるか」です。** **C = スマホ側の常駐インスタンス、W = デスクトップ側の常駐インスタンス**；1〜4 は一本の回線上の四つの能力であって、四つの並立した案ではありません——詳細は「分散エージェント連携」の章で展開します。

**W 側の「ローカルモデル（任意）」は、デスクトップ自身もモデルサービスを持てることを示します（ポート表記は構成次第）。C 側の二つのゲートウェイは前出の表記のままです。** 両側にゲートウェイがあり得る——これが「どちらの枠が都合よいかで選ぶ」という意味です。

### 三枚を繋げて見る / Joining the three

| やりたいこと / You want | どの図 / Which | 関わる構成要素 / Components |
|---|---|---|
| スマホ単体で働く（出前、スクリプト） | 図一 | 仮想画面 + DSH + 知覚スタック |
| スマホが他の機器を動かす（運用、投入） | 図二・外向き | EasyTier + SSH / agent プロトコル |
| 他の機器がスマホのモデル枠を使う | 図二・内向き | EasyTier + ゲートウェイ :<gw-a> / :<gw-b> |
| スマホとデスクトップで一つの長い作業 | 両方 | 図一が判断、図二が演算 |
| 常駐二台が互いのツールを呼ぶ（連携と MCP） | 図三 | オーバーレイ + SSH + タスクチャネル + MCP ブリッジ |

### 層の責務 / Layer responsibilities

| 層 / Layer | 構成要素 / Components | 役割 / What it does |
|---|---|---|
| 接続層 / Access | メイン画面 + クイック設定タイル + 状態カプセル | あなたが見て入る窓口 / what you see and enter through |
| ホスト / Host | root 化 Android + カーネル root + 仮想画面 | シェル、システムコール、独立した副画面 / shell, syscalls, isolated secondary display |
| OS | Ubuntu chroot（本物の chroot、proot ではない） | 完全な Linux ユーザーランド / full Linux userspace |
| エージェント / Agent | 実行環境 + ツール呼び出し + 知覚スタック | 計画・実行・検証・画面を見る / plan, execute, verify, see the UI |
| 記憶 / Memory | 三層：実行時注入 → 文書 → 長期 | セッションを跨ぐ連続性 / cross-session continuity |
| ネットワーク / Network | **EasyTier オーバーレイ** | 散らばった自前機器を一つの固定セグメントへ / pull your devices into one fixed subnet |
| 遠隔 / Remote | ルーター・サーバー・デスクトップ DSH・NAS | 管理され、呼ばれ、協調する相手 / managed, invoked, cooperated with |
| モデル / Models | ローカル集約ゲートウェイ、複数系統 | モデルの自由と切り替え / model freedom, swappable |

**ネットワーク層の位置に注意。** それはスマホの中の一層ではなく、**スマホが外へ伸ばす腕**です。無ければ高性能な単機、あれば制御面になります。

**Note where the network layer sits.** It is not a layer inside the phone — it is **the arm the phone extends outward**.

---

## 主要な設計判断 / Key design decisions

### なぜ proot ではなく本物の chroot か / Why a real chroot, not proot?

- **性能**：proot は ptrace で介入するため、I/O とプロセス生成に 5〜10 倍のオーバーヘッドが乗ります。本物の chroot はシステムコールを直接呼びます。
- **Performance**: proot intercepts through ptrace, adding 5–10× overhead on I/O and process creation. A real chroot makes direct syscalls.
- **フルツールチェーンが動く**：JVM（Ghidra）、Node.js 22、Gradle、Rust ターゲット — proot 下では起動しないか、遅すぎて実用になりません。
- **The full toolchain runs**: JVM (Ghidra), Node.js 22, Gradle, Rust targets — under proot these either refuse to start or run too slowly to be usable.

### なぜ記憶を階層化するのか / Why tiered memory?

1. **実行時層 / Runtime tier** — 毎ターン注入される簡潔な事実（上限 10 KB）で、ホットな文脈を常に新しく保つ / Compact facts injected every turn (10 KB cap), keeping hot context fresh
2. **文書層 / Document tier** — まとまった設計と調査を必要時に検索 / Full-length designs and research, retrieved on demand
3. **長期層 / Long-term tier** — 証拠と履歴を意味検索で呼び出す / Evidence and history, semantic recall

### 自己修復の実例 / Self-repair example

モデルゲートウェイがストリームを落とし始めました。AI は原因を追跡し、上流の SSE エラーコードが「ソフトレート制限」に分類されていないため再試行ロジックがデータソースを切り替えないことを特定。該当行を修正し、再ビルドし、検証しました。人手は介在していません。

---

### なぜポート転送ではなくオーバーレイなのか / Why an overlay, not port forwarding

従来の遠隔管理はルーターでポートを開け、公衆トラフィックを内側へ導きます。家庭回線では三つの難点があります：**固定のグローバルアドレスが無い**、**事業者が多重にアドレス変換する**、**ポートを開けるたびに露出面が増える**。

オーバーレイは三つを同時に消します：各機器が**決して変わらない仮想アドレス**を持ち、公開ポートは不要、ノード同士は直接穴あけし、通らないときだけ中継します。代償はソフトが一つ増え設定が一つ増えること。買うのは「どのネットワークにいても住所はこれ」です。

### なぜ一台で端末と制御器を兼ねられるのか / Why one phone can be both terminal and controller

分担が**遅延要件**で切られているからです。手元の判断は秒単位（払うか、この結果は正しいか）、重い作業は分〜時間単位（コンパイル、分類、スキャン）。前者は手元に、後者は網上のどの機械でも構いません。

だからこそ図の「あなた」はあの位置にいます：**判断は人に残り、実行だけが下へ流れる。**

## この構成でできること / What this form factor can do

- **逆解析の全工程を端末内で完結** — アンパック → 逆コンパイル → パッチ → 再署名 → 検証
- **Full reverse-engineering loop closed on-device** — unpack → decompile → patch → re-sign → verify
- **サービスの編成と常駐化** — 複数プロセスの監視、起動時自動立ち上げ、障害からの自動復旧
- **Service orchestration and keep-alive** — multi-process supervision, boot autostart, crash recovery
- **セッションを跨ぐ作業記憶** — 今日のセッションが先週の決定と、その背景の教訓を覚えている
- **Cross-session working memory** — today's session remembers last week's decisions and the lessons behind them
- **仮想画面での並行操作** — メイン画面で動画やゲームをしながら、AI が副画面で出前を頼む。二画面は干渉しません（次節で詳述）
- **Parallel operation on a virtual display** — you scroll videos or play a game on the main screen while the agent orders food on the secondary one (detailed in the next section)
- **仮想画面をデバッグ用サンドボックスに** — hook、キャプチャ、対象アプリの解析はすべて副画面で。メイン画面は自分のまま、クラッシュしても手を止めずに済みます
- **A virtual display as a debug sandbox** — hooks, traffic capture and analysis run on the secondary screen while the main one stays yours
- **複数デバイスの harness 相互投函** — 数台がそれぞれ agent を動かし、仕事をそのまま投げ、結果が戻る。**同じ LAN でなくても成立**
- **Multi-device harness dispatch** — several machines each run an agent; a job is handed over and the result comes back, **without requiring the same LAN**

---

## 仮想ディスプレイ：あなたは動画、AI は副画面で出前を頼む / The virtual display: you watch videos, it orders food

この構成で最も誤解され、最も価値のある能力です。**「AI が画面を奪って代わりに作業する」のではなく、「もう一つの画面に、もう一人の操作者がいる」**ということです。

### 二つの画面が干渉しない理由 / Why two screens do not interfere

Android の仮想ディスプレイは**独立した Display インスタンス**で、独自の合成と独自のタッチ注入経路を持ちます。要点は二つ：

| 段階 / Stage | メイン画面 / Main | 仮想画面 / Virtual |
|---|---|---|
| 合成 / composition | パネルへ出力 | 独立 displayId、バッファへ合成、画面には出ない |
| タッチ注入 / injection | `input -d 0` | `input -d <displayId>`、その画面にのみ届く |
| アプリの認識 / app awareness | 通常 | 自分が別画面にいることは分かるが、メイン画面は見えない |

つまりメイン画面で動画を見たりゲームをしていても、AI が副画面でタップしている間、**そのタッチイベントはメイン画面の入力キューに入りません**。前面のアプリは「誰かが何かを触っている」ことすら知りません。

```sh
# 現在のディスプレイと displayId を確認
dumpsys display | grep -E "mDisplayId|DisplayDeviceInfo" | head
```

### 知覚の四段階：安い順に使う / Perception: four tiers, cheap to expensive

AI はまずピクセルを見ません。四段階を順に辿り、**安い段階で済むなら高い段階は使いません**：

| 段階 / Tier | 手段 / Method | サイズ / Size | 適用範囲 / Coverage |
|---|---|---|---|
| 1 | **コントロールツリー** — `dump_ui` で text / resource-id / content-desc / bounds を取り、規則で照合 | 0 | 標準ウィジェット、最速・最高精度 |
| 2 | **OCR** — rapidocr（PaddleOCR の ONNX 版）、中文の行単位認識に強い | 約 3.5 MB | 自前描画 UI、画像内の文字 |
| 3 | **アイコン検出** — OmniParser int8、bbox のみで意味は持たない | オンデマンド | 文字のないアイコンボタン |
| 4 | **意味的定位** — Florence-2 int8 | 約 262 MB | 1〜3 で決められないときの最後の手段 |

**1〜3 を合わせて約 3.5 MB、UI 操作の 90% 以上をカバーします。** 4 は既定では読み込みません。必要時のみ単発で読み込み、終わった直後に解放します。

**Tiers 1–3 together are about 3.5 MB and cover over 90% of UI interactions.** Tier 4 is loaded per task and unloaded immediately after.

これがスマホで動く理由です：**ほとんどの時間、モデルは動いておらず、ツリーを読んでいるだけ**です。

### モデルのライフサイクル：なぜ常駐しないのか / Model lifecycle: why nothing stays resident

前段で「第 4 層は既定では読み込まない」と書きました。**この一点こそが、この方式がスマホで成立する本当の理由**であり、独立して説明する価値があります。

#### 読み込み前の四つの関門 / Four gates before loading

モデルは「押せば使える」ものではありません。読み込みのたびに順に検証し、一つでも通らなければ `model_unavailable` を返して**規則と OCR の経路へ戻ります**。タスクは止めません。

| 関門 / Gate | 検証 / Check | 通らない場合 / On failure |
|---|---|---|
| 1 | マニフェストのハッシュ / manifest hash | 読み込み拒否、破損を報告 |
| 2 | 共有ライブラリが解決できるか / libs resolve | 読み込み拒否、依存不足を報告 |
| 3 | 空きメモリ ≥ 1800 MB | 読み込み拒否、システム OOM を避ける |
| 4 | モデルディレクトリが読み取り専用 | 読み込み拒否、実行時の書き換えを防ぐ |

三つ目の関門が重要です：**メモリが足りなければ読み込まない。読み込んでからシステムに殺されるのではなく。** 後者はメイン画面のプロセスをランダムに殺しますが、前者は単なる降級の戻り値です。

#### アンロードは六段階、一つも飛ばせない / Six unload steps, none skippable

視覚呼び出しが終わるたび——成功・失敗・中止・タイムアウトのいずれでも——同じ手順を通ります：

1. 重みのマッピングを解放（`munmap` / バックエンド release）
2. KV キャッシュを空にする
3. 推論プロセス／スレッド群を破棄（`SIGTERM` → 3 秒 → `SIGKILL`）
4. GPU / OpenCL / NPU / HTP のハンドルを閉じる
5. `malloc_trim(0)` でヒープを返す
6. `/proc/meminfo` の前後の空きメモリを比較

**なぜ六つ全部か。** プロセスだけ kill すれば GPU/OpenCL のハンドルが残る。重みだけ munmap すればスレッドが生きている。KV キャッシュを消さなければ次回が汚れた状態から始まる。**どれか一つ飛ばすと症状は「アンロードしたのにメモリが戻らない」**——12〜16 GB のスマホでは致命的です。64 GB ではありません。

**Why all six.** Skip any step and the symptom is "unloaded but memory never came back" — fatal on a phone with 12–16 GB, not 64.

#### リークの判定と遮断 / How leaks are detected and contained

| 判据 / Criterion | しきい値 / Threshold | 動作 / Action |
|---|---|---|
| アンロード前後の空きメモリ差 | ≤ 8%（約 110 MB） | 正常 |
| 超過 | > 8% | `backend_leak` を記録し監査ログへ |
| 連続 | 3 回 | そのバックエンドを無効化、手動修復まで |

**三回で遮断。「もう一度試す」ではありません。** 遮断状態は `state/audit/backend_disabled.json` に書かれ、以後そのバックエンドの `load` は `model_unavailable` を返します。手でこのファイルを消すまで続きます。リークするバックエンドを呼び続ければ、最終的に端末の空きメモリを食い尽くします。そのとき壊れるのは agent ではなく、あなたが使っている他のアプリです。

**Three strikes and the backend is cut off.**

#### 30 秒の保険は、システム watchdog ではない / The 30-second backstop is not the system watchdog

異常時にアンロードされなかった場合、技能自身が Python 子プロセスを起動し、**30 秒のアイドルで強制アンロード**します：

```bash
$SK/scripts/runner.py watchdog --idle-timeout 30   # load 時に起動、unload 後に終了
```

システムの低メモリキラー（LMK）には頼らず、ユーザーが手でバックグラウンドを消すことも想定していません——**暇になったら自分で返す。これは最適化ではなく契約の一部**です。

**名前を混同すると、調べる場所を間違えます：**

**The name must not be confused — otherwise you will debug the wrong thing:**

| 構成要素 / Component | 何か / What | 担当範囲 / Scope |
|---|---|---|
| **idle-reaper**（本プロジェクト） | 技能が起動する Python 子プロセス。PID は `state/lock/watchdog.pid` | 「モデルが暇ならアンロード」だけ |
| **`bin/watchdog.sh`**（モジュール） | Android モジュールのシステム watchdog | chroot の自動起動 |

両者は**互いに呼ばず、互いに書き換えません**。技能はシステム watchdog に触れず、システム watchdog は技能の存在を知りません。混同すると、メモリ問題の調査で誤ったログを開くことになります。

#### モデルが無くても動く / It still works with no model at all

最も見落とされる性質：**モデル未導入・未読み込み・読み込み失敗でも、技能は完全に使えます。** 規則と OCR に戻り、タスクは完了します。複雑なアイコンボタンを取りこぼす可能性があるだけです。

つまり「モデルを入れる」は**強化であって前提条件ではありません**。だからこそ先に「前三層で 90% をカバー」と書きました。残り 10% のために 262 MB を入れる価値があるか——多くの人の答えは「ない」で、それが既定構成の姿です。

### 出前一回の全経路 / One food order, step by step

```
あなた：「いつもの鶏肉の土鍋ご飯を一つ」
  ↓
① 出前アプリを仮想画面で起動（メイン画面ではない）
   am start --display <id> ...
  ↓
② スクリーンショット（screencap -d <id>）、長辺を ≤1280 に縮小
   元 1264×2800 → 577×1280、scale ≈ 2.19
  ↓
③ 知覚：dump_ui で「検索欄」を探す → 命中、そのまま使う
  ↓
④ 注入：input -d <id> tap <x*scale> <y*scale>
  ↓
⑤ 料理名を入力 → 一覧の先頭をタップ → カート → 会計へ
  ↓
⑥ 支払い画面で止め、スクリーンショットを送る
```

**不可逆な操作は人に残す。** 支払いのボタンは AI に押させません。画面をそのまま止め、あなたが切り替えて確認して押します。

**Keep the irreversible step human.** The agent should not press "pay".

### 性能と代償（正直に）/ Performance and cost (honest)

| 項目 / Item | 実測 / Measured | 補足 / Note |
|---|---|---|
| 1 操作あたり / per action | 0.5〜3 秒 | 撮影 + 認識 + 注入。ツリー命中が最速、モデル使用が最遅 |
| 追加消費電力 / extra power | 明確に増える | 二画面同時合成で GPU 負荷がほぼ倍 |
| メモリ / memory | 常駐約 3.5 MB、第 4 段で +262 MB | 解放後 8% 以内に戻らなければリーク記録、3 連続で遮断 |
| 発熱 / heat | 十数分で明確に温まる | 二画面合成の物理的コストで、ソフトの不具合ではない |

**速くはありません。** 出前一回で 30 秒〜1 分半、ページの複雑さと画像読み込みに左右されます。「今は手が離せないから任せる」には向きますが、「3 秒で取る」には向きません。

**It is not fast.** A full order takes thirty seconds to a minute and a half.

### 使うべきでない用途 / What not to use it for

- **秒単位で競う場面**（限定販売、チケット発売など）— プラットフォームに対して不公平で、自動化に任せるべきでもありません
- **ミリ秒応答が要るゲーム操作** — 同上
- **支払い・送金・パスワード変更** — 不可逆な操作は自動化に渡さない
- **厳格なリスク管理下の金融 UI** — 一部アプリは副画面を検知して起動を拒否します

### 境界：メイン画面は覗かない / Boundary: it never peeks at your main screen

実装に二つの強い制約が埋め込まれています：

1. **`target_display` は呼び出し側が指定し、技能は読むだけ。** 指定がなければ何もしません。どの画面かを自分で推測することはありません。
2. **常駐のアクセシビリティサービスは禁止。** ツリーはステップごとに一度だけダンプし、使い終われば解放します。すべての画面を監視し続けるバックグラウンドプロセスは残しません。

二つ合わせて意味するのは：**見えるのは、あなたが明示的に向けた画面とアプリだけ**。メイン画面のチャット、銀行、写真は、そもそも視野に入りません。

---
#### 知っておくべき罠：起動が黙ってメイン画面に落ちる / The trap: a launch can silently fall back to the main screen

これは本機で実際に起きた事故で、**対象アプリが本当にユーザーのスマホに表示されてしまった**ものです。独立した節にする価値があります。

**症状**：`am start --display <id>` は display id が無効でもエラーを返しません。終了コードも警告もなく、**Activity をメイン画面に起動します**。裏で動いているつもりが、実際にはユーザーの目の前に出ています。

**Why it is dangerous**: this command usually runs unattended. The user may be in a meeting, paying, or gaming — and the screen gets taken over by an app.

**唯一確実な方法**は起動の前後で検証することです。「コマンドが返った」と「本当に対象画面にいる」を別の事実として扱います：

```sh
# ① 起動前：対象 display が存在し、0（メイン）でないことを確認
dumpsys SurfaceFlinger --display-id | grep -E "Display [0-9]+"
#    id は実在し、1 以上であること

# ② 起動
am start --display <id> -n <pkg>/.<Activity>

# ③ 起動後：二系統で検証
dumpsys activity activities | grep -A3 "Display #<id>"
#    対象画面の top activity が対象パッケージであること
dumpsys activity activities | grep -A3 "Display #0"
#    メイン画面の top が対象パッケージでは**ない**こと

# ④ パッケージが display 0 にいたら：
am force-stop <pkg>        # 直ちに取り戻す
```

**四つの判定、一つでも欠ければ成功ではありません：**

| # | チェック / Check | 失敗の意味 / What failure means |
|---|---|---|
| 1 | display id が実在し 1 以上 | id 無効、`am start` がメインに落ちる |
| 2 | 対象画面の top == 対象パッケージ | 起動していない、または別の場所 |
| 3 | メイン画面の top ≠ 対象パッケージ | **ユーザーの前に漏れた**、即 force-stop |
| 4 | 対象プロセスが生存 | 起動直後にクラッシュ |

**ですから `am start --display` をそのままスクリプトに書かないでください。** 本機では起動ラッパーで包み、上の四つを同じ関数内で回して、どれか通らなければロールバックしてエラーにします。手で打つときは人間が気づきますが、スクリプトに入れた瞬間、誰も出力を読みません。

**So do not put `am start --display` straight into a script.**


## 仮想画面をデバッグ用サンドボックスにする / The virtual display as a debug sandbox

出前は入門編です。この構成の本当の価値はここにあります：**「アプリをデバッグすること」と「スマホを使うこと」を完全に分離できる**。

**先に境界を書きます：この章の操作は、自分が所有するか明示的に許可された機器とアプリに限ります——自分のビルド、自分のアカウント。**

### なぜ仮想画面が適しているのか / Why the virtual display is the right place

従来のデバッグの難しさは技術ではなく**相互の中断**です。対象アプリを見ている間は他のことができない、アプリが落ちればメイン画面がちらつく、hook の途中に電話が来ればセッションが切れる。

仮想画面に移すと、その衝突が全部消えます：

| 衝突 / Conflict | メイン画面 / Main | 仮想画面 / Virtual |
|---|---|---|
| 画面の占有 / occupancy | 対象アプリが全画面を占める | 副画面へ出力、メインは完全に自由 |
| クラッシュの影響 / crash | メインが落ちてランチャーへ | 副画面が再構築、メインは無感 |
| あなたの操作 / input | 触ると干渉する | 動画もゲームもメッセージ返信も可 |
| タッチ注入 / injection | あなたの入力と競合 | `-d <id>` の独立経路、競合なし |

**理由は出前の節と同じ**：仮想画面は独立した Display で、入力イベントは displayId を持ち、交わらない二本のキューを通ります。

**Same reason as the food-ordering section**: a virtual display is an independent Display; input events travel two queues that never intersect.

### hook の経路 / The hook chain

Frida がアタッチするのは**プロセス**で、画面ではありません。だから二つは自然に分離します——プロセスは仮想画面で動き、hook はこちらから仕掛けます。

```sh
# ① 端末側で frida-server を起動（版がクライアントと一致しないと attach が失敗する）
su -c '/data/local/tmp/frida-server -l 127.0.0.1:27042 &'

# ② 版を確認。合っていなければ先に揃える
frida --version
su -c '/data/local/tmp/frida-server --version'
```

**これらのツールは大抵プリインストールされていません。台本を書く前に確認を。**

**These tools are usually not pre-installed — check before you script anything:**

```sh
command -v frida tshark mitmproxy tcpdump    # 空のものは入れる／送る
```

- `frida` と `frida-server` の両方が必要で、**版が一致**していること（本機実測 17.24.2 / android-arm64）
- `tshark`：chroot 内で `apt install -y tshark`
- `tcpdump`：Android には通常ありません。aarch64 の静的バイナリを `/data/local/tmp` に送って `chmod 755`
- `mitmproxy`：chroot 内で `pipx install mitmproxy` か `apt install mitmproxy`

```sh
# ③ 対象アプリを仮想画面で起動（メイン画面ではない）
am start --display <displayId> -n com.target.app/.MainActivity

# ④ 画面が出てからプロセス名で attach
frida -U -n com.target.app -l /root/hooks/trace.js
```

**なぜ spawn ではなく attach か。** `frida -f` は既定のディスプレイでプロセスを spawn するので、メイン画面に戻ってしまいます。先に `am start --display` で置いてから名前で attach すれば、画面の帰属を制御できます。

**Why attach, not spawn.** `frida -f` spawns on the default display, putting you right back on the main screen.

**早い段階の hook の窓。** attach ではプロセス起動からスクリプト投入までに空白があり、最初期の初期化（パッカー、証明書検証、リスク SDK）は既に終わっているかもしれません。そこを捕るには spawn が必要で、それはメイン画面を許容するか、既定ディスプレイを別途変えることを意味します。

**The early-hook window.** With attach there is a gap; the earliest init may already be done. Catching those requires spawn.

### キャプチャの経路 / The capture chain

二本あり、「実行中に明文を見たいか」で選びます。

**経路 A · pcap のオフライン解析**（最も低侵襲、アプリのプロキシ設定を触らない）

**Path A · offline pcap analysis** — least invasive.

```sh
# tcpdump は Android に通常無い。aarch64 静的版を送る
adb push tcpdump-arm64 /data/local/tmp/tcpdump
adb shell su -c 'chmod 755 /data/local/tmp/tcpdump'

# 端末側で取得（root 必須）
su -c '/data/local/tmp/tcpdump -i any -n -s 0 -w /data/local/tmp/cap.pcap'

# chroot 内で解析。端末外に出さない
apt install -y tshark
tshark -r /data/local/tmp/cap.pcap -Y "http.request" -T fields \
  -e http.host -e http.request.uri | head -50
```

pcap は `/data/local/tmp` に落ち、chroot からそのまま読めます——`adb pull` の往復が不要。

**経路 B · chroot 内プロキシでリアルタイムに明文を見る**

chroot は Android と**ネットワーク名前空間を共有**するので、chroot で 8080 を待ち受ければ、端末上のアプリは `127.0.0.1:8080` をプロキシに指定するだけで繋がります。ポート転送は不要。

```sh
# chroot 内
mitmproxy -p 8080 --set confdir=/root/.mitmproxy
```

あとは二つ：**CA をシステム信頼領域に入れる**（Android 7 以降はユーザー証明書を信頼しないので `/system/etc/security/cacerts` に `<hash>.0` として置く。`/system` を remount するよりモジュール経由が安全）、そして**証明書固定（pinning）への対応**——まともなアプリはほぼ pinning をしており、プロキシを立てれば証明書エラーになるのは設計どおりで、設定ミスではありません。明文を見るにはその検証点に対する hook が必要で、具体的なスクリプトは対象アプリの実装次第です。

### 三つ同時に走らせたときのコスト / Running all three at once

| 資源 / Resource | 増分 / Extra | 補足 / Note |
|---|---|---|
| CPU | 明確 | ゲームが既に複数コアを使い、hook と復号がさらに重なる |
| メモリ / memory | 数百 MB 〜 | ゲーム + 対象アプリ + frida-server + 解析ツール |
| 発熱 / heat | すぐ熱くなる | 三負荷同時。放熱が物理的上限 |
| バッテリー / battery | 減りが速い | この用途は給電を推奨 |

**同時にできるが、長時間は勧めません。** 実際の使い方は：対象アプリを仮想画面に置いたまま（静的でメモリだけ食う）、メイン画面で自分のことをする。hook 出力を見たいときだけ切り替えて、見たら戻る。

**You can do it all at once; you should not do it for hours.**

### agent が自動化できる範囲 / How far the agent can automate this

| できる / Can | できない / Cannot |
|---|---|
| 対象アプリを指定ディスプレイで起動 | 「この検証を patch すべきか」を判断する |
| frida-server の起停と版の確認 | パッカーが残っている状態で解析可能なコードへ復元する（別課題） |
| 用意したスクリプトを当て、出力を集計し報告書にする | 一発で当たらなかったときに新しい手を発明する |
| キャプチャ、絞り込み、怪しいホストの列挙 | どのホストが「本来送るべきでない」かを判断する |
| クラッシュ後の再起動と同一手順の再実行 | 毎回の再現を保証する（タイミング依存は元々保証されない） |

**境界は「操作」ではなく「判断」にあります。** 操作は自動化できますが、判断はできません——今回何を探しているのかを、それは知りません。

**The boundary is judgment, not operation.**

### 一つの強い制約 / One hard rule

**`target_display` はあなたが指定します。** agent が「どちらの画面が対象か」を推測することはなく、指定していない画面を読むこともありません。これは実装に埋め込まれた制約で、提案ではありません。

**You specify `target_display`.** The agent does not guess, and does not read any UI you have not pointed it at.

---
## 遠隔操作：スマホは持ち歩ける運用端末 / Remote control: the phone as a pocket ops terminal

ここまでは「スマホの中で何ができるか」でした。この節は一歩外へ出ます：**スマホは端末ではなく、自分で運用しているすべての機器への入口になる。**

### なぜ先にネットワーク層が要るのか / Why you need a network layer first

自分のルーター、サーバー、NAS を遠隔で管理しようとすると、必ず現実にぶつかります：**同じネットワークにいない。** 家庭回線に固定のグローバルアドレスはまず無く、事業者が多重にアドレス変換することもあり、スマホは日中ずっとセルラーと他人の Wi-Fi を行き来します。

従来の答えはルーターのポート転送ですが、固定アドレスが無ければどこへ転送するのか。そこで**オーバーレイネットワーク**が要ります——別々のネットワークに散った機器を一つの仮想サブネットに引き込み、それぞれに変わらないアドレスを持たせる。

### EasyTier：非集中型のオーバーレイ / EasyTier: decentralised overlay

本稿では [EasyTier](https://github.com/EasyTier/EasyTier)（Rust 実装、**LGPL-3.0**、15k+ star、現在も活発）を使っています。理由は三つ：**中心ノードが無い**——ノード同士が直接穴あけし、通らないときだけ中継；**単一バイナリ**——`easytier-core` 一つで動き、スマホの chroot に置きやすい；**クロスプラットフォーム**——ルーター、サーバー、デスクトップ、スマホが同じプロトコル。

**ライセンス注意**：LGPL-3.0 は自由な利用と改変を許しますが、改変して**再配布**する場合は LGPL に従い対応するソースを提供する必要があります。自分で使う分には影響しません。他人に配る前に条款を読んでください。

本機実測の状態（仮想アドレスはサブネットに伏せ字）：

```sh
easytier-cli node
```

| 項目 / Item | 値 / Reading |
|---|---|
| 仮想アドレス / virtual IP | `10.<a>.<b>.x/24`（既定サブネット） |
| ホスト名 / hostname | `Chroot` |
| 対端数 / peers | 8+ |
| 待受 / listeners | `tcp/udp 11010`、`wg 11011` |
| NAT 型 / NAT type | `PortRestricted` |

**この端末はクライアントであり、中継候補でもあります。** どのノードも同じポートを待ち受け、先に繋がったものが他を転送します。サーバー／クライアントの役割分担はなく、トポロジ上の距離だけがあります。

**This device is simultaneously a client and a relay candidate.**

設定は `/etc/easytier/config.toml` にあり、意図的に素朴です：

```toml
instance_name = "<node-name>"
hostname      = "<node-name>"
dhcp = false                     # 固定仮想アドレス。DHCP は使わない

[[peer]]
uri = "tcp://<other-node>:11010"   # 既知の対端を最低一つ。残りは発見に任せる
```

**なぜ DHCP を切るのか。** 欲しいのは決して変わらないアドレスで、`~/.ssh/config` に書くためのものです。DHCP の払い出しは動き、動くたびに設定を直すことになります。

**Why disable DHCP.** You want an address that never changes.

### 鍵をどこに置き、どう使うか / Where the key lives

オーバーレイは「届く」ことしか解決しません。「入れる」は SSH 鍵で解決します。

```sh
# 秘密鍵は chroot 内。パーミッションは 600。でないと ssh が使ってくれない
chmod 600 ~/.ssh/id_ed25519

# 別名で接続。コマンドラインにアドレスを書かない
ssh <router-alias>
ssh <server-alias>
```

`~/.ssh/config` の各別名が仮想アドレスを指します：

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

**三つの固い規律 / Three hard rules**

1. **秘密鍵は端末から出さない。** chroot の `~/.ssh/`、パーミッション 600。コピーしない、自分に送らない、同期フォルダに置かない。
2. **アドレスではなく別名で。** 機器やセグメントを変えても `~/.ssh/config` の一行だけで済み、スクリプトも agent の技能も触らずに済みます。
3. **`from=` を書けるなら書く。** `authorized_keys` で送信元を制限しておけば、鍵を落としても任意の場所から即座に使われることはありません。

2. **Aliases, not addresses.**

### 実際の用途（伏せ字） / What it is actually used for (redacted)

以下はいずれも本機での実用途で、アドレスと機器識別子は伏せてあります：

| 場面 / Scenario | 何をするか / What |
|---|---|
| **ルーター設定** | ポート転送の変更、接続状態の確認、サービスの再起動。帰宅もベンダークラウドも不要 |
| **サーバー運用** | 生存確認、ログ収集、プロセス再起動、パッケージ導入 |
| **自前サービス** | ゲートウェイ、パネル、定期ジョブ。すべてこの網の中にあり、スマホから直接届く |
| **端末間のファイル** | `scp` / `rsync` が二つの仮想アドレス間を走り、第三者を経由しない |
| **CI やバックアップ** | スマホ側の成果物を定期でサーバーへ、あるいはその逆 |

**これが形態にとって重要な理由。** agent が操作できるのはこのスマホだけではなくなります——ルーターに SSH して設定を変え、サーバーでサービスを再起動できる。**スマホは「端末」から「控制面」に変わり**、手元にあるのはポケットサイズの一台だけです。

**Why this matters.** **The phone turns from a terminal into a control plane.**

### 家庭用 NAS / Home NAS

**これは本稿では実測していません。** 同じ方法の自然な延長だから書いてあるだけで、検証済みだからではありません。

**This one is not tested here.**

上の方法で推せば、経路はこうなるはずです：NAS に EasyTier クライアントを入れ → 同じ網に参加 → 固定の仮想アドレスを得る → `ssh` か Web パネルで到達。難しいのは網ではなく **NAS の権限モデル**です。家庭用 NAS の SSH は既定で無効なことが多く、有効にしても管理アカウントに限られるのが普通で、その管理アカウントは自動化に渡すのに向いていません。

> **同じ道は運用だけでなく、仕事の投げ渡しにも使えます。** 次の節では agent 同士がどうタスクを投げ合うかを扱います——LAN の外でも同じように成立します。

### EasyTier の自動起動：実際に何が必要か / EasyTier on boot

一番困るのは「繋がらない」ではなく「再起動後に上がっておらず、三日後に気づく」です。ここは本機の実際の設定です。

#### 誰が起動するか / Who starts it

**chroot 内のサービス一覧です。systemd でもスマホ側の watchdog でもありません。** chroot 内の全サービス（EasyTier、DSH、ゲートウェイ…）を一つの一覧が担当します。

```sh
# /root/chroot-startup.sh の該当項目（構造のみ）
pidof easytier-core >/dev/null 2>&1 \
  || ip -4 addr show tun0 2>/dev/null | grep -q "<virtual-ip>"
```

生存判定は**二系統**：プロセスがいる、または TUN インタフェースが期待のアドレスを持つ。プロセスだけ見ると「プロセスは生きているがトンネルは死んでいる」に騙されます。

#### 起動前に必ず二つ / Two things before starting

```sh
# ① TUN デバイスの権限——ないと easytier は曖昧なエラーで落ちる
chmod 666 /dev/tun /dev/net/tun 2>/dev/null

# ② ポリシールートを追加（重要、下記）
ip rule add to <virtual-subnet> lookup main pref 1000 2>/dev/null
```

**二つ目が最も見落とされます。** Android のネットワーク管理（netd）が仮想セグメントに既定ルートを当てるため、「仮想アドレス宛のパケットが Wi-Fi の既定ゲートウェイから出る」——症状は**トンネルは上がっているのに、どのノードにも届かない**。

このルールは再起動で消えるので、起動のたびに入れ直します。重複判定で冪等にします：

```sh
ip rule show | grep -q "to <virtual-subnet> lookup main" || ip rule add ...
```

#### ログ上限 / Log cap

既定ではログを書き続け、無人で数か月動かすとパーティションを埋めます：

```sh
easytier-core -c <config> \
  --console-log-level off \
  --file-log-level info \
  --file-log-dir <logdir> \
  --file-log-size 5 \
  --file-log-count 1
```

結果：稼働ログ（≤5 MB）＋ローテート 1 本（≤5 MB）で、上限 10 MB 固定。

**実測で踏んだ三つの罠 / Three measured traps**

| 罠 / Trap | 症状 / Symptom | 正解 / Fix |
|---|---|---|
| 同名の TOML フィールドを設定ファイルに書く | 黙って無視される | **CLI 引数のみ**が効く |
| `file-log-count = 0` | 「保持しない」の意味だと思い込む。実際は「ローテートしない」 | `1` を使う |
| `( nohup ... & )` で stdin をリダイレクトしない | 一覧が固まる／タイムアウトする | `< /dev/null` が必須 |

三つ目が最も厄介です。一覧を `sh -s` に流し込む方式だと、背後に回った子がパイプの読み口を相続し、外側が EOF を得られません。症状は「自動起動が動いていない」に見えますが、実際は途中で固まっています。

#### スイッチ一つ、アンインストール不要 / A single switch

```sh
touch ~/.easytier_autostart.off    # 自動起動を止める
rm ~/.easytier_autostart.off       # 元に戻す
```

設定ファイルの一行をコメントアウトするより確実です——調査中に戻し忘れる心配がありません。

### 境界 / Boundaries

- **自分の機器だけを繋ぐ。** この網に入るのは自分のルーター、自分のサーバー。他人の機器を入れず、自分のものでないネットワークを橋渡ししない。
- **鍵の漏洩は開いた扉。** 定期的に交換し、`authorized_keys` から不要な行を消す。
- **オーバーレイは安全ではない。** 到達性は解決するが、認証は SSH の仕事で、どちらも「この機械自体に穴が無いか」は解決しません。更新は打ち続けてください。
- **管理面を公衆に晒さない。** この方式の価値は、**公開ポートを一つも開けずに済む**ことにあります。

- **Your own devices only.**
- **A leaked key is an open door.**
- **An overlay is not security.**
- **Do not expose the management plane publicly.**

---

### 双方向の呼び出し：誰のゲートウェイも誰からでも / Mutual invocation: anyone's gateway, from anywhere

ここまでは「スマホが他を呼ぶ」話でした。逆も同様に成り立ち、そしてそれこそがオーバーレイの本当の価値です——**各ノードは呼ぶ側でもあり、呼ばれる側でもある。**

#### 三つの方向 / Three directions

| 方向 / Direction | 典型的な使い方 / Typical use |
|---|---|
| **スマホ → デスクトップ / サーバー** | SSH 運用、長いタスクの投入、結果の回収 |
| **デスクトップ → スマホのゲートウェイ** | 机でコードを書くとき、モデルはスマホの集約ゲートウェイを通る（アカウントはそちらで設定済み） |
| **スマホ / デスクトップ → ルーター上のゲートウェイ** | ルーターは常時稼働で低消費電力。外出先からも家の枠を使える |

#### なぜ意味があるのか / Why this matters

**ゲートウェイが抽象化しているのは「どのマシン」ではなく「誰のアカウント枠」です。** スマホで設定したアカウントは、ゲートウェイが網から届く限り、机のデスクトップからそのまま使えます——二度目のログインも、二つ目の資格情報の管理も要りません。

**A gateway abstracts "whose account quota", not "which machine".**

逆も同じ：ルーター上のゲートウェイは 24 時間低電力で動くので「家の共有台帳」に向いています。スマホは外出先からそこへ繋ぐだけです。

#### 本機実測のポートと認証 / Measured ports and auth on this device

```
LISTEN  127.0.0.1:3080   ← DSH コンソール、ループバックのみ
LISTEN  0.0.0.0:<gw-b>   ← ゲートウェイ A、全 IPv4 インタフェース
LISTEN  *:<gw-a>         ← ゲートウェイ B、全インタフェース（IPv6 含む）
```

```sh
# 鍵なし・誤った鍵はどちらも拒否される
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:<gw-a>/v1/models
# → 401
```

**区別すべき三点 / Three things to keep straight**

1. **コンソール（3080）はループバックのみ——これは正しい。** agent 全体を動かせるインタフェースなので、網に出すべきではありません。
2. **ゲートウェイ（<gw-a> / <gw-b>）が全インタフェースを待つのは意図的。** 他の機器から呼ばれるのが用途です。
3. **ただし「全インタフェース」は、この機械に到達できる網ならどこからでも試せるということ。** だから認証は任意ではありません。

#### 機器をまたぐ呼び出しに必要な四つ / Four things required

| # | やること / What | なぜ / Why |
|---|---|---|
| 1 | **API Key 検証を有効にする**（「鍵なし呼び出し」を切る） | 全インタフェース + 無認証 = 誰でもあなたの枠を使える |
| 2 | **公衆網から届かないことを確認** | 仮想セグメントの外から到達できてはいけない |
| 3 | **クライアントは仮想アドレスを指定**、例 `http://10.<a>.<b>.<n>:<gw-a>/v1` | アドレス固定、網が変わっても設定不要 |
| 4 | **呼び出し元ごとに別の鍵** | 問題時に特定でき、個別に失効できる |

#### 具体的な分担 / A concrete division of labour

```
ルーター上のゲートウェイ（常時稼働・低消費電力）
   ├─ 家の全機器で共有
   └─ 外出先のスマホはここへ繋ぐ
        │
スマホ上のゲートウェイ（携帯・最新アカウント）
   ├─ 最新の枠が必要なときデスクトップがここへ
   └─ 机上のコードはここを通るので再認証不要
        │
デスクトップ（演算）
   └─ 長いタスク、コンパイル、バッチ——SSH か agent プロトコルで駆動
```

**中心はありません。** オンラインのものを使い、枠が合う方を使う——オーバーレイと複数ゲートウェイが作る弾力性であって、特定のマシンが強いからではありません。

**There is no centre.** Use whoever is online, whichever account quota fits better.

### ゲートウェイはどこに置くか：ルーターかスマホか / Where the gateway lives: router or phone

前節では「どのノードがオンラインでも、そのゲートウェイを使える」と述べました。では**最初の一台**はどこに置くべきでしょうか。どちらの候補も成立します——ルーターとスマホは、家庭の中で 24 時間動き続ける数少ない二台です。選択は好みではなく、四つの制約で決まります。

#### 四つの判断基準 / Four constraints

| # | 基準 / Constraint | ルーター / Router | スマホ / Phone |
|---|---|---|---|
| 1 | **常時稼働と電力 / uptime and power** | 常時通電、筐体全体で 5–15 W | 常時充電か大容量バッテリーで駆動。待機時はミリワット級 |
| 2 | **余力 / headroom** | 旧型は 128–256 MB、シングルコア MIPS/ARM——Node ランタイムを載せる余地がありません。近年の ARM64 + 512 MB 以上ならコンテナが動きます | 8–16 GB、日常利用の後でも数 GB が空きます |
| 3 | **保守性 / maintainability** | ランタイムと依存はベンダーのファームウェアで頭打ち。Node/Python のバージョンは数年遅れます | chroot 内に apt/npm が揃い、必要なものを何でも入れられます |
| 4 | **停電復帰 / power-loss recovery** | 設定しておけば通電復帰で自動起動します | 起動リストが立ち上げます。数十秒遅くなります |

#### なぜ本構成ではスマホに置くのか / Why this setup hosts it on the phone

正直に言えば：**スマホのほうがゲートウェイに向いているからではなく、このルーターが古すぎるからです。** 残ったメモリでは数十 MB の常駐プロセスすら保持できません——起動即回収されるか、そもそも動くランタイムがありません。スマホに置くのは**ハードウェアに強いられた選択**であり、この形態の美点ではありません。

スマホ側の実測コスト：

| 項目 / Item | 実測値 / Reading |
|---|---|
| ゲートウェイの RSS / gateway RSS | 数十 MB 級 |
| 待機時 CPU / idle CPU | 1% 未満、要求が来たときだけ起きます |
| 端末全体の待機 / whole-device idle | ミリワット級（「実測した消費電力」を参照） |
| バッテリーの役割 / role of the battery | 内蔵 UPS に相当：短時間の停電ではサービスが落ちません |

代償も同じだけ正直に：

| 代償 / Cost | 補足 / Note |
|---|---|
| 保守中の停止 / downtime while maintaining | 再起動や更新の間は落ちます。呼ぶ側に再試行が要ります |
| 満充電のままのバッテリー / battery at full charge | 常時充電はセルを劣化させます。冷却と充電方針を決めておくこと |
| 保守の結合 / coupled maintenance | スマホと同じ更新サイクルを共有します。壊れるときは一緒に壊れます |
| 負荷時の発熱 / heat under load | 継続的な並行処理で暖まります。並行数とログ量に上限を置くこと |

#### ルーターへ移すべきとき / When to move it to the router

- 家の機器が増えたとき：ゲートウェイは「一台の付属品」から「家庭で共有する一つの口座」になります
- スマホが長期間オフラインになるとき
- 近年のルーターやソフトルーターに替えたとき：ARM64、512 MB–2 GB、コンテナかネイティブバイナリが動く

**移行チェックリスト（クライアントは無変更）：**

1. 新しいホストでも**同じ仮想アドレスと同じポート**を保つ——これが全クライアントの設定編集を不要にします
2. ランタイムを入れ、アカウントと設定を移します（先に伏せ字化した控えを取ること）
3. 24 時間併走させ、成功率と遅延を比べます
4. クライアントの DNS／レコードを切り替え、旧ホストは一週間ロールバック用に残します
5. ロールバックの引き金を先に決めます：エラー率の上昇か、初回トークン遅延の倍化で戻します

#### 結論 / The conclusion

「ルーターかスマホか」は好みの問題ではなく、四つの制約の関数です。**常時稼働とネットワーク上の位置ではルーターが勝り、余力と道具立てではスマホが勝ります。** この一台のルーターは両方を失っているので、本構成ではゲートウェイはスマホに置きます。ルーターを替えれば、同じ設定がそのまま丸ごと移り、クライアントは一行も直しません。

---
## デスクトップ側 agent との協調 / Cooperating with a desktop agent

前節は「スマホが他の機械に届く」話でした。この節はさらに進みます：**両端の agent が互いに話し、一緒に仕事をする。**

### なぜ分担するのか / Why split, instead of doing it all on one side

スマホは agent を動かせますが、すべてを動かすべきではありません。得意分野が違います：

| 軸 / Dimension | スマホ / Phone | デスクトップ / Desktop |
|---|---|---|
| 演算 / compute | 足りるが限界あり。重い処理で熱くなる | 多コア、大容量メモリ、dGPU |
| 常駐 / uptime | 常に携帯、常にオンライン（身につけている） | スリープする、電源が切れることも |
| 入力 / input | 寝ながら片手で使える | 机に向かう必要がある |
| ストレージ / storage | 数百 GB | 数 TB |
| 得意 / good at | 指示、確認、軽い作業、どこでも | コンパイル、索引、長時間ジョブ、バッチ |

**結論は「どちらが代わるか」ではなく分担です：スマホが判断して命じ、デスクトップが力を出す。**

**The conclusion is a division of labour: the phone decides and instructs, the desktop supplies the muscle.**

### 三つの協調方式 / Three ways to cooperate

| 方式 / Mode | 経路 / Link | 向く場面 / Use when |
|---|---|---|
| **SSH 直結** | スマホから SSH してコマンド実行 | 単発の作業、対話不要 |
| **agent 同士** | スマホの agent が遠隔操作プロトコルでデスクトップの DSH を動かす | 往復確認が必要、複数ターン |
| **二 agent のリレー** | スマホが分割 → デスクトップが実行 → 結果が戻る | 長時間ジョブ、夜間実行 |

> **三つとも同じ LAN を必要としません。** いずれも前節のオーバーレイに乗ります：同一サブネットなら直結、またげばホールパンチングかリレーです。

**二つ目が要です。** デスクトップで DSH を一つ動かし、スマホから遠隔操作で繋ぐ——メッセージを送り、返信を読み、状態を見る。手元で操作するのと変わりません。あなたはベッドでスマホを触っていて、実際に働いているのはデスクトップの十数コアです。

**The second one is the crux.**

### 実際の使い方 / One real pattern

```
あなた（寝ながら、スマホ）：「この画像群を内容で分類して、重複を洗い出して」
  ↓
スマホ agent：まず枚数を確認 → 800 枚、ここでやると長い
  ↓
スマホ agent → デスクトップ agent：「<パス> に 800 枚。内容でクラスタリングし、重複リストを出して」
  ↓
デスクトップ agent：20 分実行、進捗を分割で返す
  ↓
スマホ agent：結果を受け取り、一覧にまとめて渡す
  ↓
あなた：「3・7・12 組は残す。他は削除」
  ↓
スマホ agent → デスクトップ agent：実行、受領
```

**あなたが判断したのは全体で二回だけ。** 間の 20 分は寝ていたか、動画を見ていたか。**これが「モデルを蹬る」の実際の意味です——あなたが力を出すのではなく、タスクが走り、あなたは要所で頷くだけ。**

**You made two judgments in the whole loop.**

### 記憶もついてくる / Memory follows you

副産物として価値があるのは：**スマホ側の記憶層に「前回デスクトップが何をしたか」が残る**こと。翌日スマホで「昨日の分類終わった？」と聞けば答えられます。結果はすでに記憶に書かれているからです。

だからこそ記憶層はモデル選択より重要です：**モデルを替えても連続性は壊れないが、記憶が切れると全部切れる。**

**Swapping models does not break continuity; breaking memory breaks everything.**

### 代償と境界 / Costs and boundaries

| 項目 / Item | 説明 / Note |
|---|---|
| 回線品質 / link quality | 両端がオンラインであること。デスクトップがスリープすると届かない |
| 遅延 / latency | 網を跨ぐと一往復に数百 ms〜数秒。ミリ秒単位の対話には向かない |
| 文脈の二重化 / doubled context | 両側が各自で会話を持つ。重要な結論は明示的に記憶へ書き戻さないと分岐する |
| 権限 / permissions | デスクトップ側 agent はデスクトップの全権限を持つ。**不可逆な操作は人へ返す** |

**最も事故りやすいのは四つ目です。** デスクトップ agent はファイルを消せ、スクリプトを走らせ、設定を変えられます。スマホから出た指示が最後まで自動で通れば、理解のずれ一回が事故一回です。**だから協調設計には「止まって聞く」段階が要ります**——毎回ではなく、結果が大きい操作には必ず。

**The fourth one is where things go wrong.**

### 前節との関係 / How it relates to the previous section

遠隔操作は**人**が機器に届く話、この節は **agent** が agent に届く話。どちらも同じ層に乗ります——EasyTier が網を作り、SSH が認証し、その上で agent プロトコルが走る。

一度組めば三つ同時に手に入ります：人がログインでき、agent が繋がり、ファイルが双方向に流れる。

---
### 同じ形態のもう一つの実例：デスクトップ側の双子

アーキテクチャ図には「デスクトップ DSH」のノードがあります。ここで展開します：**それは普通の開発機ではなく、同じ形態が x86 に置いた第二の実例です。**

**この節の一部は記録に基づくもので、現時点の実測ではありません**——執筆時、そのマシンは電源オフでした。未検証の箇所にはその旨を付けてあります。

#### ハードウェアとシステム形態

| 項目 | 値 |
|---|---|
| ホスト | Windows PC |
| 仮想化 | WSL2（本物の Linux カーネル） |
| アーキテクチャ | x86_64 |
| ディストリ | Ubuntu 26.04 |
| ネットワーク | WSL mirrored モード（ホストと IP 共有）+ EasyTier ノード |

**スマホとの分担**：x86_64 の Ghidra とコンパイルツールチェーンは arm64 よりずっと速い——重い作業はこちらへ、判断と常時携帯はスマホへ。

#### 中に入っているもの

- **DSH（同じ Harness）**：同じ `--profile web`、同じプラグイン構成（記憶＋認証省略）。記憶システムも同じ三層——**二つの実例の記憶はそれぞれ独立**で、重要な結論は明示的に書き戻さないと分岐します。
- **EasyTier ノード**：同じオーバーレイに参加、仮想アドレス固定。二台は互いに SSH でき（`ssh -p <port> root@<virtual-ip>`、各自が相手専用の鍵を持つ）、agent 同士でも互いを駆動できます。
- **リバースツールチェーン**：x86_64 版の Ghidra、jadx 一式。arm64 でも動きますが、大きな解析はこちらのほうが速く終わります。
- **コンパイル能力**：完全なターゲットツールチェーン。スマホ側は検証に、デスクトップ側は産出に。

#### 自動起動と保活：スマホ側と同形だが方法が違う

**問題は同源**：WSL インスタンスは常時稼働ではありません——Windows はアイドルの VM をサスペンドし、サスペンド中はネットワークが全断し、オーバーレイ上のこのノードは「消えた」状態になります。スマホ側が防ぐのは「端末終了が mount ns を道連れにする」こと、こちらが防ぐのは「ホストのアイドル回収が VM 全体を巻き込む」ことです。

二つの防衛線（いずれも設定レベルの通常手段）：

1. **`.wslconfig` でアイドルサスペンドを無効化**（`vmIdleTimeout` をサスペンドなしに）。VM は常駐し、ネットワークは切れません。
2. **mirrored ネットワークモード**（`networkingMode=mirrored`）：WSL がホストのインタフェースを共有し、EasyTier と SSH のポートが直接ホストに現れるため、ポート転送が不要です。

WSL 側には systemd があるので、サービスの自動起動は通常の systemd unit で済みます——**スマホ側の `service.d` と違い、自作の守護機構は不要**です。mount ns の問題がそもそも存在しないからです：WSL のファイルシステムは hypervisor が保持し、どの端末にも掛かっていません。

**端末非依存の保活との対照**：スマホには `setsid + sleep infinity` の holder が必要ですが、デスクトップ側に等価物は要りません——ただし**両側で鍵の規律は同じ**です：専用鍵は各自のマシンから出さず、`authorized_keys` は送信元を制限します。

#### スマホとの協調

| 方向 | 内容 |
|---|---|
| スマホ → デスクトップ | 長いタスクの投入：大容量ファイルの解析、バッチコンパイル、索引構築 |
| デスクトップ → スマホ | スマホのゲートウェイのモデル枠でコードを書く（アカウントはスマホ側で管理） |
| 双方向 | ファイル互送（scp、第三者を経由しない）；agent プロトコルで互いを駆動 |

#### 状態の透明性

**執筆時のこのマシンの状態：電源オフ、到達不能。** これ自体が「複数実例の形態」の実像です——ノードは上下線し、オーバーレイの意味はまさに**オンラインなら自動で戻り、オフラインなら誰も邪魔しない**ことにある。スマホ側の記憶にこのマシンのアドレスと役割が残っています。起動して入網すれば、すべて元通りです。

> 次の節では「タスクの投げ渡し」を端から端まで展開します：相手をどう見つけるか、同じ LAN でなくてもなぜ通るのか、結果はどこに残るのか。

---

## 多設備 harness 協調：互いに仕事を投げる / Multi-device harness cooperation: dispatching work to each other

前節が示したのは「両側の agent が一緒に働ける」ところまでで、**どう繋がるのか、誰が先に口を開くのか、結果はどこに残るのか**は書いていません。この節はその仕組みを詰めます。同じ harness を入れた数台は互いが見えていて、仕事をそのまま投げられます。受け取った側が自分のセッションを開いて実行し、終わったら結果を投げ返す。**SSH でログインする必要も、あなたが人手の中継になる必要もありません。**

### 「繋ぐ」から「投げる」へ / From logging in to handing over

同じ「別の機械に働かせる」でも、三つのやり方の違いは**誰が文脈を持つか**です：

| やり方 / Approach | 誰が動くか / Who acts | 文脈コスト / Context cost | 向く場面 / Use when |
|---|---|---|---|
| **SSH 直結** | あなた、または手元の agent がコマンドを打つ | すべてが手元に載る：コマンド、出力、エラーまで戻ってくる | コマンド一本で済むこと |
| **遠隔操作セッション** | 手元の agent が相手のセッションを駆動する | 手元が相手のセッション状態を抱え続ける。往復が増えるほど重い | 何度も問い返す、一句ずつ確認する |
| **タスクの投げ渡し** | 相手の agent がやり方を自分で決める | 手元に残るのはタスクと結果だけ。途中の過程は手元の文脈を食わない | 目標が明確で、過程は相手に任せられる |

**三つ目の違いは「渡す」ことです。** 言うのは欲しい結果であって、手順ではありません。相手がどのコマンドを打ち、何分走り、途中で何度失敗してやり直したか——どれもあなたの文脈には入りません。

### トポロジー：一枚の網の中の対等なノード / A mesh of peers, not a star

```
        <node-a> ──┐
                   ├── mesh · 任意の二ノードが直結 · 双方向 · 主従なし
        <node-b> ──┤
                   │
        <node-c> ──┘
```

三点：

1. **中心ノードはありません。** スマホはスケジューラではなく、たまたま最も長くオンラインなだけです。デスクトップからサーバーへ、サーバーからスマホへ戻す——同じように成立します。
2. **各ノードは投げる側でもあり、実行する側でもあります。** 入っているのは同じ harness で、役割はその瞬間にどちらが何を必要としているかで決まります。
3. **連鎖できます。** A が B にコンパイルを投げ、B が終わったら C に配備と検証を投げ、結果は経路をたどって A に戻る——**途中の各ホップは相手側が自分で始めたもの**で、A は C を知っている必要がありません。

### 発見：IP もポートも入れない / Discovery without addresses

ペアリングに要るのは名前一つです：

- **同じ LAN**：ノード同士がマルチキャストで数秒のうちに現れます。アドレスを入れる必要はありません。
- **マルチキャストが塞がれている**（多くのルーターは既定で塞ぎます）：「LAN 探査」を押せば同じセグメントを直接スキャンします。ポートが通っていれば見つかるので、**マルチキャストに依存しません**。
- **セグメントをまたぐ／地域をまたぐ**：次の小節へ——オーバーレイ網か、内蔵のインターネット組網です。
- **ポートが衝突する**：同じ機械で複数インスタンスを走らせると自動でランダムポートへ退避します。マルチキャストで見つかるので、**ポートを覚えて機械を探すのはやめる**こと。

**ここが肝心です：アドレスは実装の詳細であって、設定項目ではありません。** 機械に名前を付け、以後は名前で呼びます。

### 同じ LAN でなくても協調できる / It does not require the same LAN

ここは最も誤読される箇所なので、独立させて書きます：**「同じ LAN」は最短経路であって、前提条件ではありません。**

| 経路 / Path | どう通るか / How it connects | 前提 / Prerequisite |
|---|---|---|
| 同じ LAN | マルチキャストで発見、直結 | なし——入れるだけで使える |
| オーバーレイ網 | 前節の EasyTier が二台を同じ仮想セグメントへ引き込む | 両端が同じ網に入っていること |
| 内蔵のインターネット組網 | パネルで認証コードを一度入れると、プラグインがユーザー空間ノードを自動で立ち上げる | 認証一回。クライアントの導入も Go の導入も不要 |
| 手動カード | 相手のアドレスとポートを直接入れる | 相手に到達できる（ポート開放か中継） |

**網をまたいでも機能は同等です。** 発見、投げ渡し、結果の返送、タスク記録——LAN の中とまったく同じです。**「LAN なら全部、跨げば妥協」ではありません。** 違うのは遅延と帯域だけ：LAN はミリ秒、網を跨ぐと一往復に数百ミリ秒から数秒。

**NAT の向こうでも通ります。** ホールパンチングが通れば直結、通らなければ中継——だから「家庭回線に固定のグローバルアドレスがない」「スマホがセルラーにいる」は障害になりません。本当の前提は一つだけ：**両端が互いに到達できるチャネルを一本立てられること。**

**この経路は遠隔操作と同じ層の網に乗ります。** 前文の EasyTier、SSH、agent プロトコルは、ここでは同じ道を走る三つです：人がログインでき、agent が繋がり、タスクを互いに投げられる。

### 一度の投げ渡し、端から端まで / One dispatch, end to end

```
あなた（スマホ、寝ながら）：「この画像群を内容で分類して、重複を洗い出して」
  ↓
手元の agent：まず枚数を確認 → 800 枚、ここで走らせると遅い
  ↓
投げる → <node-b>（持たせるもの：欲しい結果、作業するディレクトリ、この件のスレッド識別子）
  ↓
相手の agent：受け取る → セッションを開く → どう分類するかを自分で決める → 20 分走る
  ↓
相手が結果を投げ返す：一覧＋終了コード＋生成物のパス
  ↓
手元：結果がタスク記録に入る → 一覧にまとめてあなたへ渡す
  ↓
あなた：「3・7・12 組は残す。他は削除」
  ↓
もう一度投げる（同じスレッド）→ 相手が実行 → 受領
```

**肝心な意味論：届いたことと、終わったことは別です。** 投げ渡しの成功は相手が**受け取った**ことしか意味しません。走り終えた結果は相手が**もう一度投げ返して**きて、タスク記録に残ります。途中で相手は失敗するかもしれませんし、やり直すかもしれませんし、あなたに問い返すかもしれません——それはすべて相手のセッションの中で起き、あなたが見るのは最終の受領だけです。

### タスクは一等市民 / Tasks are first-class

| 概念 / Concept | 何をするか / What it does |
|---|---|
| **スレッド識別子** | 同じ件の複数メッセージが同じセッションを再利用する。相手は前のターンの結論を覚えているので、背景を毎回言い直さなくて済む |
| **作業ディレクトリ** | 相手がどのディレクトリで働くかを固定する。あなたの知らない場所でファイルを触らせない |
| **新規セッションの切り替え** | 同じ件だが文脈をきれいにして開き直したいとき。スレッドは変わらず、履歴だけが消える |
| **タスク記録** | 投げたものも受けたものも残す：誰が投げたか、いつ、結果は何か、失敗の理由は何か |
| **連鎖投げ渡し** | 相手はさらに次の一台へ投げられる。A は C を前もって知らなくてよい |

**なぜスレッドを再利用するのか。** 再利用しなければ毎回ゼロから要件を説明し直すことになり、「文脈を節約する」という出発点と正反対になります。再利用すれば、二回目は「3・7・12 組は残す」だけで足ります。

### 権限と境界 / Permissions and boundaries

| 項目 / Item | 既定 / Default | 説明 / Note |
|---|---|---|
| 相手タスクの書き込み権限 | 制限付き書き込み | 全ディスクは渡さない。必要なら機械ごとに明示的に緩める。緩めた代償は自分で引き受ける |
| ペアリング | オフ | オンにすると両端が同じコードを持ち、コードの合わない要求はその場で拒否される |
| ペアリングコードの強度 | — | 平文ヘッダで運ばれる。誤って繋いできた見知らぬ機器は止められる。オーバーレイ経由ならリンク全体が暗号化されており、**裸のセグメントで直接繋ぐ場合に限り、同じセグメントの傍受は止められない** |
| 状態ファイルの破損 | ペアリングを強制オン | 読み出せなければ締める側に倒れる。ファイルが壊れたからといって黙って開くことはない |
| 一括停止 | — | LAN とインターネット組網は別々に止められる。即時反映され、そのまま持続する |

**三つの固い規律：**

1. **自分の機器だけを入れる。** この網に居るべきは、あなたのスマホ、あなたのデスクトップ、あなたのサーバーだけです。他人の機械を加えず、自分が持たない網をブリッジしないこと。
2. **コンソールは外に出さない。** 手元の harness の Web コンソールはループバックだけで待ち受けます。agent 全体を動かせるものなので、セグメントに晒す理由がありません。
3. **危険な操作は人に残す。** 投げる側は相手の権限を緩められますが、**データの削除、システム設定の変更、本番サービスの操作**は、投げる指示の中に「まず止まって聞け」と明示すべきで、最後まで自動で走らせるべきではありません。

### 投げるべきでないとき / When not to dispatch

| 状況 / Situation | なぜ / Why | 代わりに / Instead |
|---|---|---|
| 相手がオフライン | 投げ渡しは並ぶだけで、機械を起こしはしない | 先に起こすか、オンラインのノードに替える |
| ミリ秒の往復 | 網を跨ぐと一往復に数百ミリ秒から数秒 | 手元でやるか、SSH の一回実行 |
| 大きなファイルの運搬 | タスク経路は指示と結果のためで、GB 級の生成物のためではない | `scp` / `rsync` を同じ網で |
| 一歩ずつ判断が要る | 相手は自律で走り、途中で聞いてこない | 遠隔操作セッションで、ターンごとに確認 |
| 一度きりの単発コマンド | 投げ渡しのオーバーヘッドが利益を上回る | SSH 直結 |

**最後の一つが見落とされやすい：すべての跨機操作がタスク経路に値するわけではありません。** 判断基準は「相手が過程を自分で決める必要があるか」。あるなら投げ、ないなら SSH です。

### 前後の節との関係 / How it fits

- **前々節（遠隔操作）**：人が機器に届く——網の層と SSH。
- **前節（デスクトップ側 agent との協調）**：「agent が agent へ」を提起したが、まだ発想の段階。
- **本節**：その発想を仕組みにする——発見、網を跨ぐこと、投げ渡し、返送、記録。
- **次節（分散エージェント連携）**：常駐二台の間の四つのチャネル——オーバーレイ、SSH と転送、タスクチャネル、MCP ブリッジ——を扱います。

網を一度組めば三つが揃います：**人がログインでき、agent が繋がり、タスクを互いに投げられる。** これは「マルチデバイス」が数台を寄せ集めることではなく、**それぞれに判断力を残したまま、必要なときだけ結果を交換する**ことでもあります。

---

## 分散エージェント連携：リモート演算・四つのチャネル・MCP ツールブリッジ / Distributed agent interlink: remote compute, four channels and an MCP bridge

前の二節は「人がどう他の機械に届くか」と「タスクがどう投げられるか」を扱いました。この節はその下の層を埋めます：**両方が常駐している二つのインスタンスの間に、実際に何が架かっているのか。** スマホ側のインスタンスを **C**、デスクトップ側を **W** と呼びます。どちらも主ではありません——C は「常にその場にいること、見えること、触れること、判断できること」で勝り、W は演算力、GPU、大きなファイルで勝ります。どちらも相手のツールを呼べ、方向はその時点のタスクが決めます。

### なぜ「両方が常駐」で性質が変わるのか / Why "both resident" changes the nature of it

| 形態 / Setup | 失敗の扱い / How failure is handled | 結果 / Consequence |
|---|---|---|
| ときどき繋ぐ / connect occasionally | 繋がらなければ次の機会に / retry some other time | チャネルは「使える資源」であり、インフラではない / the link is a resource, not infrastructure |
| 両方が常駐 / both resident | 勝手に戻り、戻った後の意味も変わらない / it must come back by itself, semantics unchanged | チャネルがインフラになる：アドレスが安定し、自己修復し、状態が見える / the link becomes infrastructure: stable addresses, self-healing, observable |

**したがって設計目標は「繋がる」から「自分で戻る」へ移ります。** 以下の四つのチャネルはそれぞれに再接続と生存確認を持ち、人が突いて回る必要はありません。

### 層で見る詳細 · 図三の展開 / Layered detail: Diagram 3 expanded

```
C · スマホ（Android + Ubuntu chroot）
├─ 入口    本機 DSH :3080（ホーム画面 / タイル / カプセル）。W のパネルを見るなら → 本機 :<fwd-b>（ループバックのみ、W:3080 へ転送）
├─ ツール  MCP server :<mcp-port>（tun のみ）· 撮影 / 入力 / ファイル / シェル / センサー
├─ タスク  mesh チャネル :<mesh-port>（token ヘッダ）· 投入 / スレッド / 結果 / ログ
├─ モデル  ゲートウェイ :<gw-a> :<gw-b>
├─ 記憶    実行時 / 文書 / 長期ストア
└─ キーパー 起動リスト → watchdog 60s → 転送キーパー（flock + バックオフ）
                 │
                 │  EasyTier オーバーレイ（ノード間暗号化 · 穴あけ／中継）
                 │  10.<a>.<b>.<c>  ⇄  10.<a>.<b>.<w>
                 │
W · デスクトップ（Windows + WSL2）
├─ 入口    本機 DSH :3080。C のパネルを見るなら → 本機 :<fwd-a>（ループバックのみ、C:3080 へ転送）
├─ ツール  MCP server :<mcp-port>（tun のみ）· ビルド / GPU / 大容量ファイル / トランスコード
├─ タスク  mesh チャネル :<mesh-port>（token ヘッダ）
├─ アクセス sshd :<ssh-port>（鍵認証 · 送信元制限）
├─ 記憶    三層（C とは独立）
└─ キーパー systemd · アイドル停止なし · ミラーリングされたネットワーク
```

**これは四つの競合する設計ではなく、一本の回線上の四つの能力です。** ① が無ければ、残り三つには語るべきアドレスがありません。② が無ければ、壊れたときに人が中へ入れません。③ が無ければ、すべてのタスクを一歩ずつ打ち込むことになります。④ が無ければ、「向こう側のあの特定の能力が要る」たびに専用スクリプトを書くことになります。

### 四つのチャネルはそれぞれ何を担うか / What each channel is for

| # | チャネル / Channel | 運び手 / Carrier | 典型的なポート / Typical port | 認証 / Auth | 失ったとき / On loss |
|---|---|---|---|---|---|
| ① | オーバーレイ / overlay | L3 の仮想サブネット / an L3 virtual subnet | — | オーバーレイ自身のノード鍵 / the overlay's own node keys | キーパーがバックオフ付きで再接続 / keeper reconnects with backoff |
| ② | SSH と転送 / SSH and forwards | 人のログイン、コンソール転送 / human login, console forwarding | `:<ssh-port>` · `:<fwd-a>` · `:<fwd-b>` | 片側ごとに一つの鍵、送信元を制限 / one key per side, source-restricted | 転送キーパーが再接続 / forward keeper reconnects |
| ③ | タスクチャネル / task channel | 投入、スレッド、結果、ログ / dispatch, threads, results, logs | `:<mesh-port>` | `X-Dsh-Mesh-Token` | 待ち行列に入れるか、明示的に失敗する / queue or fail explicitly |
| ④ | MCP ブリッジ / MCP bridge | `tools/list` · `tools/call` · ファイルダウンロード / file download | `:<mcp-port>` | 同じ token / the same token | 大きな音で失敗し、決して黙って降格しない / fail loudly, never silently downgrade |

### チャネル一 · まず安定したアドレス / Channel 1 · a stable address first

跨機設計で最初に死ぬのはサービスではなく**アドレス**です。WiFi の切り替え、DHCP の更新、WSL の再起動——どれも「前回の IP」を無効にします。直し方は一つだけ：**アドレスは LAN ではなくオーバーレイに配らせる。**

- 各ノードは一つの網に参加し、物理的な網が変わっても生き残る固定の仮想 IPv4 を得ます
- ノードは**名前**で互いを呼び、設定に IP を直書きしません
- ノードは出入りしても他に影響しません：W の電源が落ちても C は動き続け、落ちるのはそのチャネルだけです
- 生存判定は「仮想アドレスに届き、ポートが応答する」ことで、「前に見かけた」ことではありません

**それでもアドレスが動くとき。** プロセスは起動時に指定されたインタフェースから IPv4 を**その場で読み**、取れればそこに束縛し、取れなければループバックへ退きます——`0.0.0.0` に束縛して運試しをするより、その回だけ使えないほうがましです。この規則は第四のチャネルでもう一度現れます。露出面の主幹スイッチだからです。

### チャネル二 · SSH：人の後門と、コンソールの転送 / Channel 2 · SSH: a human back door, and consoles forwarded

ここでの SSH は単なる遠隔ログインではありません。三つの仕事があります：

1. **人の後門** — 何かが壊れたとき、自己修復を待たずに入ってプロセス・ポート・ログを見る
2. **コンソール転送** — 両端の Web コンソールはループバックだけを待ち受けます。向こうのパネルを見るには、それをインタフェースに束縛するのではなく**転送**して手元のループバックへ引き込みます
3. **ファイルと単発コマンド** — タスクチャネルを占領すべきでない小さな転送と単発のコマンド

| 項目 / Item | 実際のやり方 / Practice |
|---|---|
| 待ち受け / listen | 仮想サブネットから届く範囲にだけ束縛し、公開側には出さない |
| 認証 / auth | 方向ごとに**専用の**鍵（普段使いの鍵ではない）。`authorized_keys` は送信元で制限 |
| 転送ポート / forward ports | `:<fwd-a>` と `:<fwd-b>` はどちらも `127.0.0.1` だけに束縛し、仮想アドレスには束縛しない / both bind `127.0.0.1` only, never the virtual address |
| コンソール / console | 両側とも `127.0.0.1` に束縛。向こうのコンソールへは `-L` で届く |
| 維持 / keep-alive | キーパーがロックを持ち、バックオフ付きで再接続。端末とは切り離す |
| 生存確認 / liveness | `/proc/<pid>/cmdline` と `comm` を読む。`pgrep -f` ではない |

**コンソールを実インタフェースに束縛してはいけない理由。** そのポートは agent 全体を動かします——機械の完全な制御と等価です。サブネットに束縛すれば、そのサブネットに届くものすべてに制御を渡すことになります。ループバック + 転送なら、**鍵を持ち、自分から接続を起こした相手だけ**に渡ります。これはこの設計全体で最も譲れない規則です。

**転送は両方向に走ります。** C は W のパネルを、W は C のパネルを必要とします：方向ごとに一つのトンネル、一つの鍵、一人のキーパーです。どちらかが再起動しても死ぬのはそのトンネルだけで、もう一方は動き続けます——**双方向は対称ではない。二本の脚は独立です。**

### チャネル三 · コンテキストを焼かずに仕事を投げる / Channel 3 · dispatching without burning context

仕組みは前節で扱いました。常駐が加えるのは三つの規律です：

| # | 規律 / Rule | 理由 / Why |
|---|---|---|
| 1 | **仕事ごとに一つのスレッド id を使い回す** / reuse one thread id per job | 向こう側は前の回を覚えているので、二回目に背景を述べ直す必要がない / the far side remembers earlier rounds; round two need not restate the background |
| 2 | **訂正・取り消し・損切りは新しいスレッドを開く** / corrections, cancellations and stop-losses open a new thread | 古いスレッドの中で遅れて届いた取り消しは「まだ有効」と読まれる / a late cancellation inside an old thread gets read as "still valid" |
| 3 | **一つのペイロードには上限がある（およそ二千文字）** / payloads are capped (roughly two thousand characters) | 長い説明は切り捨てられ、向こうはその半分を実行する / long descriptions get truncated and the far side executes half of it |

**二番目が実際に人がつまずくところです。** 本機での実測例：古いスレッドの中で取り消しを送ったところ、向こうは誰かが気づくまで元の仕事を三十分以上走らせ続けました。**結論：訂正の類は必ず新しいスレッドを開き、その一行目に「前のスレッドは無効、実行を止めよ」と書きます。**

**大きなペイロードをタスクチャネルに押し込まないこと。** ここは指示と結果のためのもので、ギガバイト級の成果物はファイル端点（チャネル四）か `rsync` を通します。さもなければ切り捨てられるか、向こうのメモリを食い潰します。

### スマホがビルドを持てないとき：リモート演算 / When the phone cannot hold the build

これは「気軽にデスクトップを借りる」話ではなく、この形態で最も厳しい要件です：**スマホは判断し検証できますが、大きなビルドは本来その仕事ではありません。** メモリのピーク、全コアのスループット、熱の上限、持続的な書き込み——四つのうち少なくとも三つでスマホは負けます。

| タスク / Task | スマホで可能か / Feasible on the phone | 本当のボトルネック / Real bottleneck | デスクトップでは / On the desktop |
|---|---|---|---|
| 大規模 C/C++（カーネル、ネイティブライブラリ、AOSP モジュール）/ large C/C++ (kernel, native libs, AOSP modules) | 不可 / no | 20 GB 級のピーク、数時間の全コア稼働 / 20 GB-class peaks, hours of all-core work | 30–90 min |
| マルチモジュール JVM（Gradle）/ multi-module JVM (Gradle) | ぎりぎり、しかも熱で絞られる / barely, and it throttles | ビルドデーモンだけで 3 GB 以上を食う / the build daemon alone eats 3 GB+ | 5–15 min |
| Rust とクロスビルド / Rust and cross builds | 動くが遅い / runs, slowly | 依存のダウンロードとビルドキャッシュ / dependency downloads and build caches | 2–10 min |
| 大容量ファイルのリバースエンジニアリング / large-file reverse engineering | 1.5 時間級、しかも熱くなる / ~1.5 h and it gets hot | ヒープサイズと CPU 時間 / heap size and CPU time | はるかに速い / much faster |
| トランスコード、画像の一括処理 / transcoding, batch images | 動くが苦しい / runs, struggles | 使えるハードウェアエンコード経路がない / no usable hardware encode path | GPU 加速 / GPU-accelerated |
| GB 級の成果物 / GB-scale artefacts | ストレージと書き込み寿命の両方が効く / storage and write endurance both count | 持続的な書き込み増幅 / sustained write amplification | ディスクは安い / disks are cheap |

**三つの引き金。どれか一つでも当てはまれば投げます：**

1. **メモリのピークがスマホの空きを超える** — 「遅い」ではなく「絶対に終わらない」
2. **十分を超え、しかもその間スマホを使いたい** — 熱による絞りが十分を四十分に変えます
3. **成果物が空きストレージより大きい** — 入らなければ入らない

#### 投げるテンプレート / The dispatch template

```
Goal:    何をビルドし、成果物をどのディレクトリへ置くか
Env:     どのツールチェーン、どのバージョン、どの環境変数
Limits:  /work/<job> の下だけに書く。既存のプロジェクトとグローバルキャッシュは触らない
Accept:  終了コード + 成果物一覧（パス、サイズ、ハッシュ）+ ログ末尾 100 行を返す
Failure: 生のエラーの先頭 200 行を貼る。依存を変えたりダウングレードしたりしない
```

人が落としがちなのは**受け入れ条件**と**失敗時**の二行です。結果は具体的です：向こうは「終わった」と言うのに成果物のパスが来ない。あるいは失敗して勝手に依存を変え、二回目の実行は思っているバージョンではない。**投げるのは願いではなく、受け入れ条件付きの委託です。**

#### 全経路：リモートビルド一回 / The full path: one remote build

```
C 判断：ここはメモリが足りない、投げる
  ▼  投入（スレッド + 四段のテンプレート）
W 受信 → 自分でビルドを開始 → 一度失敗 → 再試行 → 成功
  ▼  返送：exit 0 · 成果物 /work/job-1203/out.tar · 12.4 MB · sha256:…
C ファイル端点から分割ダウンロード → サイズとハッシュを検証 → 前回の成果物と差分を取る
  ▼  あなた：「入れて試して」
C 成果物をスマホ側の検証環境へ押し込む → スモークテストを一周 → 通る
  ▼  結論を記憶へ：このビルドがどう作られたか、どこで詰まったか
```

**二点に注意：** 成果物は**タスクチャネルを通りません**（あれは指示のためです）——ファイル端点か `rsync` を通ります。そして**検証はスマホ側に残ります**——スマホが実際の使い方に最も近く、デスクトップは産出だけを担います。

#### SSH で直接走らせない理由 / Why not just SSH and run it

| やり方 / Approach | 向くもの / Fits | 向かないもの / Does not fit |
|---|---|---|
| 直接 SSH / direct SSH | コマンド一つ、出力一行 / one command, one line of output | 多段ビルド、再試行、数百行のログ / multi-stage builds, retries, hundreds of log lines |
| 投入 / dispatch | 目標が明確で、過程を自律に任せられる / clear goal, process can be autonomous | ミリ秒の往復、一歩ずつの確認 / millisecond turnarounds, step-by-step confirmation |

**ビルドは自然に後者です。** 失敗し、再試行し、数百行のログと中間生成物を出します。それをすべてスマホのコンテキストへ引き戻すのは、節約した演算を燃やしたコンテキストに交換することです。

### チャネル四 · MCP ブリッジ：能力をツールにする / Channel 4 · the MCP bridge: capability as tools

#### なぜこの層が要るのか / Why this layer exists

これが無ければ、C が W の GPU を欲しがるたびに専用スクリプトが一つ、W が C からスクリーンショットを欲しがるたびにまた一つ。**両側に N の能力があれば N×M 本のスクリプトができます。** MCP は「向こう側にできること」を一つのツール一覧に畳みます：列挙、呼び出し、返却——意味は固定です。

| 側 / Side | 出すもの / What it exposes | 読み取り専用か書き込みか / Read-only or writable |
|---|---|---|
| C（スマホ）/ C (phone) | スクリーンショット、ビュー木、タップと入力、ファイル IO、シェル、通知、センサー / screenshots, view tree, taps and input, file IO, shell, notifications, sensors | 撮影と読み取りは読み取り専用。タップと書き込みは別のツール / capture and reads are read-only; taps and writes are separate tools |
| W（デスクトップ）/ W (desktop) | ビルド、GPU 推論、一括トランスコード、大容量ファイルの索引、OCR / builds, GPU inference, batch transcoding, large-file indexing, OCR | 成果物は取り決めたディレクトリに落ち、ツールはパスを返す / artefacts land in agreed directories, tools return paths |

**共有の規則：ツール名はローカルのパスを漏らさず、引数は取り決めたディレクトリ内の相対パスだけを運びます。** 向こう側は呼び出し側を壊さずに機械やディレクトリを変えられます。

#### 束縛：トンネルのインタフェースだけ / Binding: the tunnel interface only

```
start ─▶ MCP_BIND_IFACE で指定されたインタフェースから IPv4 を読む
           ├─ 見つかった ─▶ そのアドレスに束縛
           └─ 見つからない ─▶ 127.0.0.1 に束縛（この回は使えないが、露出もしない）
```

三つの禁止：`0.0.0.0` は決して使いません（物理セグメントとホスト上のすべてに露出します）。公開アドレスも使いません（前提は公開ポートゼロです）。「前回の IP」も使いません（動いた後では古い値が死んだインタフェースに束縛され、見た目は正常なまま起動に失敗します）。

#### 認証：同じ token を使い回す / Auth: reuse the same token

| 項目 / Item | 実際のやり方 / Practice |
|---|---|
| ヘッダ / header | `X-Dsh-Mesh-Token: <secret>`、タスクチャネルと同じ秘密 |
| リンク / link | ヘッダは平文だが、その下の回線はオーバーレイが暗号化している / the header is plaintext, but the link under it is encrypted by the overlay |
| 送信元 / source | 秘密を持つノードだけ。匿名モードはありません |
| ローテーション / rotation | 交代後は両側のキーパーを再起動します。古い接続は切れます |
| 監査 / audit | 呼び出しごとに：送信元、ツール、所要時間、結果コード |

**MCP に別の資格情報を用意しない理由。** 二つ目の資格情報は、二つ目の同期ずれの種です。タスクチャネルとブリッジは同じ仮想サブネットの内側からしか呼ばれないので、**一つの秘密と一つの網**がすでに最小の面です。

#### 一つのインスタンス、一つのロック / One instance, one lock

ブリッジは単一インスタンスです。二つのプロセスが一つのポートを競合すると、負けた側は「起動した」ように見えたまま何にも束縛されず、呼び出し側は存在しないサービスと話すことになります。そこでファイルロックです：起動時に `flock` を取り、失敗したら「すでにインスタンスが動いている」と言って終了します。ロックはプロセスと共に生きて死にます。**動いている間にロックファイルを消してはいけません**——消すと二つ目のインスタンスがポートを奪えます。

#### 大きなペイロード：ファイル端点 / Large payloads: the file endpoint

JSON-RPC の中に Base64 を入れるのは間違いです：三分の一ほどバイトが増え、単一メッセージの上限で切り捨てられます。したがってツールは**パスと要約を返し**、成果物は HTTP で運びます：

```
GET /file?name=<相対パス>
  ├─ パスは許可ディレクトリの内側に留まること。絶対パスも `..` も不可
  ├─ 読み取り専用。既存のファイルを上書きしない
  └─ 大きすぎる要求は実際のサイズを添えて拒否する
```

**一行で言えば：指示は JSON で、成果物は端点で、混ぜない。**

#### 失敗の意味論 / Failure semantics

ブリッジは**決して黙って降格しません**：向こう側に届かなければ、手元で静かに劣った仕事をするのではなく「届かない」と報告します。理由は実務的です——**劣化した結果は正しく見えます**。誰かが気づく頃には記憶にも結論にも入っていて、後始末のほうが明示的な失敗一回よりはるかに高くつきます。

### 外から互いを直す / Repairing each other from the outside

二つの常駐インスタンスの最も実用的な利益は演算ではなく**冗長性**です：片側の agent が起動しないとき、もう片側が外から扉を開けられます。前提は三つ——入る道（SSH）、サービスを起こす方法を知っていること（起動リスト）、何を変えたかの記録（タスクログ）。

| 故障 / Fault | どこから直すか / Fixed from | どう直すか / How | 境界 / Limit |
|---|---|---|---|
| chroot が起動しない、依存が壊れた / chroot will not start, broken deps | W → C | ログインし、起動ログを読み、依存を戻し、サービスを起こす / log in, read the boot log, restore deps, start services | Android のパーティションには触れない / never touch Android partitions |
| ゲートウェイが死んだ / gateway dead | W → C | プロセス、ポート、上流を見て、再起動する / check process, port, upstreams; restart | C に起動リストが要る / needs the boot list on C |
| 転送が死んでパネルに届かない / forwards dead, panel unreachable | どちらからでも / either side | キーパーを殺し、ロックを掃除し、再起動する。まず読み取り専用の確認から / kill keeper, clear lock, restart; read-only checks first | 生きたロックを消さない / do not delete a live lock |
| WSL が停止し、ノードが消えた / WSL suspended, node gone | C → W | 投入か SSH で起こす。ユニットを見る / wake by dispatch or SSH; check units | Windows 側のホストが協力すること / the Windows host must cooperate |
| ビルドの依存が壊れた / broken build deps | C → W | MCP かタスクチャネルで修復スクリプトを走らせる / run a repair script over MCP or the task channel | Windows 側のホストには触れない / never touch the Windows host |
| token の期限切れ、時計のずれ / expired token, clock drift | どちらからでも / either side | 時計を合わせ、交代し、両側のキーパーを再起動する / sync clocks, rotate, restart both keepers | 交代時刻を記録する / record the rotation time |

**修復の四つの規律：**

1. **まず読み取り専用の診断。** 三つのコマンドで何が悪いか分かるなら、再起動から始めないこと
2. **直すのは実行環境であって、相手のデータではない。** 依存を戻すのはよい。プロジェクトを消すのはよくない
3. **あらゆる修復は記録を残す**：誰が、どのファイルを、どの検証コマンドで、結果はどうだったか
4. **修復スクリプトも同じ暗号化された回線を通る。** 第三者の踏み台も、一時的に開けた公開ポートも使わない——**境界は火事のときに一番破りやすいから、あらかじめ固めておく必要があります**

**実際の方向感覚：** スマホが壊れればデスクトップが待機コンソールになり、デスクトップが壊れればスマホがなります。両方が同時に壊れるのはどちらか一方よりはるかに稀で、原因もまず重なりません——片方は Android の更新、もう片方は Windows のスリープです。**だからこそ、常駐二台は「常駐一台 + 管理下の端末の山」に勝ります。**

### 機器をまたぐツール呼び出し一回、端から端まで / One cross-machine tool call, end to end

```
あなた（スマホ）：「この画像の束をデスクトップの GPU で回して」
  ▼
C の agent：手元では不適と判断 → W のツールを選ぶ
  ▼
C ── tools/call(gpu_batch, {dir: "inbox/2026-12", out: "out/1203"}) ──▶ W:<mcp-port>
  ▼
W：token とパスを検証 → 自分のプロセスで GPU を回す → 成果物を書く
  ▼
W ── {count, out_dir, summary} を返す ──▶ C
  ▼
C ── GET /file?name=out/1203/summary.json ──▶ W        （分割ダウンロード）
  ▼
C：結果を記憶に書く → 「完了、重複は 37 組」
  ▼
W：プロセス終了、VRAM 返却（必要時に起動し、終われば解放）
```

**最後の一行に注意。** ツール呼び出しは常駐サービスではありません：GPU はこの呼び出しの間だけ保持され、終了時に解放されます。**能力は常駐するが、占有はしない。** この二つを混同すると、忘れられたプロセスが一つのデスクトップに居座り続けます。

### 一つの暗号化された網の、五つの使い方 / Five uses of one encrypted overlay

別に書き出しておく価値があります。この層は五つのことを同時に運ぶので、人は五つの別々の積み重ねだと思い込みます。**実際には一本の回線の五つの使い方です：**

| # | 使い方 / Use | プロトコルと形 / Protocol and shape | チャネル / Channel | 認証 / Auth | 典型例 / Typical case |
|---|---|---|---|---|---|
| 1 | **token の呼び出しとデータ転送** / token calls and data transfer | HTTP JSON と分割ダウンロード / HTTP JSON plus chunked download | タスクチャネル、ファイル端点 / task channel, file endpoint | `X-Dsh-Mesh-Token` | 投入、結果、GB 級の成果物 / dispatch, results, GB-scale artefacts |
| 2 | **ゲートウェイの相互接続** / gateway interlink | OpenAI 互換の `/v1` / OpenAI-compatible `/v1` | ゲートウェイのポート / gateway port | 呼び出し元ごとに一つの API キー / one API key per caller | デスクトップがスマホの枠を使い、スマホがデスクトップのローカルモデルを使う / desktop uses the phone's quota; phone uses the desktop's local model |
| 3 | **MCP の相互呼び出し** / MCP mutual calls | JSON-RPC `tools/list` · `tools/call` | MCP ポート / MCP port | 同じ token / the same token | GPU、ビルド、撮影、ビュー木 / GPU, builds, capture, view tree |
| 4 | **SSH の双方向** / SSH both ways | SSH と転送 / SSH and forwards | `:<ssh-port>` | 方向ごとに一つの鍵 / one key per direction | 障害調査、単発コマンド、コンソール転送 / troubleshooting, one-off commands, console forwarding |
| 5 | **相互修復** / mutual repair | 1 と 4 の混合 / a mix of 1 and 4 | SSH とタスクチャネル / SSH and the task channel | 鍵と token / keys plus token | 片側が落ちたら、もう片側が直す / one side down, the other fixes it |

#### 暗号化と穴あけはそれぞれ何を担うか / What encryption and traversal each cover

| 層 / Layer | 解くもの / Solves | 解かないもの / Does not solve |
|---|---|---|
| **オーバーレイ / overlay** | NAT 越え（穴あけ、通らなければ中継）、ノード間の回線暗号化、固定の仮想アドレス / NAT traversal (hole punching, relay on failure), link encryption between nodes, fixed virtual addresses | どのポートを誰が呼べるか——それはアプリケーション層 / who may call a port — that is the application layer |
| **アプリケーション / application** | token、鍵、送信元制限、トンネルインタフェースだけへの束縛 / tokens, keys, source restriction, binding the tunnel interface only | 回線レベルの傍受——それはネットワーク層 / link-level interception — that is the network layer |

**覚えておく価値のある二文：暗号化は認可ではなく、穴あけは公開ポートではありません。** オーバーレイが解くのは到達性、token と鍵が決めるのは権限、束縛が決めるのは露出です（トンネルインタフェースだけ——`0.0.0.0` は決して、公開側も決して）。

#### ポート転送ではだめな理由 / Why not port forwarding

| やり方 / Approach | 露出 / Exposure | 失敗の形 / Failure mode |
|---|---|---|
| 公開 IP + ポート転送 / public IP plus port forwarding | インターネット全体が試せます。スキャナは毎日試します / the whole internet can try; scanners try daily | 弱い資格情報が一つあれば侵害 / one weak credential is a breach |
| 第三者のトンネルサービス / third-party tunnel service | 通信が他人の機械を横切ります / traffic crosses someone else's box | 事業者が止める、絞る、遮断される / the vendor shuts down, throttles, or gets blocked |
| オーバーレイ + アプリ層認証 / overlay plus app-layer auth | 鍵を持つノードだけが届きます / only nodes with keys can reach | ノードが落ちて、再接続して、戻ります / a node drops, reconnects, resumes |

**三行目は「より安全なポート転送」ではなく、前提を入れ替えています：ネットワークの境界を信頼できると仮定しない、という前提です。** すべての接続が認証を通り、各サービスはあるべきものだけを待ち受け、網全体を一つの操作で切れます——どれもポート転送にはできません。

#### 一行で / In one line

**穴あけが道を見つけ、暗号化が道を見えなくし、token と鍵が門口の合言葉を確かめ、束縛が扉をどの壁に付けるかを決めます。** 四つの仕事、四つの持ち主。一つ欠ければ、この相互接続は成立しません。

### 切断・再起動・アドレスの漂流 / Disconnects, reboots, address drift

| 故障 / Fault | 症状 / Symptom | 復旧 / Recovery | 確認 / Verify |
|---|---|---|---|
| オーバーレイが落ちた / overlay down | 仮想アドレスに届かない / virtual address unreachable | キーパーが再接続、バックオフは 5 秒から 5 分 / keeper reconnects, backoff 5 s to 5 min | `ping <virtual-ip>`、続いてノード一覧 / `ping <virtual-ip>`, then the node list |
| トンネルが落ちた / tunnel down | 手元の転送ポートが死んでいる / local forward port dead | キーパーが再接続。鍵はそのまま / keeper reconnects; keys untouched | 手元の `curl` が向こうのページを返す / local `curl` returns the far page |
| ブリッジが終了した / bridge exited | `tools/call` が接続拒否 / `tools/call` gets connection refused | 監督者が再起動。flock が二重起動を防ぐ / supervisor restarts it; flock prevents doubles | ポートがトンネルアドレスに束縛され、`0.0.0.0` ではない / port bound to the tunnel address, not `0.0.0.0` |
| 向こう側が再起動した / far side reboots | しばらく全断 / total outage for a while | 起動リストがサービスを立ち上げ、呼び出し側は再試行 / boot list brings services up; callers retry | スレッドは無傷、古い結果も取り出せる / thread intact, old results fetchable |
| アドレスが漂流した / address drift | プロセスは動くが、違う場所に束縛 / process up, bound wrong | 起動時にインタフェースのアドレスを読み、取れなければループバック / read the interface address at start, fall back to loopback | `ss -lntp` に束縛先が出る / `ss -lntp` shows the bound address |

**起動順は問いません。** どちらが先でも構いません：先に起きた側は待ち、もう片方が起きれば届くようになります。**順序への非依存は固い要件です**——「こっちを先に起動して」が必要なものはインフラではありません。

### ポート対応表と自己点検 / Port map and self-check

```sh
# 1. オーバーレイ：ノードが居るか、アドレスが正しいか
easytier-cli node | grep -E '<c-name>|<w-name>'

# 2. 露出：MCP とタスクのポートがトンネルアドレスにだけ出ているか
ss -lntp | grep -E ':(<mcp-port>|<mesh-port>)'
#    期待: 10.<a>.<b>.<c>:<mcp-port> ... であり、0.0.0.0 や *:<mcp-port> ではない

# 3. 認証：token 無しは拒否されること
curl -s -o /dev/null -w '%{http_code}\n' http://10.<a>.<b>.<w>:<mcp-port>/tools/list
#    期待: 401

# 4. ツール一覧：token があれば列挙できること
curl -s -H "X-Dsh-Mesh-Token: <secret>" http://10.<a>.<b>.<w>:<mcp-port>/tools/list | head

# 5. 単一インスタンス：ロックを持つプロセスがちょうど一つ
ls -l /run/<bridge>.lock && ps -o pid,args -p "$(cat /run/<bridge>.lock)"
#    ロックファイルに pid が無い場合は、fuser か ss -lntp で持ち主を探す
```

**端点のパスは実装次第です**——上の `/tools/list` は一例で、実際に公開しているパスを使ってください。判定基準は「token 無しで 401、あれば 200」であって、パス名ではありません。

**チェックリストの値打ちは実行そのものではなく、次に壊れたときの証拠があることです。** この五行がすべての層を覆い、どこで落ちたかが故障箇所を教えてくれます。

### 境界と規律 / Boundaries and discipline

| 項目 / Item | 既定 / Default | 補足 / Note |
|---|---|---|
| 自分の機器だけ / own devices only | 固い / hard | この網に入るのはあなたのスマホ、デスクトップ、サーバーだけ / this mesh holds only your phone, desktop and server |
| 匿名の呼び出し / anonymous calls | なし / none | 両方のチャネルが一つの token を共有します。認証なしの切り替えはありません / both channels share one token; there is no no-auth switch |
| 書き込み系のツール / writable tools | 明示した名前だけ / explicit names | 読み取りと撮影は別のツール。書き込みは呼ぶ前に見えます / reads and captures are separate tools; a write is visible before it is called |
| 大きなペイロード / large payloads | ファイル端点 / file endpoint | 許可ディレクトリだけ、絶対パスなし、`..` なし / whitelisted directories only, no absolute paths, no `..` |
| 結果の重い操作 / consequential actions | 人に残す / left to the human | データの削除、システム設定の変更、本番サービスの操作には「まず止まって聞け」を指示に書く / deleting data, editing system config, touching production services must carry "stop and ask" in the instruction |

**三つの固い規則：** 能力は共有しますが、権限は共有しません。壊れたチャネルは黙って取り繕わず、大きな音で失敗します。そしてブリッジは公衆インターネットに触れず、`0.0.0.0` に束縛せず、認証なしでは動きません——例外も、「一時的に開ける」という抜け道もありません。

### 前後の節との関係 / How it fits

- **二節前（遠隔操作）**：人が機器に届く——網と SSH。本節はそれを双方向へ広げます。
- **前節（多設備 harness 協調）**：タスクがどう手渡されるか。本節は能力がどう直接呼ばれるかを足します。
- **本節**：チャネルごとの再接続、束縛、認証、失敗の意味論——「繋がる」を「当てになる」に変えます。
- **次節（ホスト共存）**：単機に戻り、これらが日常のスマホとどう共存するかを扱います。

網を一度組めば四つが手に入ります：**安定したアドレス、人のための後門、タスクチャネル、ツールブリッジ。** デモとインフラの違いは、まさに上の四つの列——束縛、認証、単一インスタンス、失敗の意味論です。

## ホストとの共存設計 / Host coexistence design

この二重構成の難所は「動かすこと」ではなく、「動かした後もホスト側を普通のスマホとして使えること」です。三つの工学的判断：

1. **データとモジュールディレクトリの分離 / Data decoupled from the module dir** — 実行時データはモジュールディレクトリの外に置く。独立してバックアップでき、複数インスタンスも可能で、更新でデータが消えない / Runtime data lives outside the module directory — independently backupable, multi-instance capable, survives upgrades
2. **認可面の収束 / Narrowed authorization surface** — root 認可は専用ブリッジ経由で行う。ホスト層に汎用 `su` バイナリを置かず、昇格のたびに監査可能 / Root authorization flows through a dedicated bridge; no generic `su` binary on the host, every elevation auditable
3. **サービス形態での自動起動 / Service-mode autostart** — ホスト側の構成要素は常駐システムサービスとして動作し、起動時に自動で立ち上がる。手動操作は不要 / Host-side components run as persistent system services, auto-started at boot, with zero manual user action

いずれも工学的に正当な理由（バックアップ可能・監査可能・再現可能）で成立しています。副作用として「環境のベースラインが全員共通の既定値ではなくなる」ため、既定のベースラインを基準に判定するアプリが誤判定しなくなり、日常アプリとワークステーションが**同じ一台で共存**します。決済、QR スキャン、Ghidra のビルドが互いに干渉しません。

**この三つの判断の本当の目的は「完成形」です**：終わった後は「妙なものを入れた試験機」ではなく、日常の主力機になります。払うべき決済は通り、読むべき QR は読み、走らせるべきビルドは走る — 同じ一台の上で同時に。これがこの構成の終点であり、弄ること自体が目的ではありません。

**What these three decisions are really for is the finished form**: afterwards it is no longer "a test phone with odd things installed" but an everyday primary device. That is the end state, not the tinkering.

手順は下記「組立手順の詳細」§4 を参照してください。

---

## 実測した消費電力 / Measured power profile

バッテリーインターフェースからの直接読み取り（8300 mAh、健全性 100%）：

| シナリオ / Scenario | 電流 / Current | 電力 / Power | 推定稼働 / Runtime est. |
|---|---|---|---|
| 深い待機（エージェント常駐・画面消灯）/ Deep idle (agent resident, screen off) | 250–650 µA | 1–3 mW | 数週間 / weeks |
| AI セッション中（編成 + ネットワーク往復）/ Active AI session (orchestration + network) | 約 400–600 mA | 1.5–2.5 W | 3–5 h |
| 単一コア全負荷（コンパイル／解析）/ Single-core full load (compile/analysis) | 約 900 mA | 約 4 W | — |
| Ghidra 重解析（マルチコア JVM）/ Ghidra heavy analysis (multi-core JVM) | — | 4–6 W | 約 1.5 h |

**要点 / Key takeaways:**

- **この構成の電力面の利点：待機中の常駐エージェントはミリワット級** — エージェントプロセスが生きていても何もしていなければ、端末は深い待機の下限に戻ります。普通のスマホより電気を食いません / The form factor's power advantage: a resident-but-idle agent costs milliwatts — the phone returns to deep-idle baseline, no more drain than a stock phone
- **重い処理のときだけ電力を使う** — Ghidra やコンパイルは 1.5 時間程度の一発勝負。これは「ワークステーション・モード」で、電源に繋いで終わらせ、終わったら抜く。常態ではありません / Heavy power only for heavy work: Ghidra/compile jobs last ~1.5 h bursts — workstation mode, plug in, finish, exit; not a persistent state
- 日常的な使い方（AI セッション + 待機の混合）なら丸一日持ちます。持続的な重解析には外部電源を勧めます / Mixed daily usage (AI sessions + idle) lasts a full day with ease; sustained heavy analysis wants external power

---

## コスト（正直に）/ The costs (honest)

- **共存調整を行う前は**、一部の金融系アプリが正常に起動しないことがあります。§4 の三つの判断はまさにこれを解決するためのもので、終われば通常どおり使えます。ただし結果は機種・OS バージョン・アプリのバージョンによって異なるため、**ご自身で検証してください**。未検証の端末で日常の主用をいきなり置き換えないでください / **Before coexistence tuning**, some finance apps may refuse to start. Once §4 is done they work normally — but results vary by model, OS version and app version. **Verify yourself.**
- 保守は自分の仕事です。カーネル互換性、依存関係の管理、メモリの回収、すべて / Maintenance is yours: kernel compatibility, dependency governance, memory reclamation
- 二台目の常駐インスタンスは、二つ目の更新経路・鍵セット・token ローテーションを意味します。マシン間リンクは故障面が増えるため、自己点検と記録は任意ではありません / A second resident instance means a second upgrade path, key set and token rotation; the cross-machine link adds failure surface, so self-checks and logs are not optional
- 前例がほとんどないため StackOverflow に答えはありません。すべて自分で切り分けます / Rarity means no StackOverflow answers — you debug everything yourself
- **文鎮化しうる端末です。** メイン機では試さず、予備機で復旧手順を一度自分で踏んでおいてください / **It is a device that can brick.** Keep it off your daily driver, and rehearse the recovery chain on the spare unit first

---

## 組立手順 / Build walkthrough

ゼロから一まで。手順はすべて公開技術で、難所は統合の規律にあります。

1. **ホスト側モジュール層 / Host-side module layer** — モジュールマネージャで二つ導入：chroot ライフサイクル管理と、本構成のホストブリッジ
   ![モジュールマネージャ（chroot 管理とブリッジ）](docs/screenshots/01-module-manager.jpg)
2. **chroot ライフサイクル / chroot lifecycle** — 起動／停止／バックアップを専用アプリで管理。マウントと名前空間のログがリアルタイムに出力され、起動時自動起動はチェック一つ
   ![Ubuntu chroot マネージャ](docs/screenshots/02-ubuntu-chroot-manager.jpg)
3. **共存の調整 / Host coexistence tuning** — 上記三項目（データパス分離・認可ブリッジ・サービス自動起動）を調整
4. **仮想ディスプレイでのテスト / Virtual display for testing** — 対象アプリを隔離された副画面で動かし、メイン画面を占有しない
   ![仮想ディスプレイ監視パネル付き Web UI](docs/screenshots/04-web-ui-virtual-display.jpg)
5. **ホストは日常スマホのまま / The host stays a daily phone** — ランチャー、常用アプリ、システム監視はそのまま。AI はステータスバーのカプセルとして常駐
   ![ステータスカプセル付きホスト画面](docs/screenshots/11-host-home-a.jpg)
6. **ブラウザ内ワークベンチ / Browser-based workbench** — スマホのブラウザでエージェントの Web コンソールを開く。指示・ファイル・セッションが一画面に
   ![Web UI 開始画面](docs/screenshots/03-web-ui-start.jpg)
7. **モデル接続 / Model onboarding** — 複数プロバイダ（ローカル集約ゲートウェイを含む）を設定、いつでも切り替え可能
   ![モデルプロバイダ設定](docs/screenshots/08-model-providers.jpg)
8. **セッション実行 / Sessions in flight** — コンテキスト統計、エージェント編成ビュー、コマンドパレット、プラグインマーケット、オンデマンドのツール読み込み
   ![コマンドパレット](docs/screenshots/10-command-palette.jpg)
   ![コンテキスト統計](docs/screenshots/05-context-stats.jpg)
   ![エージェント編成ビュー](docs/screenshots/06-agent-fleet.jpg)
   ![プラグインマーケット](docs/screenshots/07-plugin-market.jpg)
   ![オンデマンドツールボックス](docs/screenshots/09-lazy-toolbox.jpg)

---

## 完全な導入手順 / Full deployment walkthrough

これはゼロから一までの実行可能な手順です。最初のモジュールを入れてから最後の検証コマンドまで。各段階に確認コマンドを付けています——**前の段階が通るまで先に進まないでください。** 中途半端な状態で詰まるほうが、最初からやり直すより時間がかかります。

> **先に境界をはっきりさせます。** 以下は**おおよその流れ**であり、一字一句そのまま動かせるインストールスクリプトではありません。モジュール名、パッケージ名、ポート、パス、自動起動の方式は、いずれも本機での選択です——機種、OS のビルド、好みが変われば、すべて変わります。**この流れで同じ形は再現できますが、すべての判断を代行するものではありません。** どこが自分で決める部分かは、各節に「可変」として示します。
>
> **Read this first.** What follows is a **rough flow**, not a character-for-character install script.

### 順序が重要 / The order matters

```
第 0 段階    予備機 + 復旧経路の練習
第 0.5 段階  ネットワーク到達性の自測（不通ならミラー／オフライン）
第 1 段階    ホスト側モジュール：chroot コンテナ
第 2 段階    chroot 内：Node.js 22
第 3 段階    chroot 内：DSH 本体
第 4 段階    DSH プラグイン：ローカル認証省略 → 記憶
第 5 段階    ホスト側モジュール：AI Mobile Use（タイル + カプセル + 仮想ディスプレイ）
第 6 段階    自動起動：上記を起動時に繋ぐ
第 7 段階    共存の調整（後述 §4）
第 8 段階    受け入れチェックリスト
```

**なぜこの順序か**：第 1〜4 段階は chroot の中だけを触ります。失敗してもホストは無傷で、丸ごと消してやり直せます。第 5 段階からホスト側のサービスと入口に触れ始めるので、失敗は端末全体に及びます。**リスクを層に分け、簡単に取り消せるほうからやる。**

**Why this order**: steps 1–4 touch only the inside of the chroot — mistakes leave the host untouched. From step 5 you touch host-side services and entry points, where mistakes affect the whole device. **Layer the risk.**

---

### 前提 · ネットワークと依存の取得 / Prerequisite · network and dependency sources

**この節は第 1 段階より前に読んでください。** 導入では三種類のホストから取得します。到達性はネットワーク環境によって大きく違い、同じコマンドが一方では十秒、他方では数分のタイムアウトになります。入れる前に、取れるかどうかを確かめてください。

| 取るもの / What | 既定のアドレス / Default | 用途 / Used for |
|---|---|---|
| Node.js バイナリ | `nodejs.org/dist` | 第 2 段階 |
| DSH とプラグイン | `registry.npmjs.org` | 第 3〜4 段階 |
| モジュールと Releases | `github.com` | 第 1・5 段階 |

**まず自測する。推測しない。**

```sh
for u in https://nodejs.org/dist/ https://registry.npmjs.org/ https://github.com; do
  printf "%-32s " "$u"
  curl -s -o /dev/null -m 10 -w "%{http_code} %{time_total}s\n" "$u"
done
```

読み方：

- **`200` かつ 2 秒未満** — 直結で問題なし。既定のアドレスで進む
- **`200` だが 10 秒超** — 通るが遅い。ミラーに切り替えないと途中でタイムアウトしやすい
- **`000` かタイムアウト** — この環境では到達不可。その系統だけ切り替える
- **三つすべてが通る必要はない。** 落ちたものだけ差し替える

---

#### Node.js：ミラー / Node.js mirrors

公式が遅い、または届かない場合、同じ内容のミラーを使います。いずれも Node 公式の配布ファイルをそのまま複製している公開ミラーです。

| ミラー / Mirror | ベース URL / Base URL |
|---|---|
| Aliyun | `https://mirrors.aliyun.com/nodejs-release/` |
| Huawei Cloud | `https://mirrors.huaweicloud.com/nodejs/` |
| Tencent Cloud | `https://mirrors.cloud.tencent.com/nodejs-release/` |
| Tsinghua TUNA | `https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/` |
| npmmirror | `https://npmmirror.com/mirrors/node/` |

使い方：公式 URL の接頭辞をまるごとミラーのベースに置き換え、パスとファイル名はそのまま保ちます。

**`curl` には `-L` が必須です。** 一部のミラー（npmmirror など）は実体へ 302 を返します。`-L` を付けないと数百バイトの転送ページだけを掴み、後で展開時に「有効な xz ファイルではない」で落ちます——このエラーは真の原因を指しません。

```sh
curl -fL -o node.tar.xz "https://<ミラー基址>/v22.19.0/node-v22.19.0-linux-arm64.tar.xz"
```

**ミラー間の速度差は数倍に及びます。** 一覧の先頭をそのまま使わず、同じ時刻に測って一番速いものを選んでください。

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

先頭 100 KB だけ取得するので（`--range`）、数秒で結果が出て通信量も無駄になりません。`--range` での期待ステータスは **`206`**（部分内容）で、`200` ではありません。`206` かつ短時間なら良いミラーです。

執筆時点の参考値：四つのミラーはいずれも最初の 100 KB を 0.2〜0.5 秒で返し、30 MB の全体は 6〜11 秒かかりました——**初回パケットが速い＝全体が速い、ではありません**。両方の数字を見てください。

```sh
# 公式 / official
https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
# ミラー（清華の例）/ mirror (TUNA example)
https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
```

**ダウンロード後は必ず検証してください。** ミラーは遅れることも誤同期することもあります。ハッシュが最も安い確認手段です。

```sh
curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/SHASUMS256.txt -o SHASUMS256.txt
grep "linux-arm64.tar.xz" SHASUMS256.txt
sha256sum node-v22.19.0-linux-arm64.tar.xz
```

二つのハッシュは**一文字違わず一致**する必要があります。違えば再取得、それでも違えばミラーを変えてください。不確かなバイナリのまま先に進まないこと。

---

#### npm：レジストリの切り替え / npm: switching registry

`npm i -g @deepseek-ai/dsh` は既定で `registry.npmjs.org` を使います。遅い、または届かない場合は、応答の速い公開レジストリに向けます。

```sh
# 一時的（このコマンドのみ）/ one-off
npm i -g @deepseek-ai/dsh --registry=https://registry.npmmirror.com

# または全体設定 / or global
npm config set registry https://registry.npmmirror.com
```

現在値の確認 / check:

```sh
npm config get registry
```

**導入後は公式に戻すことを勧めます。** 戻さないと以後の npm 操作がすべてミラー経由になり、上流より版が遅れることがあります。

```sh
npm config set registry https://registry.npmjs.org
```

**ミラー運用は `npx` と `dsh plugin add` にも及ぼしてください。** でないと「パッケージは入ったがプラグインが取れない」半端な状態になります。

```sh
export npm_config_registry=https://registry.npmmirror.com
dsh plugin add dsh-mnemon
unset npm_config_registry
```

---

#### GitHub：モジュールの取得 / GitHub module downloads

モジュールの zip は Releases にあります。速度は環境差が大きく、典型的な症状は**ページは開くのにファイルが数十 KB/s でしか進まない**というものです。

試す順序：

1. **時間を変える** — 同じファイルでも時間帯で大きく変わります
2. **Releases の直リンクを使う**（Web のボタン経由ではなく）
3. **到達可能な環境で取得し、端末へ移す** — 次節
4. それでも駄目なら経路側の問題です。**オフラインで入れ切ってしまい**、ここで止まらないこと

---

#### オフライン導入 / Offline deployment

最も確実な方法で、**スマホ側のネットワークに一切依存しない唯一の方法**です。スマホに外網がない、通信量が限られる、繰り返しタイムアウトする——そういう場合に使います。

考え方：ネットのある機械で三つとも揃え、まとめて端末へ送ります。

**到達可能な機械で / On a connected machine:**

```sh
mkdir ai-host-offline && cd ai-host-offline

# 1) Node.js バイナリ + チェックサム
curl -fLO https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
curl -fLO https://nodejs.org/dist/v22.19.0/SHASUMS256.txt
sha256sum -c --ignore-missing SHASUMS256.txt

# 2) DSH を tgz に（端末側で依存解決をさせない）
npm pack @deepseek-ai/dsh
```

**端末へ送る / push to the phone:**

```sh
adb push ai-host-offline /data/local/tmp/
```

またはファイルマネージャで `/sdcard/Download/` に置き、chroot 内から触ります——本機の chroot は `/sdcard` を内部に bind しているので双方から見えます。

**端末で導入 / install on the phone:**

```sh
mkdir -p /opt && tar -xJf /data/local/tmp/ai-host-offline/node-v22.19.0-linux-arm64.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm

npm i -g --offline /data/local/tmp/ai-host-offline/deepseek-ai-dsh-*.tgz
```

**オフライン方式の注意点は二つ：**

- `npm pack` の tgz は**そのパッケージ単体**で、依存ツリーは含みません。依存も併せて pack するか、`node_modules` ごと持ってきてください
- オフラインで入るのは**固めたその日の版**です。更新するには同じ手順をやり直す必要があります。オンラインが使えるならそちらのほうが楽な理由がこれです

---

#### 他に詰まりやすい点 / Other things that stall

**時刻のずれは HTTPS を即座に壊します。** 証明書検証はシステム時刻に依存し、起動直後の chroot はずれていることがあります。症状は「https が理由もなく全部失敗する」。

```sh
date -u                          # 現在の UTC を確認
```

**容量は倍率で見積もる。** rootfs 展開 + Node + npm キャッシュ + DSH 依存で、ダウンロード容量をはるかに超えます。

```sh
df -h /data /opt
```

**最低 2 GB** は空けてください。容量不足の典型症状は「展開の途中で失敗」で、しかもメッセージがディスクを指しません。

**コンパイル的な作業は給電して行う。** 依存導入・大規模展開・初回索引は電力を食い続け、途中で落ちると半端なディレクトリが残ります。

**SELinux とマウント権限**：chroot 内の `/sdcard` バインドは想定外の権限になりがちで、「ファイルはあるのに読めない」形で現れます。

```sh
ls -ld /sdcard /data/local/tmp
id
```

迷ったら一時ファイルは `/sdcard` ではなく `/data/local/tmp`（ホスト側も書けて chroot からも届く）に置いてください。

**npm キャッシュは静かに数 GB 食べます。** 容量が厳しいときは消してよいですが、**導入の途中では絶対に消さないこと**。

```sh
npm cache clean --force          # すべて導入し終えてから
du -sh ~/.npm
```

---

#### 三行まとめ / Three-line summary

1. **まず到達性を自測**し、落ちた系統だけ差し替える（全体を切り替えない）
2. **ミラーを使ったら必ずハッシュ検証**。便利さと引き換えに不確かなバイナリを持ち込まない
3. **入らないならオフラインに切り替える**。取得と導入を分けたほうが、タイムアウトと格闘するより速い

### 第 1 段階 · chroot コンテナモジュール / Step 1 · the chroot container module

**何を使うか**：ARM64 Android 向けの Magisk/KernelSU モジュール形式の Ubuntu chroot 展開ツール。本機では [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android)（モジュール id `auto_ubuntu`、Ubuntu 26.04 の ARM64 rootfs 同梱）を使っています。

**What**: a Magisk/KernelSU module that unpacks and boots a full Ubuntu chroot on ARM64 Android. This device uses [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android).

> 注意：このリポジトリは**ライセンスを明示していません**（GitHub 上は no license）。ライセンス未明示は既定で全権利留保を意味し、厳密には個人利用に限られます。再配布する前に作者に確認してください。
>
> Note: this repository **declares no license**. No license means all rights reserved by default — fine for personal use, but contact the author before redistributing.

**導入**：

1. リポジトリの Releases からモジュール zip を取得（または `git clone` してディレクトリを zip 化）。
2. モジュールマネージャで「ローカルからインストール」を選び、zip を指定。
3. **再起動しないでください。** インストールスクリプトがやることは一つだけ、rootfs をモジュール内に書かれたパスへ展開するだけです。
4. ターミナルで `su` を取って起動コマンド（本モジュールでは `Ubuntu`）を実行。最初は `Login:` と出るので `root` でログイン。

```sh
su
Ubuntu
# Login: root
```

**検証**：

```sh
mount | grep -c "chroot\|Ubuntu"
cat /proc/mounts | grep -E "(dev|proc|sys).*(Ubuntu|chroot)"
```

chroot ディレクトリに `/dev`、`/proc`、`/sys` が bind されていれば起動しています。無ければ起動していません。

**この段階の落とし穴**

このモジュールの起動スクリプトは rootfs のパスを**内部にハードコード**しています（`/data/Ubuntu`）。モジュールディレクトリの `PATH` ファイルはインストール時にしか読まれません。つまり：

- 場所を変えたいなら、`PATH` ファイルではなく起動スクリプト側の変数を直す（あるいは §4.1 に従って移行／リンク）
- 変更前に `grep -rn` で**すべての**ハードコード箇所を洗い出す

```sh
# 触る前に、パスを書いているファイルを全部見る
grep -rn "/data/Ubuntu" /data/adb/modules/*/system/bin/ /data/adb/service.d/ 2>/dev/null
```

**まず動かしてから移行する。** 最初の導入でパス変更を同時にやらないでください。「起動しない」と「パスを変えた」が同時に存在すると、切り分けが地獄になります。

**Get it running before you relocate it.** Never change the path during the first deployment.

---

### 第 2 段階 · chroot 内に Node.js / Step 2 · Node.js inside the chroot

DSH は Node.js 22 を要求します。chroot 内のディストリの Node はたいてい古すぎます。`apt install nodejs` でバージョンを賭けないでください。

```sh
# chroot 内で
uname -m                       # aarch64 であること
apt update && apt install -y curl xz-utils
curl -fsSL https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz -o /tmp/node.tar.xz
mkdir -p /opt && tar -xJf /tmp/node.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm
```

**検証**：

```sh
node -v     # v22.x と出ること
npm -v
```

**glibc が古い場合**

Node 22 の公式バイナリは比較的新しい glibc を要求します。`node -v` が `GLIBC_2.xx not found` で落ちる場合：

```sh
ldd --version | head -1        # 現在の glibc を確認
```

要求より低い場合は二択です。glibc 互換の Node ビルドを使うか、chroot 内のディストリを新しくする（本機は Ubuntu 26.04 で、glibc は十分新しい）。**第三者製の適当なビルドで取り繕わないでください**——バージョン不一致は、入れないより切り分けが難しくなります。

---

### 第 3 段階 · DSH の導入 / Step 3 · deploy DSH

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

三つの引数はすべて必須です：

- `--profile web` — Web UI 用のプラグイン一式を読み込む
- `--port 3080` — 固定ポート。タイル・カプセル・ウォッチドッグはすべて 3080 を探す
- `--no-open` — スマホの chroot には起動できる既定ブラウザがありません。**付けないと、ブラウザを開こうとする段階で止まり、プロセスは生きているのに待ち受けを始めません**

**まず手動で走らせる。** 手動なら出力が全部見えて、どこで失敗したか一目で分かります。サービスに任せるのは第 6 段階で。

**Run it by hand first.** Manual runs print everything.

**検証**（別の chroot ターミナルで）：

```sh
ss -ltnp | grep 3080
# 期待: LISTEN 127.0.0.1:3080  users:(("node",...))
```

繋がったら次へ：

```sh
curl -sI http://127.0.0.1:3080 | head -1
```

**既定の `127.0.0.1` のみ、これは正しいのでそのままにしてください。** 「外からも繋ぎたい」で `--host 0.0.0.0` にはしないでください——端末の AI 制御を LAN に置くことになり、同じサブネットの誰でもエージェントを操作できます。

**Leave it on `127.0.0.1`.** Do not add `--host 0.0.0.0` to "reach it from elsewhere".

---

### 第 4 段階 · 二つのプラグイン / Step 4 · two plugins

Web コンソールでプラグインマーケットを開き、順に導入します：

**① ローカル認証省略 / local no-auth**

```sh
dsh plugin add github:zhj9709/dsh-local-no-auth
```

効果：`127.0.0.1` に束縛している間、コンソールに入るたびのログイン往復を省きます。

**安全前提はただ一つ：ループバックでのみ待ち受けること。** 公衆または LAN への束縛に変えた日には、真っ先にこれを外してください。そうしないと 3080 は誰に対しても無認証になります。

**Its one and only precondition: loopback only.** The day you bind anything else, remove it first.

**② 記憶 / memory**

```sh
dsh plugin add dsh-mnemon
```

効果：三層記憶——毎ターン注入される実行時層（約 10 KB 上限）、必要時検索の文書層、意味検索の長期層。

**導入後に DSH を再起動**してください。両方とも読み直しが必要です。

**二つの確認**：

```sh
dsh plugin list | grep -E "no-auth|mnemon"
```

二つ目はコマンドでは確認できません。**新しいセッションを開き、先週決めたことを尋ねてください。** 答えられれば記憶層は動いています。

**二つ目のほうが圧倒的に重要です。** 認証省略は十秒の節約にすぎません。記憶層は「このエージェントに連続性があるか」を決めます。記憶のないエージェントは毎回ゼロから始まり、永遠に賢いチャット欄のままです。だから「どのモデルを選ぶか」より前に来ます。

**The second matters far more than the first.** No-auth saves ten seconds; memory decides whether the agent has continuity at all.

---

### 第 5 段階 · AI Mobile Use モジュール / Step 5 · the AI Mobile Use module

**何を使うか**：`agent_mobile_use_0.8.6_fluidcloud`（パッケージ名 `com.agent.mobileuse`）。上流は [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android)（MIT）。

**What**: module `agent_mobile_use_0.8.6_fluidcloud` (package `com.agent.mobileuse`), upstream [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android) (MIT).

三つのことをやります。一つ欠けると構成が不完全になります：

| 能力 / Capability | 構成要素 / Component | 見えるもの / What you see |
|---|---|---|
| タイル入口 / tile entry | クイック設定タイル | コントロールセンターからワンタップでコンソール |
| 状態カプセル / status capsule | `GlowService` + カプセル描画 | ステータスバー常駐、タップでページ送りカード |
| 仮想ディスプレイ / virtual display | `vd_server` | エージェントは副画面で操作、メイン画面は占有しない |

**導入**：

1. モジュールマネージャで「ローカルからインストール」。
2. **導入直後に再起動しない。** まず手動で一度サービスを起動し、動くことを確認：

```sh
su -c 'am start-service com.agent.mobileuse/.GlowService' 2>&1 | head -3
```

3. サービスが running になってから、設定でタイルを追加。

**落とし穴：導入直後の再起動は、初回初期化が終わっていない可能性を踏みます。** 順序は「導入 → 手動で一度起動 → 検証 → 再起動」。**「導入 → 再起動 → 祈る」ではありません。**

**The trap: rebooting right after install can hit an unfinished first-run init.**

**検証**：

```sh
dumpsys activity services com.agent.mobileuse | grep -c "ServiceRecord"
```

0 より大きければサービス登録成功。

---

### 第 6 段階 · 起動時の自動化 / Step 6 · wire it into boot

ここまでで三つとも手動で動きます。しかし**一度再起動すれば全部消えます**。この段階で繋ぎます。

**ホスト側に書く。chroot の中に書かない。** 理由：chroot 内のデーモンはマウント名前空間と一緒に死に、`/dev` も持っていきます（§5 参照）。

**It goes on the host side, never inside the chroot.** A daemon inside the chroot dies with the mount namespace and takes `/dev` with it.

```sh
# /data/adb/service.d/start-ai-host.sh
#!/system/bin/sh

ROOTFS="/data/Ubuntu"          # 第 1 段階の実際のパスに合わせる
DSH_PORT=3080

log() { echo "[$(date '+%F %T')] $*" >> /data/local/tmp/ai-host.log; }

# chroot が本当にマウントされるまで待つ — sleep で賭けない
i=0
while [ $i -lt 60 ]; do
  [ -d "$ROOTFS/usr/bin" ] && grep -q "$ROOTFS/proc" /proc/mounts && break
  i=$((i+1)); sleep 2
done

# 冪等：すでに dsh が動いていれば二つ目を起動しない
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

**三つの必須要件**（§5 で詳述。このスクリプトは頻繁に壊されるので再掲）：

1. **冪等** — 生存確認してから起動。そうしないと dsh が二つ 3080 を奪い合う
2. **自分で待つ** — 起動直後は chroot が未マウント。`sleep 5` は賭け
3. **自分でログを書き、ローテーションする** — 無人で一か月動かせばパーティションが埋まる

**検証（この段階は再起動が必要）**：

```sh
reboot
# 一分後に再接続して：
ss -ltnp | grep 3080
cat /data/local/tmp/ai-host.log
```

ログに `dsh started` があり、ポートが待ち受けていれば自動起動は通っています。

**重要な落とし穴：`service.d` が実行するのはトップレベルの `*.sh` だけ。** サブディレクトリのスクリプトは決して実行されません。整ったサブディレクトリは、整ったまま一度も起動しない構成です。

**Critical: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run.**

---

### 第 7〜8 段階 / Steps 7–8

共存の調整は §4、受け入れチェックリストは §6。両方終わって初めて、日常機として使える状態になります。

---

### 一括チェック / One-shot check

全部入れたら、これを実行して全体が繋がっているか見ます：

```sh
echo "=== chroot ==="        ; grep -c "$ROOTFS" /proc/mounts
echo "=== node ==="          ; nsenter -t 1 -m -- chroot "$ROOTFS" /usr/local/bin/node -v 2>/dev/null
echo "=== dsh 待受 ==="       ; ss -ltnp 2>/dev/null | grep 3080
echo "=== dsh プロセス ==="   ; ps -A 2>/dev/null | grep -c "[d]sh --profile"
echo "=== mobileuse ==="     ; dumpsys activity services com.agent.mobileuse 2>/dev/null | grep -c ServiceRecord
echo "=== 自動起動 ==="       ; ls -l /data/adb/service.d/*.sh 2>/dev/null
```

六行すべてに妥当な出力があれば、チェーンは繋がっています。空の行があれば、その段階に戻ってください。

---
## 組立手順の詳細 / Build notes

上の八手順は骨組みです。ここからは、各段階で実際に人が詰まる場所を書きます。**始める前に第 0 節を読んでください。**

> **上は手順書、この節はその理由です。** どこで詰まるか、なぜその取捨選択なのか。
>
> **The walkthrough above is the manual; this section is the reasoning.**

### 0. 予備機で組み立て、安定したらそれが日常機になる / Build on a spare — then it becomes the daily phone

まず目的をはっきりさせます：**正しく仕上げれば、最終的には安定し、安全で、メイン機として使える日常端末になります。** 決済、QR スキャン、銀行、連絡先、チャット、すべて携帯しているその一台の上で動きます。本稿の OnePlus Ace 6T は、§4 の調整と受け入れチェックリストをすべて終えた後、それまでの主力機を置き換えました。今はこれが唯一のスマホです。

ただし**構築段階**と**運用段階**は別物です。区別してください：

- **構築段階**：root 化、モジュール導入、マウント改変、ウォッチドッグ — これは文鎮化しうる端末での実験です。誤操作一回で、失うのは連絡先とチャット履歴。だから構築は予備機で行い、メイン機には一切触れません。
- **運用段階**：§4 の三つの共存判断を終え、受け入れチェックリストをすべて通したら、端末は「日常の主力」状態に戻ります。ポケットに入れるのはこの段階です。

**本稿の端末**：OnePlus Ace 6T。構築と調整の間は予備機として、完成後は日常機として使っています。

**The device documented here**: a OnePlus Ace 6T, used as the spare during build and tuning, then used as a daily phone afterwards.

**Use a spare phone.** The device documented here is a OnePlus Ace 6T kept exclusively as the test unit. The daily driver was never touched.

具体的には：

- 予備機で、書き換え・fastboot・復旧までの全経路を一度自分で通しておく。自分で復旧できない端末は予備機ではなく、手間が増えただけのメイン機です
- 失えないものは置かない。メインアカウントを載せない、唯一の二段階認証端末にしない
- 復旧手順を紙に書いておく（復旧パッケージ、fastboot コマンド、必要なキー操作）。真っ黒な画面を前にして検索する気にはなれません

- Walk the whole recovery chain on the spare phone once — flashing, fastboot, unbrick. A phone you can un-brick yourself is a spare phone; anything less is your daily driver with extra steps.
- Never put anything you cannot lose on it: no primary account, not the sole second-factor device.
- Write the recovery steps down before you start (unbrick package, fastboot commands, key combos). You will not be in the mood to search for them while staring at a black screen.

**本稿の端末 / The device documented here**

| 項目 / Item | 値 / Value |
|---|---|
| 機種 / Model | **OnePlus Ace 6T**（一加 Ace 6T） |
| 位置づけ / Role | **予備機・専用試験機**。日常の通信も決済も載せない / **spare unit, dedicated test device** — no daily comms, no payment apps |
| OS | ColorOS（OPPO 系 / OPPO family） |
| root | KernelSU 系（SukiSU ブランチ）、カーネルレベル / KernelSU family (SukiSU branch), kernel level |

**他メーカーは自分で応用してください / Other brands: adapt, don't copy**

本稿の実装は OPPO 系の三つの仕組みに依存しています。他社機では三つとも変わります。

| 能力 / Capability | OPPO 系（本稿） | 他社 / Other brands |
|---|---|---|
| ステータスカプセル / status capsule | Fluid Cloud（流体雲） | Xiaomi/Redmi＝フォーカス通知、vivo/iQOO＝アトム通知、Huawei/Honor＝ライブウィンドウ、Samsung＝Now Bar。**API は各社ばらばらで共通層はありません** / Different APIs, no common layer |
| モジュールマネージャ / module manager | KernelSU 系（SukiSU / ReSukiSU / APatch 互換） | Magisk 系はコマンドが同じでもパスと SELinux ポリシーが異なります。`service.d` を無効化するカスタム ROM もあります / Magisk uses the same commands but different paths and SELinux policy; some custom ROMs disable `service.d` |
| 自動起動のタイミング / autostart timing | カーネルの `service.d` が早期に実行 | 一部機種はベンダーサービスの上書き順が追加されており、実行点を実機で確認する必要があります / some devices add vendor service override ordering — verify on hardware |

**応用の進め方 / How to adapt**

汎用の解説を探さないでください。存在しません。次の順に実機で確かめます。

1. **そもそも root 化できるか** — カーネルソースが公開されているか、既存の GKI や第三者のカーネルビルドがあるか。なければ始めません / **Can it be rooted at all?** Is the model's kernel source available, is there an existing GKI or third-party kernel build. If not, stop.
2. **カプセルを引き継げるか** — カプセル通知の構造を一度観察し、第三者アプリが登録できるか試す。無理なら「タイル + Web コンソール」に退避。入口が一つ減るだけで、本体は損なわれません / **Can the capsule be taken over?** Inspect one capsule notification and test whether a third-party app can register one. If not, drop to tile + web console — you lose one entry point, not the system.
3. **自動起動が効くか** — `service.d` が効かなければ `init.d` 相当に切り替えるか、フォアグラウンドサービスアプリで代替（代償はバッテリーと常駐維持の難度）/ **Does autostart work?** If `service.d` does nothing, move to an `init.d` equivalent, or fall back to a foreground service app (at the cost of battery life and keep-alive complexity).

**「本稿と同じにする」ために端末を無理に弄らないでください。** タイルでコンソールが開く、ブラウザで 3080 に届く、閉じて開いた新しいセッションが先週の決定を覚えている — この三つが成立すれば、構成は成立しています。カプセルの名前が Fluid Cloud かどうか、APK の名前が何かは、本質に影響しません。

**Do not contort the device to match this document.** Tile opens the console, browser reaches 3080, a new session remembers last week's decisions — those three working is the form factor. Whether the capsule is called Fluid Cloud, and what the APK is named, does not affect the core.

### 1. ホスト側の二つのモジュール / Two host-side modules

この層には二つの構成要素が必要で、責務は重なりません。

| 構成要素 / Component | 上流 / Upstream | 役割 / Role |
|---|---|---|
| **Ubuntu Chroot** v4.x | モジュールマネージャ内で導入 / module manager | 完全な ARM64 Linux ユーザーランド、起動/停止/バックアップ/起動時自動起動 / full ARM64 Linux userspace; start/stop/backup/boot autostart |
| **AI Mobile Use**（`agent_mobile_use_0.8.6_fluidcloud`） | `guzhou079-arch/deepseek-harness-android`（vd_server・GlowService・ToolMain を含む） | Web コンソールのサービス化 + タイル入口 + ステータスカプセル + 仮想ディスプレイ / console-as-a-service, tile entry, status capsule, virtual display |

パッケージ名は `com.agent.mobileuse`、モジュールファイルは `agent_mobile_use_0.8.6_fluidcloud` です。マネージャに表示されるディレクトリ名はパッケージした人によって変わります — 本機では `harness_fluid_cloud_unified` に改名されており、ウォッチドッグスクリプトの `MODDIR` も合わせないとテンプレート復元が黙って失敗します。

三つの入口 / Three entry points:

- **クイック設定タイル / Quick-setting tile** — コントロールセンターからワンタップでコンソールを開く / one tap in the control centre opens the console
- **ステータスバーのカプセル / Status-bar capsule** — サービスの状態を常時表示し、タップで開く。エージェント作業中はページ送りできる返信カードが浮かぶ / persistent service state, tap to open; a paged reply card surfaces while the agent works
- **仮想ディスプレイ / Virtual display** — エージェントは隔離された副画面で対象アプリを操作し、メイン画面は占有しない / the agent drives target apps on an isolated secondary display; your main screen stays yours

**二つは必ず一緒に入れ、一緒に起動時自動起動させてください。** chroot がユーザーランドを、シェルが入口と起動順序を持ちます。片方だけでは壊れています。

**They ship together.** chroot owns the userspace; the shell owns entry points and launch ordering. Either one alone is broken.

本機では上流に改変を加えています。`com.agent.mobileuse` はここで**対話基盤**を担います：ウォッチドッグ、su ブリッジ、Web ウィンドウ、カプセル、仮想ディスクはすべてここの管轄で、たまに画面を奪うのは設計上の動作でバグではありません。ただし裏を返せば、**エージェントが adb やアクセシビリティでメイン画面を奪ってはいけません。** 前者はホスト構成要素自身の動作、後者はエージェントの越権です。

### 2. chroot 内への DSH 導入 / Installing DSH inside the chroot

chroot が上がったら、内部に Node.js 22 を入れてから：

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

`--no-open` は必須です。スマホの chroot 内には起動できる既定のブラウザがありません。付けないと起動が「ブラウザを開こうとする」段階で止まります。

コンソールは `127.0.0.1` のみで待ち受けます。スマホ自身のブラウザで `http://127.0.0.1:3080` を開くか、タイル／カプセルから直接入ります。

### 3. 先に入れる二つのプラグイン / Two plugins to install first

| プラグイン / Plugin | 目的 / Purpose |
|---|---|
| **dsh-local-no-auth** | ループバックでのみ再ログインを省略する / skip repeated login on loopback only |
| **dsh-mnemon** | 三層記憶：実行時注入 → 文書 → 長期ストア / three-tier memory: runtime injection → documents → long-term store |

**dsh-local-no-auth は `127.0.0.1` で待ち受けている間だけ意味があります。** 公衆バインドを有効にした日には、まずこれを無効にしてください。そうしないと同一サブネットの誰でもあなたのエージェントを操作できます。

**dsh-local-no-auth only makes sense while bound to `127.0.0.1`.** The day you enable public binding, disable it first — otherwise anyone on the subnet can drive your agent.

二つ目は、どのモデルを選ぶかよりはるかに重要です。今日開いたセッションが先週の決定を覚えているかどうかを決めるのはこれです。この構成で最も見落とされ、実際の体験を最も左右する層です。

導入後に `dsh --profile web` を再起動してください。生存確認の方法：新しいセッションのシステムプロンプトに実行時記憶のスナップショット節が出るはずです。出なければ読み込まれていません。

### 4. 共存のための調整 / Coexistence tuning

これはこの構成で最初にぶつかる壁です。

純正の Ubuntu Chroot モジュールは「クリーンインストール」向けに設計されています：固定された一つのパス、汎用的なマウント一式、標準的な認可経路。単機の実験なら問題ありません。スマホを**実用のワークステーション**にした瞬間、二つの衝突が現れます。

- **モジュール更新とデータ所有権の衝突** — データがモジュールディレクトリの中にあり、更新で上書きされる。バックアップも切り出せない / **Module upgrades vs. data ownership** — data sits inside the module directory and gets overwritten on upgrade; backups cannot be separated out
- **整合性ベースラインを持つ市販アプリ** — 多くのアプリは「既知のパス／既知のマウント署名／既知の認可生成物」を環境ベースラインとみなし、一致しなければ起動を拒否します / **Commodity apps with integrity baselines** — many apps treat "known path / known mount signature / known authorization artifact" as the environment baseline, and refuse to start when the baseline does not match

もう半分は「アプリが意地悪をしている」のではなく、アプリは自分たちのベースラインで判定しているだけです。変えられるのは自分側だけです。

#### 4.1 データをモジュールディレクトリから分離する / Decouple data from the module directory

**理由**：モジュールディレクトリは「コード」、`rootfs` は「データ」です。両方をまとめると、更新でデータが消え、バックアップはモジュール全体のコピーになり、複数インスタンスは不可能になります。

**The reason**: the module directory is code; `rootfs` is data. Bundling them means upgrades destroy data, backups require whole-module copies, and multiple instances become impossible.

```sh
# 1) サービスを止める（chroot を先に、次にウォッチドッグ。逆だと chroot を起動し直される）
<module-manager> stop

# 2) rootfs を移行（所有権とパーミッションを保持）
mkdir -p /data/ws
mv /data/adb/ubuntu-chroot/rootfs /data/ws/rootfs

# 3) パスのハードコードをすべて書き換える — ここが最も漏れる
grep -rn "ubuntu-chroot/rootfs" /data/adb/service.d /data/adb/modules

# 4) 起動して、マウントポイントが新しいパスを指しているか確認
<module-manager> start
mount | grep /data/ws/rootfs
```

**最も漏れるのは 3 番目です。** パスはモジュール自身の `chroot.sh` だけにあるのではなく、ウォッチドッグ、自動起動スクリプト、バックアップスクリプトがそれぞれハードコードしています。移す前に `grep -rn` で全体を洗ってください。一つ漏らすと「サービスは上がるが機能の半分が死んでいる」状態になります。

**Step 3 is the one people skip.** The path is not only in the module's own `chroot.sh` — watchdogs, autostart scripts and backup scripts each hardcode their own copy. `grep -rn` the whole thing before moving. Miss one and the service comes up with half its features dead.

**副産物として**：移行後、実行時データは「全員が入れる既定の場所」ではなくなります。これは追加の手段ではなく、パス分離の自然な結果です。どうせ保守性のために動かすのだから、ベースラインの不一致もついでに起きなくなる、というだけです。

**A side effect, not a technique**: after the move, runtime data no longer sits at the one location everyone installs to. You were moving it anyway for maintainability; the baseline mismatch simply stops happening as a consequence.

**ロールバック**：`mv` で戻し、パスを戻し、再起動。ステートレスで、いつでも可逆です。

**Rollback**: `mv` it back, restore the paths, restart. Stateless, reversible at any point.

#### 4.2 認可面を狭める / Narrow the authorization surface

**理由**：ホスト層に汎用の `su` バイナリを置くことは、端末上のあらゆるプロセスに監査されない root 入口を開くことです。そのバイナリを見つけたアプリはどれでも昇格でき、後から誰がやったかも追えません。専用ブリッジに置き換えれば、認可面は一本の経路に収まり、ログが残り、呼び出し元を特定でき、いつでも切れます。最小権限の原則そのものです。

**The reason**: a generic `su` binary on the host is an unaudited root entry point for every process on the device — any app that finds it can elevate, and you cannot reconstruct who did. Replace it with a dedicated bridge and the authorization surface collapses to one channel: loggable, attributable, switchable. This is ordinary least-privilege.

| 要点 / Point | やり方 / How |
|---|---|
| 単一入口 / single entry | ブリッジだけが昇格できる。PATH に汎用 `su` は存在しない / only the bridge elevates; no generic `su` on PATH |
| 呼び出し元の信頼 / caller trust | パッケージ名と署名で呼び出し元を検証する / the bridge validates callers by package name and signature |
| 全量監査 / full audit | 昇格ごとに時刻・呼び出し元・コマンド・結果を記録 / timestamp, caller, command and result per elevation |
| キルスイッチ / kill switch | 一つのスイッチですべての昇格を切れる。アンインストール不要 / one switch cuts all elevation, no uninstall needed |
| 最小能力 / least capability | 必要な動作（コマンド実行、ファイル読み書き）だけを公開し、完全なシェルは公開しない / expose only the actions you need, never a full shell |

実装上は通常こうなります：常駐サービスが root を保持し、ローカルソケットまたは `127.0.0.1` のみで待ち受け、クライアントは `su -c` の代わりにそれを呼びます。ブリッジ自体は §4.3 と同じ方法で常駐させます。

**注意**：ブリッジの許可リストはセキュリティ境界であり、利便性の設定ではありません。「どの呼び出し元でも通す」に開くと、たった今狭めた認可面をそのまま返上することになります。

**Note**: the bridge's allowlist is a security boundary, not a convenience setting. Opening it to "any caller" hands back the entire surface you just narrowed.

#### 4.3 サービス形態での自動起動 / Service-mode autostart

**理由**：手動タップ、フォアグラウンドでの常駐維持、「N 分ごとに再起動」はどれも自動起動ではありません。一度再起動すれば全部消えます。カーネルのサービスディレクトリは最も早く実行され、どのアプリにも依存しません。

**The reason**: manual taps, foreground keep-alive and "restart every N minutes" are not autostart — one reboot clears all of it. The kernel's service directory runs earliest and depends on no app.

```sh
# ここに置くと init が起動時に直接実行する。アプリは関与しない
/data/adb/service.d/<your-name>.sh
chmod 755 /data/adb/service.d/<your-name>.sh
```

三つの必須要件 / Three hard requirements:

1. **冪等であること** — 生存確認してから起動する。起動時にはすでに動いているかもしれません（手動で起動した、前回の残り）。無条件にもう一つ起動すると、二つのインスタンスがポートを奪い合います / **Idempotent** — check liveness, then start. Something may already be running; blindly starting another gives two instances fighting for the port.
2. **自分で待てること** — 起動直後は chroot がまだマウントされていません。準備完了をポーリングしてください。`sleep 5` で賭けてはいけません / **Self-waiting** — the chroot is not mounted yet at boot. Poll for readiness; never `sleep 5` and hope.
3. **自分でログを書き、ローテーションすること** — 無人で一か月動かせば、ログがパーティションを埋めます / **Self-logging with rotation** — a month unattended will fill the partition.

**ディレクトリの落とし穴**：`service.d` が実行するのは**トップレベル**の `*.sh` だけです。サブディレクトリに置いたスクリプトは決して実行されません。整ったサブディレクトリ構成は、整ったまま一度も起動しない構成です。トップレベルに置くか、転送スクリプトをトップレベルに残してください。

**Directory gotcha**: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run. A tidy subdirectory layout is a tidy way to never start. Put it at the top level, or leave a forwarder there.

**順序が重要です**：4.1（パス）→ 4.3（自動起動）→ 最後に 4.2（認可）。逆にすると、最初の二つを編集するための経路が自分になくなります。

**Order matters**: 4.1 (path), then 4.3 (autostart), finally 4.2 (authorization). Reverse it and you will find yourself with no usable channel to edit the first two.

**結果は自己責任です。** この三つは起動チェーンと認可チェーンに触れます。失敗の現れ方は「起動しない」か「何も上がらない」です。先にバックアップし、一段ずつ検証し、三つ同時に変えないでください。

**You own the consequences.** These three touch the boot chain and the authorization chain; the failure mode is "does not boot" or "nothing starts". Back up first, verify each step, and do not change all three at once.

### 5. ウォッチドッグの実際の書き方 / Writing the watchdog

常駐維持は「一定間隔で再起動」ではできません。本機のウォッチドッグ（`bin/watchdog.sh`、host-side guard）が払った代償を先に共有します。

**アーキテクチャの鉄則：chroot 内にデーモンを置かない。** 自動起動、常駐維持、生存確認、マウント修復はすべて Android 側で実行し、`nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s` で入ります。chroot 内にデーモンを置くと、マウント名前空間が外れた瞬間に一緒に死に、`/dev` も持っていきます。

**Architectural rule: zero daemons inside the chroot.** All autostart, keep-alive, liveness checks and mount repairs run on the Android side, entering via `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s`. A daemon living inside the chroot dies with the mount namespace — and takes `/dev` with it.

**単一インスタンスロックは `mkdir` で。pidfile は使わない。** pidfile は再起動を跨いで残り、PID が再利用され、`kill -0` が成功し、次のインスタンスは「すでに動いている」と判断して終了します — 何も何もを見張っていない状態です。`mkdir` はアトミックで、同時に一つのプロセスしか作れません。期限切れのロックを奪うときは、`trap` で自分のロックだけを消してください。そうしないと古いインスタンスが新しいインスタンスのロックを消し、三つ目が入ってきます。実際に三つのウォッチドッグが同時に走り、それぞれが自分のサービスを起動した事例があります。

**Single-instance lock via `mkdir`, never a pidfile.** A stale pidfile survives reboot; the PID gets reused; `kill -0` succeeds; the next instance concludes "already running" and exits — leaving nothing watching anything. `mkdir` is atomic: exactly one process can create it. When seizing an expired lock, the `trap` must remove only your own lock, or the old instance deletes the new instance's lock and a third one walks in. Three concurrent watchdogs have actually happened, each spawning its own services.

**生存確認に裸の `pgrep -f` を使わない。** パターンが自分自身のプロセスに一致します。`/proc/$pid/cmdline` を読むか、`[b]in/watchdog.sh` の角括弧記法で自己一致を避けてください。

**Never run bare `pgrep -f` for liveness.** The pattern matches its own process. Read `/proc/$pid/cmdline`, or use the `[b]in/watchdog.sh` bracket trick to dodge self-matching.

**マウント修復はすべての名前空間を回ること。** 端末から手動で起動した DSH は holder の名前空間の外にいます。holder だけ直しても何も直りません。holder、3080 を待ち受ける node、すべての `dsh --profile` プロセスを確認し、不健全なものを直してください。各 `mount` に `timeout 5` を付けてください。そうしないと、一つの詰まった名前空間が巡回全体を止めます。

**Mount repair must walk every namespace.** A DSH started manually from a terminal lives outside the holder's namespace; repairing only the holder repairs nothing. Check the holder, the node listening on 3080, and every `dsh --profile` process — fix whichever is unhealthy. Wrap each `mount` in `timeout 5`, or one hung namespace freezes the whole sweep.

**ログは自分でローテーションする。** 512 KB を超えたら末尾 500 行を残す。無人で一か月動かせば、ログがパーティションを埋めます。

**Rotate your own logs.** Above 512 KB keep the last 500 lines. A month of unattended running will fill the partition otherwise.

#### 端末に縛られない mount 名前空間の保持者 / The holder: an unbound mount-namespace keeper

「システムに chroot を殺された」は神秘ではなく、Linux の一つの規則です：**mount 名前空間はプロセスが保持し、最後の参照が消えるとカーネルがその一式をアンマウントする。** つまり chroot をどの端末から起動したかが命脈です——端末が閉じれば（adb を抜ける、ターミナルアプリが回収される、SSH が切れる）、端末のプロセスグループが子ともに殺され、bind されていた `/proc` `/dev` `/sys` がその場で消えます。環境は死んでいませんが、すでに片腕を失っています：プロセスは動いているのに `/dev/null` がなく、何も書き込めない。

**解法は、どの端末にも所有されない専用の保持者を mount ns に与えることです：**

```sh
# chroot 起動後、その mount ns に永続待機・セッション非依存のプロセスを置く
setsid /data/adb/ubuntu-chroot/bin/busybox sleep infinity &
echo $! > /data/adb/ubuntu-chroot/holder.pid
```

この一行で三つのことが達成されます：

1. **`sleep infinity` は決して戻らない** — プロセスは無期限に待機し、名前空間には自発的に終わらない参照が生まれます。
2. **`setsid` が制御端末から切り離す** — どの端末のプロセスグループにも属しません。端末が閉じても関係ありません。
3. **親は init（ppid=1）** — Android のアプリプロセス管理の外にいます。システムはプロセスグループ単位でアプリを回収しますが、init に引き取られた root の busybox はその経路にありません。

**本機での実測（稼働中の holder）：**

```sh
$ ps -A | grep busybox
 1971 ?    00:00:00 busybox          # ← holder：cmdline = "busybox sleep infinity"、ppid=1

$ awk '{print "ppid:",$4}' /proc/1971/stat
ppid: 1

# chroot のマウントを持っているのは誰か。これだけです：
$ grep -l "ubuntu-chroot/rootfs" /proc/*/mounts
/proc/1971/mounts
```

**生存判定は pid 再利用に耐えなければなりません。** holder が死んで pid が別のプロセスに再割り当てられた場合、`holder.pid` の数字だけ見ると `kill -0` は成功します——holder が生きていると思い込んでいて、実際には無関係なプロセスです。四つの検証、すべて必須：

| # | 検証 / Check | 防ぐもの / What it prevents |
|---|---|---|
| 1 | `/proc/$pid` が存在 | プロセス死亡 |
| 2 | `comm` = `busybox` | pid が別プログラムに再利用された |
| 3 | `cmdline` に `sleep infinity` を含む | busybox だが holder ではない |
| 4 | `readlink /proc/$pid/root` = `/` | Android のルートにいて、chroot 内のプロセスではない |

四つ目が最も見落とされます：holder は chroot のマウントを保持しながら **Android のグローバル mount ns** に立たねばなりません——候補 pid が実は chroot 内部のプロセスなら、`nsenter` は誤った名前空間に入り、以後のすべての「修復」が誤った環境に着地します。

**これに付随する二つの規律、いずれも実事故から来ています：**

1. **watchdog 自身も Android のグローバル ns から起動します**（`nsenter -t 1 -m -- setsid sh bin/watchdog.sh`）。chroot 内で守護プロセスを動かすと、chroot のマウントが落ちたとき守護も一緒に死に、誰が chroot を再起動するのかという話になります。
2. **マウント修復は決してアンマウントしない。** 誤った名前空間に入った状態で `umount -l /dev` の一撃で、正常な環境（果ては Android グローバル）のマウントが入れ替わり、稼働中の java/node が即座に `/dev/null` を失います。本機はこのせいで「ゲートウェイと DSH のどちらかが自動起動しない」という現象が出ました。原因は修復が古い chroot の残留 ns に着地したことです。

**検証はこれ一本：全端末を閉じても chroot が生きているか。**

```sh
# 立ち上げ後、adb シェルとターミナルアプリを全部閉じてから：
$ ps -A | grep "sleep infinity"     # holder が残っている
$ ss -ltnp | grep 3080              # DSH がまだ待ち受けている
```

holder がいないのに 3080 が待ち受けているなら、あなたの chroot はまだどこかの端末のプロセスグループに乗っています。その端末が死んだ瞬間、片腕を失います。


### 6. 受け入れチェックリスト / Acceptance checklist

- タイルのワンタップでコンソールが開き、カプセルがサービス状態を表示する / the tile opens the console in one tap; the capsule shows service state
- スマホのブラウザで `127.0.0.1:3080` に再認証なしで入れる / the phone browser reaches `127.0.0.1:3080` without re-authenticating
- 閉じて新しいセッションを開くと、先週の決定が戻ってくる / close it, open a new session, and last week's decisions come back
- 日常アプリと chroot 内のビルドが互いに邪魔せず同居する / everyday apps and in-chroot builds coexist without interrupting each other
- 日常で使う金融系アプリが正常に起動・使用できる（一つずつ自分で検証し、通らなければ §4 に戻る）/ the finance apps you actually use start and work normally (verify each one yourself; if not, go back to §4)
- 画面を消して十分で、待機がミリワット級に戻る / ten minutes screen-off drops back to milliwatt idle
- 電源を抜いて再起動しても、全チェーンが手動操作なしで立ち上がる / unplug, reboot, and the whole chain comes up with no manual taps

---

## FAQ

**Q: なぜ PC を使わないのか？ / Why not a PC?**

二択ではありません。スマホは「居合わせ・判断・確認」を担い、**重い仕事はデスクトップへ渡します**——ビルド、コンパイル、GPU 推論、バッチ処理——成果物はスマホに戻して検証します。二台の常駐インスタンスが互いのツールを呼ぶ話は「分散エージェント連携」の章にあります。

**Q: 二台の間には何を架けるのか？ / What has to be strung between two machines?**

暗号化オーバーレイと四つのチャネルです：タスクチャネル（投入と返却）、MCP ツールブリッジ（能力の相互呼び出し）、SSH（人が入る後門・コンソールの相互転送）、ポート転送。加えて二つの規律：トンネル用インターフェースにだけバインドすること、自分の機器だけを繋ぐこと。

**Q: 量産「AI スマホ」との違いは？ / How is this different from commercial "AI phones"?**

量産機の AI はベンダーが派遣した機能モジュールです：能力の境界は OTA で決まり、記憶はベンダーのクラウドにあり、サービス停止で記憶喪失になります。この構成では AI は機械の常駐オペレーターです：権限はシステムレベル、記憶はローカルで持ち出し可能、生死は単一ベンダーに縛られません。

**Q: 再現できるのか？ / Can this be replicated?**

できます。上の「組立手順」が完全な経路です：ホストモジュール層 → chroot → 共存調整 → 仮想ディスプレイ → Web コンソール → モデル接続。すべて公開技術で、難所は統合と保守の規律です。

---

## 実測の証拠 / Live evidence

文書だけでは説得力がないので、本機のその瞬間の実測値を載せます。図ではなく、再現可能なコマンド出力です。

**取得時刻 / Captured**: `2026-12-08T00:32:27+08:00` (Asia/Shanghai)

| 項目 / Item | 値 / Reading | コマンド / Command |
|---|---|---|
| カーネル / Kernel | `6.12.38-android16-5` | `uname -r` |
| コンソール待受 / Console listener | `LISTEN 127.0.0.1:3080  pid=22906 (node)` | `ss -ltnp \| grep 3080` |
| エージェント稼働 / Agent uptime | `PID 22906  ELAPSED 02:55:38  RSS 726884 KB` | `ps -o pid,etime,rss,comm -p 22906` |
| ホストメモリ / Host memory | `total 15141 MB  used 10336 MB  available 4804 MB` | `free -m` |
| バッテリー / Battery | `current_now=406  voltage_now=4250000 µV  capacity=86%  health=Good` | `cat /sys/class/power_supply/battery/*` |
| ストレージ / Storage | `218G total  102G avail  54% used` | `df -h /` |

**読み方 / How to read this:**

- コンソールは**ループバックのみ**で待ち受けています。これは設定例ではなく、その瞬間の `ss` 出力です。LAN 上の他の端末から 3080 には届きません / The console listens on **loopback only**. That is live `ss` output, not a config example — no other device on the LAN can reach 3080.
- エージェントの RSS は約 710 MB、`ELAPSED 02:55:38` は連続稼働時間です。途中で再起動していないので、常駐維持の経路が通っていることになります / Agent RSS is roughly 710 MB with **02:55:38 of continuous elapsed time** — no mid-run restart, so the keep-alive chain works.
- `current_now=406` は生の値で、単位（µA か mA か）はカーネル実装によります。本稿ではワットに換算しません。作った数字は数字がないより悪いからです。自分の端末で同じコマンドを実行して照合してください / `current_now=406` is a raw interface value; its unit varies by kernel implementation. This document does **not** convert it to watts, because a fabricated wattage is worse than no number.
- `capacity=86% / health=Good` はバッテリー自体の健康度で、ソフトウェアの状態とは関係ありません / describes battery health only; it says nothing about software state.

**再現方法 / Reproducing this.** 上の各行は自分の端末で実行できます。数字は一致しません（機種・負荷・バッテリーの劣化度が違うため）が、**形**は一致するはずです。3080 がループバックのみ、エージェントプロセスが常駐、バッテリー値が連続、ストレージに余裕。形が合わなければ、どこかが繋がっていません。

**「これは本当か」について / On whether this is real.** スクリーンショットで何かを証明するつもりはありません。画像は加工でき、文章は作れます。検証方法はただ一つ、**自分の端末で動かすこと**です。上の表の役割は照合用のベースラインを与えることだけ — もし OnePlus Ace 6T で本当にこの構成が動いているなら、その値はこうなる、という基準です。

---

## 実測動画 / A recorded run

文章の外に、約 **2 分**の画面録画があります（[視聴する](docs/video/demo-virtual-display.mp4)）。二つのことを扱っています。

1. **検出ツールから見た環境の状態** —— 一般的な環境チェッカー（Momo など）を走らせて、この端末がどう見えるか。
2. **agent が仮想ディスプレイで読書アプリを開く** —— 全工程でメイン画面は占有されず、操作は副画面で起きます。

**この映像が示すもの / What it shows**

| 示す / Proves | 示さない / Does not prove |
|---|---|
| チェッカーが動き、端末が実用状態にある | すべての検査項目を通る（ツールと版で結論が変わる） |
| agent が実在のアプリを仮想画面で動かせる | すべてのアプリが同じように動く（一部は副画面を拒否） |
| その間、メイン画面は一度も占有されない | 速いこと（下記） |

**速度について、正直に / On speed, honestly**

**あの読書アプリを開くのは遅い。** 理由は「AI が考え込んでいる」ではなく、各層にコストがあるからです：

| 段階 / Stage | コスト / Cost |
|---|---|
| 対象アプリのコールドスタート | 初回は数秒〜十数秒、アプリの大きさ次第 |
| 毎ステップのスクリーンショット | 仮想画面の合成とエンコード |
| 知覚 | ツリーダンプまたは OCR で一回数百ミリ秒 |
| 注入 | タップ＋UI が落ち着くのを待つ |
| **直列に繋ぐと** | 「起動→入口を探す→入る」で十数往復になりうる |

**だから向くのは「今は自分でやりたくない」であって、「3 秒で終わらせて」ではありません。** 慣れた人が手で入れば 5 秒、agent は数十秒。節約しているのは時間ではなく注意力です。

**だから一本だけ / Why only one clip**

繋がっていることを示すのに 2 分で足りますが、全経路が安定していることを示すには全く足りません——数十のアプリ、数百回の操作で崩れない必要があります。**この映像の位置づけは「机上の空論ではない」であって、「これで検収してください」ではありません。**

**この映像に施した処理 / What was done to it**

原片は 77 MB あり、そのまま入れると clone のたびに背負うことになります。そこで二つやりました：

- **2.5 MB に再圧縮**：元は 83 fps（画面録画は高フレームレートで吐く）でした。15 fps に落とすと体量は三十分の一になり、画面の文字も依然はっきり読めます。
- **カーネル識別子をマスク**：映像の一部にカーネル版とカーネル commit 番号が出ます。これは特定のビルドに逆引きできる指紋なので、塗りつぶしました。

## リンクと共有について / On links and sharing

この節は「なぜリンクを控えめにしか出さないのか」に答えます。

**挙げているのはリポジトリのホームページで、パッケージの直リンクではありません。** どのモジュールも GitHub のリポジトリを指し、読者が Releases から自分で取得します。理由は二つ：直リンクはバージョンごとに腐る、そして Releases ページを自分で開けばバージョン番号と更新履歴が見える——入れる前に公開日を確認するほうが、入れた後に切り分けるより安い。

**Repository home pages, not direct package links.** Every module points at its GitHub repo; the reader downloads from Releases. Direct links rot with every version, and walking the Releases page shows the version and history.

**リンク先は作者本人のリポジトリのみ。** すべて原作者または上流プロジェクトのホームページを指します。転載・ミラー・「オールインワン詰め合わせ」・いかなる形の再配布もしません。

**Only the author's own repositories.** No re-hosting, no mirrors, no "all-in-one packs", no redistribution in any form.

**本リポジトリに実行可能なツールは入っていません。** あるのは文書とスクリーンショットだけ——コマンドは本文にあり、読者は自分の端末で実行します。だから誰でも、私がある日固めたスナップショットではなく、作者が公開している最新版を得られます。

**This repository ships no executable tools.** Only documentation and screenshots — readers run the commands on their own devices, so everyone gets the author's current release.

**導入前にご自身で確認してください：**

- そのリポジトリのライセンスが、あなたの用途を許しているか
- 最終コミットの日付（一年動いていないものは、まず予備機で検証）
- インストールスクリプトが何をしているか（`cat customize.sh` / `service.sh`、二分で済む）

**Before installing, check for yourself:** the license, the date of the last commit, and what the install script actually does (`cat customize.sh` / `service.sh`).

**最後に一つ：この手順のどこも、そのまま写す義務はありません。** モジュールは替えていい、ポートは替えていい、自動起動の方式も替えていい。守るべきは三つだけ——chroot が動く、3080 がループバックで待つ、閉じて開き直しても今日やったことを覚えている。それ以外の細部は、自分の端末に合わせたほうが、むしろ安定します。

**Last thing: none of this is mandatory to copy.** Swap the module, the port, the autostart mechanism. Three things must survive: the chroot runs, 3080 listens on loopback, and reopening a session still remembers what you did today.

---
## 連絡先 / Contact

**まず Issues を使ってください。** 質問・不具合・改善提案は [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues) へ。公開され検索可能なので、同じ問題に遭遇した次の人が答えを見つけられ、二度答える必要もありません。

**Use Issues first.** Questions, errors and suggestions belong in [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues) — publicly searchable, so the next person with the same problem finds the answer and nobody answers twice.

直接の連絡先 / Direct contact:

| チャネル / Channel | 値 / Value |
|---|---|
| QQ グループ / QQ group | `1080174640` |

参加時は用件を直接書いてください。「いますか？」だけには返しません。グループは本構成そのものの話題に限定し、広告や勧誘は削除します。

**範囲 / Scope** — 本構成の技術的な話題のみ（モジュール選定、chroot マウント、ウォッチドッグの設計、DSH の設定、他社機への応用）。

**提供しないもの / Not offered** — 代行構築、受注制作、完成品の販売、アカウントやサブスクリプションの提供。導入するもの、購入するもの、使うアカウントは、公式の窓口で各自手続きしてください。

**最後に一つ / One warning** — 構築段階ではメイン機を使わないでください。組み上げて検証してから切り替える。この構成の終点は日用の主力機ですが、**「使える」は調整して出すもので、入れて出るものではありません**。途中でどこかが崩れれば、代償は手元にある唯一の端末の中身すべてです。まず予備機で受け入れチェックリストを通し、それから置き換えを考えてください。

---

## ライセンス / License

CC BY-NC-SA 4.0（文書 / documentation）

全文は [LICENSE](LICENSE) を参照してください。

