# Мобильный AI-хост / Mobile AI Host

**Я превратил OnePlus в Linux-станцию, умеющую запускать AI — и теперь это мой единственный телефон.**

**I turned a OnePlus into an AI-capable Linux workstation — and now it is the only phone I carry.**

> Android-смартфон с root, на котором работают полноценный Ubuntu chroot, среда выполнения AI-агента и локальная система памяти.
> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

[简体中文](README.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | **Русский**

Этот репозиторий документирует архитектуру и критерии данной самодельной конфигурации. Только документация, исполняемых инструментов нет.

This repository documents the architecture and criteria of this self-built setup — documentation only, no executable tools.

---

## Содержание / Contents

### I · Что это

| # | Section | In one line |
|---|---|---|
| 1 | [Что делает смартфон «настоящим»](#что-делает-смартфон-настоящим-ai-смартфоном--what-makes-a-phone-a-real-ai-phone) | четыре проверяемых критерия |
| 2 | [Архитектура](#архитектура--architecture) | все компоненты на одной схеме |
| 3 | [Ключевые решения](#ключевые-решения--key-design-decisions) | почему такие выборы |
| 4 | [Что даёт конфигурация](#что-даёт-такая-конфигурация--what-this-form-factor-can-do) | список возможностей |

### II · Что с этим делают

| # | Section | In one line |
|---|---|---|
| 5 | [Виртуальный дисплей: заказ еды](#виртуальный-дисплей-вы-смотрите-видео-он-заказывает-еду--the-virtual-display-you-watch-videos-it-orders-food) | вы смотрите, он работает |
| 6 | [Виртуальный экран как песочница](#виртуальный-дисплей-как-песочница-для-отладки--the-virtual-display-as-a-debug-sandbox) | отладка вне основного экрана |
| 7 | [Удалённое управление](#удалённое-управление-телефон-как-карманный-ops-терминал--remote-control-the-phone-as-a-pocket-ops-terminal) | роутер, сервер, NAS |
| 8 | [Работа с агентом на десктопе](#совместная-работа-с-агентом-на-десктопе--cooperating-with-a-desktop-agent) | работать из постели |

### III · Как собрать

| # | Section | In one line |
|---|---|---|
| 9 | [Сосуществование с хостом](#сосуществование-с-хостом--host-coexistence-design) | чтобы стал основным телефоном |
| 10 | [Энергопотребление](#измеренное-энергопотребление--measured-power-profile) | ток по сценариям |
| 11 | [Цена (честно)](#цена-честно--the-costs-honest) | честная сторона |
| 12 | [Порядок сборки](#порядок-сборки--build-walkthrough) | скелет из восьми шагов |
| 13 | [Полная процедура](#полная-процедура-развёртывания--full-deployment-walkthrough) | от нуля до единицы с командами проверки |
| 14 | [Подробности сборки](#подробности-сборки--build-notes) | где ломается каждый шаг |

### IV · Справочник

| # | Section | In one line |
|---|---|---|
| 15 | [FAQ](#faq) | три частых вопроса |
| 16 | [Измеренные свидетельства](#измеренные-свидетельства--live-evidence) | живые показания |
| 17 | [О ссылках и распространении](#о-ссылках-и-распространении--on-links-and-sharing) | почему ссылок мало |
| 18 | [Связь](#связь--contact) | сначала Issues |

---

## Что делает смартфон «настоящим AI-смартфоном» / What makes a phone a *real* AI phone?

Не маркетинговые ярлыки, а четыре проверяемых критерия.

Ignore the marketing labels. Four verifiable criteria:

| № | Критерий / Criterion | Смысл / Meaning |
|---|---|---|
| 1 | **Системные полномочия / System-level agency** | AI действует через root-оболочку — файлы, процессы, службы, — а не имитацией нажатий по интерфейсу / The AI acts through a root shell — files, processes, services — not by simulating taps on a UI |
| 2 | **Переносимая постоянная память / Exportable persistent memory** | Память лежит на локальном диске и пакуется целиком, а не заперта в облаке вендора / Memory lives on local disk and can be packaged and moved, not locked inside a vendor cloud |
| 3 | **Самовосстановление / Self-repair** | AI диагностирует и чинит сбои собственной среды: зависимости, патчи, перезапуск служб / The AI can diagnose and fix faults in its own runtime: dependencies, patches, service restarts |
| 4 | **Независимость от вендора / Vendor independence** | Конфигурация переживает исчезновение любого одного вендора; меняется железо — стек переезжает / The stack outlives any single vendor; hardware can be swapped and the whole thing moves with you |

Устройство, описанное здесь, проходит все четыре.

The phone documented here passes all four.

---

## Архитектура / Architecture

Две схемы, по порядку: **что внутри одного телефона, затем как соединяются несколько машин.**

Two diagrams, read in order: **what is inside one phone, then how several machines connect.**

### Схема 1 · одно устройство / Diagram 1 · one phone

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
│  │     └── 模型网关 :8790  :7864                  │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**Эта схема отвечает на «что может один телефон».** Три ступени: хост даёт права, chroot даёт полноценный Linux, DSH работает внутри. Виртуальный дисплей даёт агенту отдельный верстак, и ваш основной экран остаётся вашим.

**This answers "what can one phone do".**

### Схема 2 · несколько машин / Diagram 2 · several machines

```
                   手机 / Phone
          ┌────────────────────────┐
          │  DSH      :3080        │
          │  模型网关  :8790 / :7864│
          └───────────┬────────────┘
                      │
              EasyTier 覆盖网络
              10.144.144.0/24
              ◀────────────▶
              双向：谁都能调谁
                      │
   ┌──────────┬───────┴───────┬──────────┐
   │          │               │          │
 路由器     服务器          桌面 DSH     NAS
 :网关                       :网关      未实测
                      │
                 （还可继续加节点）
```

**Эта схема отвечает на «как эти машины взаимодействуют».** Три момента:

**This answers "how these machines cooperate".** Three points:

1. **Нарисовано с точки зрения телефона; реальная топология — mesh.** Любые два узла достают друг друга напрямую — звезда только для читаемости.
2. **Двусторонне.** Телефон вызывает роутер, сервер, десктоп; десктоп вызывает шлюз телефона. Направление зависит от момента, а не от деления на «хост и клиентов».
3. **Модели идут другой дорогой.** Устройства — по оверлею, запросы к моделям — в публичные API.

1. **The real topology is a mesh.** The star is only for readability.
2. **Bidirectional.** Direction depends on the moment.
3. **Models take a different path.**

### Как связать две схемы / Joining the two

| Что вы хотите / You want | Какая схема / Which | Компоненты / Components |
|---|---|---|
| Телефон работает сам (еда, скрипты) | Схема 1 | виртуальный дисплей + DSH + восприятие |
| Телефон управляет другой машиной | Схема 2, наружу | EasyTier + SSH / протокол агента |
| Другая машина использует квоту телефона | Схема 2, внутрь | EasyTier + шлюз :8790 / :7864 |
| Телефон и десктоп на одной длинной задаче | обе | Схема 1 для решений, Схема 2 для вычислений |

### Задачи уровней / Layer responsibilities

| Уровень / Layer | Компоненты / Components | Задача / What it does |
|---|---|---|
| Доступ / Access | основной экран + плитка + капсула состояния | то, через что вы видите и входите / what you see and enter through |
| Хост / Host | Android с root, root на уровне ядра, виртуальный дисплей | оболочка, системные вызовы, изолированный второй экран / shell, syscalls, isolated secondary display |
| ОС | Ubuntu chroot (настоящий chroot, не proot) | полноценный Linux userspace / full Linux userspace |
| Агент / Agent | среда выполнения + протокол инструментов + стек восприятия | планировать, исполнять, проверять, видеть интерфейс / plan, execute, verify, see the UI |
| Память / Memory | 3 уровня: инъекция в рантайме → документы → долговременное | непрерывность между сессиями / cross-session continuity |
| Сеть / Network | **оверлей EasyTier** | собрать ваши разбросанные устройства в одну фиксированную подсеть / pull your devices into one fixed subnet |
| Удалённые / Remote | роутер, сервер, десктопный DSH, NAS | то, чем управляют, что вызывают, с чем сотрудничают / managed, invoked, cooperated with |
| Модели / Models | локальный агрегирующий шлюз, несколько источников | свобода выбора и смены модели / model freedom, swappable |

**Обратите внимание, где стоит сетевой уровень.** Это не уровень внутри телефона, а **рука, которую телефон протягивает наружу**. Без неё это очень мощная одиночная машина; с ней — плоскость управления.

**Note where the network layer sits.** It is not a layer inside the phone — it is **the arm the phone extends outward**.

---

## Ключевые решения / Key design decisions

### Почему настоящий chroot, а не proot / Why a real chroot, not proot?

- **Производительность**: proot перехватывает через ptrace, добавляя 5–10-кратные накладные расходы на ввод-вывод и создание процессов. Настоящий chroot вызывает системные вызовы напрямую.
- **Performance**: proot intercepts through ptrace, adding 5–10× overhead on I/O and process creation. A real chroot makes direct syscalls.
- **Полный инструментарий работает**: JVM (Ghidra), Node.js 22, Gradle, цели Rust — под proot они либо не запускаются, либо работают недопустимо медленно.
- **The full toolchain runs**: JVM (Ghidra), Node.js 22, Gradle, Rust targets — under proot these either refuse to start or run too slowly to be usable.

### Почему память многоуровневая / Why tiered memory?

1. **Уровень рантайма / Runtime tier** — компактные факты, внедряемые каждый ход (предел 10 КБ), держат горячий контекст свежим / Compact facts injected every turn (10 KB cap), keeping hot context fresh
2. **Уровень документов / Document tier** — законченные проекты и исследования, поиск по требованию / Full-length designs and research, retrieved on demand
3. **Долговременный уровень / Long-term tier** — свидетельства и история, семантический отзыв / Evidence and history, semantic recall

### Пример самовосстановления / Self-repair example

Шлюз моделей начал обрывать потоки. AI проследил причину: код ошибки SSE от источника не отображался в категорию «мягкого ограничения скорости», из-за чего логика повторов никогда не переключала источник данных. Нашёл строку, написал патч, пересобрал, проверил. Без участия человека.

The model gateway started dropping streams. The AI traced the root cause: an upstream SSE error code was not mapped to the "soft rate limit" category, so the retry logic never rotated data sources. It located the source line, wrote a patch, rebuilt, and verified. No human in the loop.

---

### Почему оверлей, а не проброс портов / Why an overlay, not port forwarding

Классическое удалённое управление открывает порты на роутере и заводит публичный трафик внутрь. На домашнем канале три трудности: **нет стабильного публичного адреса**, **оператор делает многослойную трансляцию**, **каждый открытый порт — ещё одна поверхность атаки**.

Оверлей убирает все три сразу: каждое устройство получает **неизменный виртуальный адрес**, публичные порты не нужны, пиры пробиваются напрямую и откатываются к релею только при неудаче. Цена — ещё один софт и ещё один конфиг; взамен вы получаете «адрес всегда один и тот же, где бы устройство ни находилось».

### Почему один телефон может быть и терминалом, и контроллером / Why one phone can be both

Потому что разделение идёт по **требованиям к задержке**, а не по чистой мощности. Решения в руке — секундного масштаба (платить или нет, верен ли результат); тяжёлая работа — минутного и часового (компиляция, классификация, сканирование). Первое должно быть при вас; второе можно отдать любой машине в сети.

Именно поэтому «вы» стоят там, где стоят на схеме: **решение остаётся за человеком, исполнение уходит вниз.**

## Что даёт такая конфигурация / What this form factor can do

- **Полный цикл реверс-инжиниринга на самом устройстве** — распаковка → декомпиляция → патч → переподпись → проверка
- **Full reverse-engineering loop closed on-device** — unpack → decompile → patch → re-sign → verify
- **Оркестрация служб и живучесть** — надзор за несколькими процессами, автозапуск при загрузке, восстановление после сбоев
- **Service orchestration and keep-alive** — multi-process supervision, boot autostart, crash recovery
- **Рабочая память между сессиями** — сегодняшняя сессия помнит решения прошлой недели и уроки за ними
- **Cross-session working memory** — today's session remembers last week's decisions and the lessons behind them
- **Параллельная работа на виртуальном экране** — вы листаете видео или играете на основном, агент заказывает еду на втором; экраны не мешают друг другу (подробно в следующем разделе)
- **Parallel operation on a virtual display** — you scroll videos or play a game on the main screen while the agent orders food on the secondary one
- **Виртуальный экран как песочница для отладки** — hook, перехват трафика и анализ целевого приложения идут на втором экране; основной остаётся вашим, падение ничего не прерывает
- **A virtual display as a debug sandbox** — hooks, traffic capture and analysis run on the secondary screen while the main one stays yours

---

## Виртуальный дисплей: вы смотрите видео, он заказывает еду / The virtual display: you watch videos, it orders food

Самая непонятая и самая ценная возможность этой конфигурации. **Это не «агент отобрал у вас экран и работает вместо вас», а «на втором экране есть второй оператор».**

This is the most misunderstood and most valuable capability here. **It is not "the agent takes over your screen" — it is "a second operator on a second screen".**

### Почему два экрана не мешают друг другу / Why two screens do not interfere

Виртуальный дисплей в Android — это **независимый экземпляр Display** с собственной композицией и собственным каналом инъекции касаний. Важны две вещи:

A virtual display on Android is an **independent Display instance** with its own composition and its own touch injection channel.

| Этап / Stage | Основной экран / Main | Виртуальный / Virtual |
|---|---|---|
| Композиция | вывод SurfaceFlinger на панель | отдельный displayId, композиция в буфер, на стекло не выводится |
| Инъекция касаний | `input -d 0` | `input -d <displayId>` — события уходят только этому экрану |
| Осведомлённость приложения | обычная | приложение знает, что оно на другом экране; основной ему не виден |

То есть пока вы листаете видео или играете на основном экране, агент нажимает на втором — и **эти события не попадают в очередь ввода основного экрана**. Приложение на переднем плане даже не знает, что кто-то что-то нажимает.

So while you scroll videos or play a game on the main screen, the agent taps on the secondary one — and **those touch events never enter the main display's input queue.**

```sh
# посмотреть текущие дисплеи и их displayId
dumpsys display | grep -E "mDisplayId|DisplayDeviceInfo" | head
```

### Восприятие: четыре уровня, от дешёвого / Perception: four tiers, cheap to expensive

Агент не смотрит в пиксели первым делом. Он проходит четыре уровня и **никогда не тратит больше, чем требует уровень**:

| Уровень / Tier | Способ / Method | Размер / Size | Покрытие / Coverage |
|---|---|---|---|
| 1 | **Дерево контролов** — `dump_ui` даёт text / resource-id / content-desc / bounds, сопоставление по правилам | 0 | стандартные виджеты; быстрее и точнее всего |
| 2 | **OCR** — rapidocr (ONNX-сборка PaddleOCR), силён на целых строках по-китайски | ~3,5 МБ |自绘-интерфейсы, текст внутри картинок |
| 3 | **Детекция иконок** — OmniParser int8, только bbox, без семантики | по требованию | кнопки-иконки без текста |
| 4 | **Семантическая привязка** — Florence-2 int8 | ~262 МБ | последняя инстанция, когда 1–3 не справились |

**Уровни 1–3 вместе — около 3,5 МБ и покрывают больше 90% взаимодействий с интерфейсом.** Уровень 4 по умолчанию не загружается; когда загружается — на одну задачу и сразу выгружается.

**Tiers 1–3 together are about 3.5 MB and cover over 90% of UI interactions.**

Именно поэтому это работает на телефоне: **большую часть времени модель не работает — читается дерево.**

That is why this runs on a phone at all: **most of the time it is not running a model, just reading the UI tree.**

### Жизненный цикл модели: почему ничего не остаётся в памяти / Model lifecycle: why nothing stays resident

В предыдущем абзаце сказано, что уровень 4 по умолчанию не загружается. **Именно этот факт и есть настоящая причина, по которой всё это работает на телефоне** — он заслуживает отдельного объяснения.

The previous paragraph says tier 4 is not loaded by default. **That single fact is why this works on a phone at all.**

#### Четыре шлюза перед загрузкой / Four gates before loading

Модель — не то, что «включил и пользуешься». Перед каждой загрузкой выполняются проверки по порядку; любой отказ возвращает `model_unavailable` и **уходим на путь правил и OCR**, не блокируя задачу:

A model is not something you just "switch on". Four checks run in order; any failure returns `model_unavailable` and **falls back to rule/OCR**.

| Шлюз / Gate | Проверка / Check | При отказе / On failure |
|---|---|---|
| 1 | хеш манифеста / manifest hash | отказ, сообщение о повреждении |
| 2 | разрешимость разделяемых библиотек | отказ, сообщение о нехватке зависимостей |
| 3 | свободная память ≥ 1800 МБ | отказ, чтобы не спровоцировать OOM-killer |
| 4 | каталог модели только для чтения | отказ, защита от изменений в рантайме |

Третий шлюз важнее всех: **не хватает памяти — отказ, а не загрузка с последующим убийством.** Второе случайно убивает процессы на вашем основном экране; первое — просто деградированный ответ.

The third gate is the important one: **insufficient memory means refuse, not load-and-get-killed.**

#### Выгрузка в шесть шагов, ни один нельзя пропустить / Six unload steps, none skippable

Каждый вызов зрения заканчивается одинаково — успех, ошибка, прерывание или таймаут:

1. освободить отображения весов (`munmap` / release бэкенда)
2. очистить KV-кэш
3. уничтожить группу процессов/потоков вывода (`SIGTERM` → 3 с → `SIGKILL`)
4. закрыть дескрипторы GPU / OpenCL / NPU / HTP
5. `malloc_trim(0)` — вернуть кучу
6. сравнить свободную память по `/proc/meminfo` до и после

**Почему все шесть.** Убьёте только процесс — останутся дескрипторы GPU/OpenCL; сделаете только munmap весов — потоки живы; не очистите KV-кэш — следующая загрузка начнётся с грязного состояния. **Пропустите любой шаг, и симптом будет «выгрузили, а память не вернулась»** — на телефоне с 12–16 ГБ это фатально, а не 64.

**Why all six.** Skip any step and the symptom is "unloaded but memory never came back".

#### Как обнаруживается и локализуется утечка / How leaks are detected and contained

| Критерий / Criterion | Порог / Threshold | Действие / Action |
|---|---|---|
| разница до/после выгрузки | ≤ 8% (≈110 МБ) | норма |
| превышение | > 8% | флаг `backend_leak`, запись в аудит |
| подряд | 3 раза | бэкенд отключается до ручного ремонта |

**Три раза — и отсечка**, а не «давай ещё разок». Состояние пишется в `state/audit/backend_disabled.json`; после этого `load` для этого бэкенда возвращает `model_unavailable`, пока вы не удалите файл вручную. Бэкенд с утечкой, который продолжают вызывать, в итоге съест всю доступную память — и сломается тогда не агент, а всё остальное, чем вы пользовались.

**Three strikes and the backend is cut off.**

#### Тот 30-секундный предохранитель — не системный watchdog / The 30-second backstop is not the system watchdog

Если выгрузка была пропущена, навык сам поднимает дочерний процесс Python, который **принудительно выгружает после 30 секунд простоя**:

If an unload is missed, the skill itself starts a Python child process that **force-unloads after 30 seconds idle**:

```bash
$SK/scripts/runner.py watchdog --idle-timeout 30   # запускается при load, завершается после unload
```

Он не полагается на системный low-memory killer (LMK) и не рассчитывает, что пользователь вручную вычистит фоновые приложения: **вернуть память по простою — часть контракта, а не оптимизация.**

It does not rely on the system low-memory killer, and does not expect the user to clear background apps.

**Имена нельзя путать — иначе будете отлаживать не то:**

**The name must not be confused — otherwise you will debug the wrong thing:**

| Компонент / Component | Что это / What | Зона / Scope |
|---|---|---|
| **idle-reaper** (этот проект) | дочерний процесс Python, поднятый навыком; PID в `state/lock/watchdog.pid` | только «выгрузить модель по простою» |
| **`bin/watchdog.sh`** (модуль) | системный watchdog в Android-модуле | автозапуск chroot |

Они **никогда не вызывают и не изменяют друг друга**. Навык не трогает системный watchdog, а системный watchdog не знает о существовании навыка. Смешаете их — откроете не тот лог при разборе проблем с памятью.

They **never call or modify each other**.

#### Работает и без модели вообще / It still works with no model at all

Самое упускаемое свойство: **модель не установлена, не загружена или не загрузилась — навык полностью работоспособен.** Он откатывается на правила и OCR, задача выполняется, могут быть пропущены лишь необычные кнопки-иконки.

The most overlooked property: **model absent, not loaded, or failed to load — the skill still works fully.**

То есть установка модели — **усиление, а не предварительное условие**. Отсюда и сказанное ранее «уровни 1–3 покрывают 90%»: стоят ли оставшиеся 10% 262 МБ? Для большинства ответ — нет; это и есть вид конфигурации по умолчанию.

So installing a model is an **enhancement, not a prerequisite**.

### Один заказ еды, шаг за шагом / One food order, step by step

```
Вы: «закажи ту же курицу с рисом»
  ↓
① запустить приложение доставки на виртуальном экране (не на основном)
   am start --display <id> ...
  ↓
② скриншот (screencap -d <id>), длинная сторона ужимается до ≤1280
   исходник 1264×2800 → 577×1280, scale ≈ 2.19
  ↓
③ восприятие: dump_ui ищет поле поиска → попадание, используем сразу
  ↓
④ инъекция: input -d <id> tap <x*scale> <y*scale>
  ↓
⑤ ввести название блюда → выбрать первый результат → в корзину → к оплате
  ↓
⑥ остановиться на странице оплаты и прислать вам скриншот
```

**Необратимый шаг остаётся человеку.** Агент не должен нажимать «оплатить». Он оставляет интерфейс, вы переключаетесь, смотрите и нажимаете сами.

**Keep the irreversible step human.** The agent should not press "pay".

### Производительность и цена (честно) / Performance and cost (honest)

| Пункт / Item | Замер / Measured | Примечание / Note |
|---|---|---|
| На одно действие | 0,5–3 с | скриншот + распознавание + инъекция; быстрее всего при попадании в дерево |
| Доп. энергопотребление | заметно выше | две композиции одновременно, нагрузка на GPU почти двойная |
| Память | ~3,5 МБ резидентно; +262 МБ при уровне 4 | после выгрузки должно вернуться в пределах 8%, иначе запись об утечке; три подряд — отключение бэкенда |
| Нагрев | заметен после десяти с лишним минут | физическая цена двойной композиции, а не дефект ПО |

**Это не быстро.** Полный заказ — от тридцати секунд до полутора минут, в зависимости от сложности страницы и загрузки картинок. Годится для «я занят, разберись», не годится для «успей за три секунды».

**It is not fast.** A full order takes thirty seconds to a minute and a half.

### Для чего это не стоит использовать / What not to use it for

- **Сценарии, где гонка идёт на секунды** (лимитированные распродажи, старт продаж билетов) — несправедливо к платформе и не то, что стоит отдавать автоматике
- **Игровые действия с миллисекундной реакцией** — по той же причине
- **Платежи, переводы, смена пароля** — необратимые действия не для автоматизации
- **Финансовые интерфейсы со строгим контролем рисков** — часть приложений отказывается работать на втором экране

### Граница: он не подглядывает в основной экран / Boundary: it never peeks at your main screen

В реализацию вшиты два жёстких правила:

Two hard rules are baked into the implementation:

1. **`target_display` задаёт вызывающая сторона, навык только читает.** Нет цели — нет действия, никаких догадок.
2. **Никакой постоянной службы доступности.** Дерево снимается один раз на шаг и сразу освобождается. Ничего не висит в фоне и не следит за каждым вашим экраном.

1. **`target_display` is injected by the caller and only read by the skill.**
2. **No persistent accessibility service.** The UI tree is dumped once per step and released.

Вместе это значит: **он видит только тот экран и то приложение, на которое вы явно указали.** Чат, банк и фотографии на основном экране просто не попадают в его поле зрения.

Together: **it sees only the screen and app you explicitly point it at.**

---
## Виртуальный дисплей как песочница для отладки / The virtual display as a debug sandbox

Заказ еды — это начальный пример. Настоящая ценность вот в чём: **отладка приложения и использование телефона становятся двумя разными занятиями.**

Ordering food is the entry-level example. The real value: **debugging an app and using the phone become two separate activities.**

### Почему именно виртуальный дисплей / Why the virtual display is the right place

Сложность обычной отладки не в технике, а во **взаимных прерываниях**: смотришь на целевое приложение — не можешь заниматься ничем другим; приложение падает — экран мигает; звонок посреди hook — сессия мертва.

Ordinary debugging is not hard technically — the problem is **mutual interruption**.

Перенесите это на виртуальный дисплей — и конфликты исчезают:

Move it to a virtual display and all of it goes away:

| Конфликт / Conflict | Основной экран / Main | Виртуальный / Virtual |
|---|---|---|
| Занятость экрана | целевое приложение занимает всё | вывод на второй экран; основной свободен |
| Влияние падения | основной мигает, уходит в лончер | второй пересоздаётся; основной не замечает |
| Ваш ввод | нельзя ничего трогать | листайте видео, играйте, отвечайте |
| Инъекция касаний | конкурирует с вашим вводом | `-d <id>`, отдельный канал, без конкуренции |

**Причина та же, что в разделе про еду**: виртуальный дисплей — независимый Display; события ввода несут displayId и идут по двум непересекающимся очередям.

**Same reason as the food-ordering section**: input events travel two queues that never intersect.

### Цепочка hook / The hook chain

Frida цепляется к **процессу**, а не к экрану — поэтому эти две вещи естественно разделены: процесс живёт на втором экране, hook ставится с той стороны, где вы находитесь.

Frida attaches to a **process**, not a screen — so the two are naturally decoupled.

```sh
# ① запустить frida-server на устройстве (версия должна совпадать с клиентом)
su -c '/data/local/tmp/frida-server -l 127.0.0.1:27042 &'

# ② сверить версии; если расходятся — сначала выровнять
frida --version
su -c '/data/local/tmp/frida-server --version'
```

**Эти инструменты обычно не предустановлены — проверьте до того, как писать скрипты:**

**These tools are usually not pre-installed — check before you script anything:**

```sh
command -v frida tshark mitmproxy tcpdump    # что пусто — поставить или закинуть
```

- нужны и `frida`, и `frida-server`, причём **версии должны совпадать** (здесь измерено: 17.24.2 / android-arm64)
- `tshark`: `apt install -y tshark` внутри chroot
- `tcpdump`: на Android обычно отсутствует; нужен статический aarch64-бинарник в `/data/local/tmp` и `chmod 755`
- `mitmproxy`: `pipx install mitmproxy` или `apt install mitmproxy` внутри chroot

```sh
# ③ поднять целевое приложение на виртуальном экране (не на основном)
am start --display <displayId> -n com.target.app/.MainActivity

# ④ когда интерфейс появился — attach по имени процесса
frida -U -n com.target.app -l /root/hooks/trace.js
```

**Почему attach, а не spawn.** `frida -f` спавнит процесс на дисплее по умолчанию — вы снова оказываетесь на основном экране. Сначала `am start --display`, затем attach по имени: так принадлежность экрана остаётся под контролем.

**Why attach, not spawn.** `frida -f` spawns on the default display, putting you right back on the main screen.

**Окно раннего hook.** При attach между стартом процесса и загрузкой скрипта есть зазор; самая ранняя инициализация (упаковщики, проверки сертификатов, risk-SDK) может быть уже выполнена. Чтобы поймать её, нужен spawn — а это означает либо согласиться на основной экран, либо переназначить дисплей по умолчанию.

**The early-hook window.** With attach there is a gap; catching the earliest init requires spawn.

### Цепочка перехвата трафика / The capture chain

Два пути; выбор зависит от того, нужен ли вам живой просмотр:

Two paths; pick by whether you need to watch traffic live:

**Путь A · офлайн-анализ pcap** — наименее инвазивный, настройки прокси приложения не трогаются.

**Path A · offline pcap analysis** — least invasive.

```sh
# tcpdump на Android обычно отсутствует — закиньте статическую aarch64-сборку
adb push tcpdump-arm64 /data/local/tmp/tcpdump
adb shell su -c 'chmod 755 /data/local/tmp/tcpdump'

# захват на устройстве (нужен root)
su -c '/data/local/tmp/tcpdump -i any -n -s 0 -w /data/local/tmp/cap.pcap'

# анализ внутри chroot; с телефона ничего не выгружается
apt install -y tshark
tshark -r /data/local/tmp/cap.pcap -Y "http.request" -T fields \
  -e http.host -e http.request.uri | head -50
```

pcap ложится в `/data/local/tmp` и читается прямо из chroot — без `adb pull` туда-обратно.

The pcap lands in `/data/local/tmp`, readable directly from the chroot.

**Путь B · прокси внутри chroot для живого просмотра**

chroot **разделяет сетевое пространство имён с Android**, поэтому прокси на 8080 внутри chroot напрямую доступен приложениям устройства по `127.0.0.1:8080` — проброс портов не нужен.

The chroot **shares the network namespace with Android**.

```sh
# внутри chroot
mitmproxy -p 8080 --set confdir=/root/.mitmproxy
```

Дальше два момента: **установить CA в системное хранилище доверия** (начиная с Android 7 пользовательские сертификаты не принимаются; кладите в `/system/etc/security/cacerts` как `<hash>.0`, лучше через модуль, а не через remount `/system`), и **разобраться с закреплением сертификата (pinning)** — почти все серьёзные приложения его делают, поэтому ошибка сертификата при включённом прокси — это работа по проекту, а не ошибка настройки. Чтобы видеть открытый текст, нужен hook на точку проверки; конкретный скрипт зависит от реализации целевого приложения.

Then two things: install the CA into the system trust store, and handle certificate pinning — most real apps pin, so an error is by design.

### Цена трёх нагрузок одновременно / Running all three at once

| Ресурс / Resource | Прирост / Extra | Примечание / Note |
|---|---|---|
| CPU | заметный | игра уже занимает ядра; hook и расшифровка ложатся сверху |
| Память | сотни МБ и выше | игра + целевое приложение + frida-server + инструменты |
| Нагрев | быстро греется | три нагрузки сразу; теплоотвод — физический предел |
| Батарея | садится быстро | для такого режима — от розетки |

**Совмещать можно; часами — не стоит.** Реальный сценарий: целевое приложение стоит на виртуальном экране (оно статично, ест только память), вы занимаетесь своим на основном, переключаетесь, когда нужно прочитать вывод hook.

**You can do it all at once; you should not do it for hours.**

### Что агент автоматизирует, а что нет / How far the agent can automate this

| Может / Can | Не может / Cannot |
|---|---|
| поднять целевое приложение на заданном дисплее | решить, «стоит ли патчить эту проверку» |
| запускать/останавливать frida-server, сверять версии | восстановить анализируемый код при неустранённом упаковщике (отдельная задача) |
| загрузить готовые скрипты, собрать вывод, оформить отчёт | изобрести новый подход, если первый не сработал |
| захватить, отфильтровать, перечислить подозрительные хосты | судить, какой хост «не должен туда ходить» |
| перезапустить после падения и повторить тот же набор | гарантировать воспроизводимость (для тайминговых задач её нет и в принципе) |

**Граница проходит по «суждению», а не по «операции».** Операции автоматизируются; суждение — нет: агент не знает, что вы ищете именно сейчас.

**The boundary is judgment, not operation.**

### Одно жёсткое правило / One hard rule

**`target_display` задаёте вы.** Агент не угадывает, какой экран целевой, и не читает интерфейс, на который вы не указали. Это вшито в реализацию, а не предложено.

**You specify `target_display`.** The agent does not guess, and does not read any UI you have not pointed it at.

---
## Удалённое управление: телефон как карманный ops-терминал / Remote control: the phone as a pocket ops terminal

До этого речь шла о том, что происходит на телефоне. Этот раздел делает шаг наружу: **телефон — уже не просто терминал, а точка входа во все машины, которые вы ведёте сами.**

Everything so far has been about what happens on the phone. This section steps outward: **the phone is the entry point to every machine you run yourself.**

### Зачем сначала нужен сетевой слой / Why you need a network layer first

Удалённое управление своим роутером, сервером или NAS упирается в реальность: **они не в одной сети.** У домашнего канала редко есть стабильный публичный адрес, операторы нередко вкладывают трансляцию адресов, а телефон весь день прыгает между сотовой сетью и чужим Wi-Fi.

Managing your own router, server or NAS remotely runs into one reality: **they are not on the same network.**

Классический ответ — проброс портов на роутере, но без стабильного адреса куда пробрасывать? Нужен **оверлейный слой сети**: стянуть устройства, разбросанные по разным сетям, в одну виртуальную подсеть, каждому с постоянным адресом.

The traditional answer is port forwarding — but with no stable address, forward to what? You need an **overlay network**.

### EasyTier: децентрализованный оверлей / EasyTier: decentralised overlay

Здесь используется [EasyTier](https://github.com/EasyTier/EasyTier) (Rust, **LGPL-3.0**, 15k+ звёзд, активно развивается). Три причины: **нет центрального узла** — пиры пробиваются напрямую, а к релею откатываются только при неудаче; **один бинарник** — `easytier-core` это один файл, удобно положить в chroot телефона; **кросс-платформенность** — роутеры, серверы, десктопы и телефоны говорят на одном протоколе.

**О лицензии**: LGPL-3.0 разрешает свободное использование и модификацию, но при **распространении** изменённой сборки нужно предоставить соответствующий исходный код по LGPL. Личное использование не затронуто; перед передачей другим прочитайте условия.

Измеренное состояние на этом устройстве (виртуальные адреса замаскированы до подсети):

```sh
easytier-cli node
```

| Пункт / Item | Значение / Reading |
|---|---|
| виртуальный адрес / virtual IP | `10.144.144.x/24` (подсеть по умолчанию) |
| имя хоста / hostname | `Chroot` |
| пиров / peers | 8+ |
| слушают / listeners | `tcp/udp 11010`, `wg 11011` |
| тип NAT / NAT type | `PortRestricted` |

**Это устройство одновременно клиент и кандидат в релеи.** Каждый узел слушает одни и те же порты; кто подключился первым, тот и пересылает остальным. Разделения на «сервер» и «клиент» нет — только топологическая дистанция.

**This device is simultaneously a client and a relay candidate.**

Конфиг лежит в `/etc/easytier/config.toml` и намеренно прост:

```toml
instance_name = "<node-name>"
hostname      = "<node-name>"
dhcp = false                     # фиксированный виртуальный адрес, без DHCP

[[peer]]
uri = "tcp://<other-node>:11010"   # минимум один известный пир, остальные находятся сами
```

**Почему DHCP выключен.** Нужен адрес, который никогда не меняется, чтобы прописать его в `~/.ssh/config`. Адреса из DHCP двигаются, и каждое движение — правка конфига.

**Why disable DHCP.** You want an address that never changes.

### Где живёт ключ и как он используется / Where the key lives

Оверлей решает только достижимость. Вход решает SSH-ключ:

The overlay only solves reachability, not authorisation.

```sh
# приватный ключ внутри chroot, права обязательно 600, иначе ssh откажется
chmod 600 ~/.ssh/id_ed25519

# подключаться по псевдониму, адрес в командной строке не писать
ssh <router-alias>
ssh <server-alias>
```

Каждый псевдоним в `~/.ssh/config` привязан к виртуальному адресу:

```
Host <router-alias>
    HostName 10.144.144.<n>
    User <user>
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30

Host <server-alias>
    HostName 10.144.144.<m>
    User <user>
    IdentityFile ~/.ssh/id_ed25519
```

**Три жёстких правила / Three hard rules**

1. **Приватный ключ не покидает телефон.** Он лежит в `~/.ssh/` внутри chroot с правами 600 — не копируется, не отправляется себе, не попадает в папки синхронизации.
2. **Псевдонимы, не адреса.** Смена устройства или подсети — одна строка в `~/.ssh/config`; скрипты и навыки агента не трогаются.
3. **Ставьте `from=`, где можете.** Ограничьте адрес источника в `authorized_keys`, чтобы потерянный ключ нельзя было сразу использовать откуда угодно.

1. **The private key never leaves the phone.**
2. **Aliases, not addresses.**
3. **Add `from=` where you can.**

### Для чего это реально используется (обезличено) / What it is actually used for (redacted)

Каждый пункт — реальное применение на этом устройстве, адреса и идентификаторы скрыты:

| Сценарий / Scenario | Что / What |
|---|---|
| **Настройка роутера** | изменить проброс, посмотреть состояние соединений, перезапустить сервис — без поездки домой и без облака вендора |
| **Обслуживание сервера** | проверить живучесть, забрать логи, перезапустить процесс, поставить пакет |
| **Свои сервисы** | шлюзы, панели, регулярные задачи — всё в этой сети, доступно с телефона |
| **Файлы между машинами** | `scp` / `rsync` между двумя виртуальными адресами, без третьей стороны в пути |
| **CI или резервные копии** | по таймеру отправить артефакты с телефона на сервер или наоборот |

**Почему это важно для формы.** Агент управляет уже не только этим телефоном — он может зайти по SSH на роутер и поменять конфиг, на сервер и перезапустить сервис. **Телефон превращается из терминала в плоскость управления**, а в кармане лежит одно устройство.

**Why this matters.** **The phone turns from a terminal into a control plane.**

### Домашний NAS / Home NAS

**Этот пункт здесь не проверялся.** Он приведён потому, что является естественным продолжением того же метода, а не потому, что подтверждён.

**This one is not tested here.**

По логике предыдущих разделов путь должен быть таким: поставить клиент EasyTier на NAS → войти в ту же сеть → получить постоянный виртуальный адрес → достучаться по `ssh` или через веб-панель. Трудность не в оверлее, а в **модели прав NAS**: на большинстве потребительских NAS SSH выключен по умолчанию, а когда включён — обычно ограничен админской учёткой, которую редко стоит отдавать автоматике.

If you try it: **validate on a spare device or VM before touching the production NAS**, and **do not give the agent the admin account**.

### Границы / Boundaries

- **Только свои устройства.** В этой сети должны быть ваш роутер, ваш сервер. Не добавляйте чужие машины и не связывайте сети, которыми не владеете.
- **Утёкший ключ — открытая дверь.** Меняйте периодически, чистите устаревшие строки в `authorized_keys`.
- **Оверлей — не безопасность.** Он решает достижимость; SSH решает аутентификацию; ни то, ни другое не исправляет «на этой машине дыры не закрыты». Патчите.
- **Не выставляйте плоскость управления в публичную сеть.** Весь смысл подхода в том, что **не нужно открывать ни одного публичного порта**.

- **Your own devices only.**
- **A leaked key is an open door.**
- **An overlay is not security.**
- **Do not expose the management plane publicly.**

---
### Взаимный вызов: чей угодно шлюз, откуда угодно / Mutual invocation: anyone's gateway, from anywhere

До этого речь шла о том, как телефон вызывает других. Обратное тоже верно, и в этом настоящая ценность оверлея: **каждый узел одновременно вызывающий и вызываемый.**

The previous sections were all about the phone calling others. The reverse holds too: **every node is both caller and callee.**

#### Три направления / Three directions

| Направление / Direction | Типичное применение / Typical use |
|---|---|
| **Телефон → десктоп / сервер** | SSH-обслуживание, запуск длинных задач, сбор результатов |
| **Десктоп → шлюз телефона** | пишете код за столом, модель идёт через агрегирующий шлюз телефона (аккаунты уже настроены там) |
| **Телефон / десктоп → шлюз на роутере** | роутер работает круглосуточно и экономично; вдали от дома вы всё равно пользуетесь домашней квотой |

#### Почему это имеет смысл / Why this matters

**Шлюз абстрагирует не «какая машина», а «чья квота аккаунта».** Аккаунты, настроенные на телефоне, доступны с десктопа, как только шлюз достижим в сети — без второго входа и без второго набора учётных данных.

**A gateway abstracts "whose account quota", not "which machine".**

И наоборот: шлюз на роутере работает 24/7 при низком потреблении — разумная «общая бухгалтерия для дома»; телефон подключается к нему откуда угодно.

#### Измеренные порты и аутентификация / Measured ports and auth

```
LISTEN  127.0.0.1:3080   ← консоль DSH, только loopback
LISTEN  0.0.0.0:7864     ← шлюз A, все интерфейсы IPv4
LISTEN  *:8790           ← шлюз B, все интерфейсы (включая IPv6)
```

```sh
# без ключа и с неверным ключом — оба отклоняются
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8790/v1/models
# → 401
```

**Три вещи, которые надо различать / Three things to keep straight**

1. **Консоль (3080) только на loopback — это правильно.** Она управляет всем агентом; в сеть ей нельзя.
2. **Шлюзы (8790 / 7864) на всех интерфейсах — намеренно.** Быть вызываемыми другими устройствами — их назначение.
3. **Но «все интерфейсы» означает, что любая сеть, дотягивающаяся до машины, может попробовать.** Поэтому аутентификация не опция.

#### Четыре обязательных условия / Four things required

| # | Что / What | Почему / Why |
|---|---|---|
| 1 | **Включить проверку API-ключа** (выключить «режим без ключа») | все интерфейсы + без аутентификации = любой тратит вашу квоту |
| 2 | **Убедиться, что снаружи не достижимо** | за пределами виртуальной подсети доступа быть не должно |
| 3 | **Клиенты используют виртуальный адрес**, напр. `http://10.144.144.<n>:8790/v1` | адрес фиксирован, при смене сети конфиг не меняется |
| 4 | **Отдельный ключ на каждого вызывающего** | атрибуция при инциденте и отзыв по одному |

#### Конкретное разделение труда / A concrete division of labour

```
шлюз на роутере (24/7, низкое потребление)
   ├─ общий для всех домашних устройств
   └─ телефон подключается к нему извне
        │
шлюз на телефоне (носимый, свежие аккаунты)
   ├─ десктоп идёт сюда, когда нужна актуальная квота
   └─ код за столом идёт через него, без повторной авторизации
        │
десктоп (вычисления)
   └─ длинные задачи, сборки, пакеты — управляются по SSH или протоколу агента
```

**Центра нет.** Пользуйтесь тем, кто онлайн, и тем, чья квота подходит лучше — упругость даёт оверлей плюс несколько шлюзов, а не превосходство одной машины.

**There is no centre.** Use whoever is online, whichever account quota fits better.

---

## Совместная работа с агентом на десктопе / Cooperating with a desktop agent

Предыдущий раздел был о том, как **вы** дотягиваетесь до устройств. Этот идёт дальше: **агенты на обоих концах говорят друг с другом и работают вместе.**

The previous section was about the phone reaching other machines. This one goes further: **agents on both ends talk to each other and work together.**

### Зачем разделять, а не делать всё на одной стороне / Why split

Телефон может запускать агента, но не должен запускать всё. Сильные стороны разные:

The phone can run an agent, but it should not run everything.

| Ось / Dimension | Телефон / Phone | Десктоп / Desktop |
|---|---|---|
| вычисления / compute | достаточно, но ограниченно; тяжёлое греет | много ядер, много памяти, дискретная графика |
| аптайм / uptime | всегда с собой, всегда включён | спит, может быть выключен |
| ввод / input | можно лёжа, одной рукой | нужно сесть за стол |
| хранилище / storage | сотни ГБ | несколько ТБ |
| хорошо в / good at | распоряжаться, подтверждать, лёгкие задачи, где угодно | компиляция, индексация, длинные задачи, пакеты |

**Вывод не «кто кого заменяет», а разделение труда: телефон решает и распоряжается, десктоп даёт мускулы.**

**The conclusion is a division of labour: the phone decides and instructs, the desktop supplies the muscle.**

### Три способа взаимодействия / Three ways to cooperate

| Способ / Mode | Канал / Link | Когда / Use when |
|---|---|---|
| **SSH напрямую** | телефон заходит по SSH и выполняет команды | разовые задачи, диалог не нужен |
| **агент к агенту** | агент телефона управляет DSH на десктопе по протоколу удалённого управления | нужны подтверждения туда-обратно, много ходов |
| **эстафета двух агентов** | телефон разбивает задачу → десктоп выполняет → результат возвращается | длинные задачи, ночные прогоны |

**Второй — ключевой.** Поднять экземпляр DSH на десктопе и подключиться к нему с телефона по каналу удалённого управления: отправлять сообщения, читать ответы, смотреть состояние — без отличий от работы на месте. Вы лежите в постели с телефоном, а работает десяток ядер десктопа.

**The second one is the crux.**

### Один реальный сценарий / One real pattern

```
Вы (лёжа, телефон): «разложи эти изображения по содержанию, отметь дубли»
  ↓
Агент телефона: сначала посчитать → 800 штук, здесь это надолго
  ↓
Агент телефона → агент десктопа: «800 штук в <путь>, кластеризуй по содержанию, выдай список дублей»
  ↓
Агент десктопа: работает 20 минут, отчитывается порциями
  ↓
Агент телефона: собирает результат, оформляет список
  ↓
Вы: «группы 3, 7, 12 оставить, остальное удалить»
  ↓
Агент телефона → агент десктопа: выполняет, квитанция
```

**За весь цикл вы приняли два решения.** Двадцать минут между ними вы спали или смотрели видео. **Вот что на самом деле означает «подталкивать модель» — не вы напрягаетесь, а задача идёт, пока вы киваете в ключевых точках.**

**You made two judgments in the whole loop.**

### Память идёт следом / Memory follows you

Ценный побочный эффект: **в слое памяти телефона хранится «что делал десктоп в прошлый раз».** На следующий день спросите с телефона, закончилась ли вчерашняя классификация, — и получите ответ, потому что результат уже записан в память.

A valuable side effect: **the phone's memory tier holds "what the desktop did last time".**

Именно поэтому память важнее выбора модели: **смена модели не рвёт непрерывность; обрыв памяти рвёт всё.**

**Swapping models does not break continuity; breaking memory breaks everything.**

### Цена и границы / Costs and boundaries

| Пункт / Item | Примечание / Note |
|---|---|
| качество канала / link quality | обе стороны должны быть онлайн; спящий десктоп недоступен, пока его не разбудить |
| задержка / latency | через сети каждый ход стоит от сотен мс до секунд — не для миллисекундного взаимодействия |
| удвоенный контекст / doubled context | у каждой стороны своя сессия; важные выводы надо явно писать в память, иначе ветки расходятся |
| права / permissions | у агента десктопа полные права десктопа — **необратимые действия должны останавливаться на подтверждение человеком** |

**Чаще всего ломается четвёртый пункт.** Агент десктопа может удалять файлы, запускать скрипты, менять конфиг. Если инструкция с телефона исполняется до конца без присмотра, одно непонимание — один инцидент. **Поэтому в конструкции обязан быть шаг «остановись и спроси»** — не каждый раз, но для всего, что имеет последствия.

**The fourth one is where things go wrong.**

### Связь с предыдущим разделом / How it relates to the previous section

Удалённое управление — про то, как **вы** дотягиваетесь до устройств; этот раздел — про то, как **агент** дотягивается до агента. Оба едут на одном слое: EasyTier даёт сеть, SSH даёт аутентификацию, протокол агента идёт сверху.

Remote control was about **you** reaching devices; this is about **agents** reaching agents.

Настроите один раз — получите три вещи: вы входите, агенты соединяются, файлы ходят в обе стороны.

Set it up once and you get all three.

---
## Сосуществование с хостом / Host coexistence design

Трудное в такой двойной конфигурации — не «запустить», а «оставить хост обычным телефоном после запуска». Три инженерных решения:

The hard part of this dual form factor isn't getting it running — it's keeping the host usable as a normal phone afterwards. Three engineering decisions:

1. **Данные отделены от каталога модуля / Data decoupled from the module dir** — рабочие данные лежат вне каталога модуля: отдельно резервируются, допускают несколько экземпляров, переживают обновление / Runtime data lives outside the module directory — independently backupable, multi-instance capable, survives upgrades
2. **Суженная поверхность авторизации / Narrowed authorization surface** — выдача root идёт через выделенный мост; универсального бинарника `su` на хосте нет, каждое повышение поддаётся аудиту / Root authorization flows through a dedicated bridge; no generic `su` binary on the host, every elevation auditable
3. **Автозапуск в режиме службы / Service-mode autostart** — компоненты хоста работают как постоянные системные службы и поднимаются при загрузке без ручных действий / Host-side components run as persistent system services, auto-started at boot, with zero manual user action

Каждое решение оправдано инженерно: резервируемо, проверяемо, воспроизводимо. Побочный эффект — базовая линия окружения перестаёт быть той, что даётся всем по умолчанию, поэтому приложения, судящие по этой линии, больше не ошибаются, и повседневные приложения с рабочей станцией **делят один телефон**: платежи, сканирование QR и сборки Ghidra не мешают друг другу.

**Настоящая цель этих трёх решений — готовый вид**: после них это уже не «тестовый аппарат со странными штуками внутри», а повседневный основной телефон — платежи проходят, коды считываются, сборки собираются, всё на одном устройстве одновременно. Это и есть конечная точка, а не само возня.

**What these three decisions are really for is the finished form**: afterwards it is no longer "a test phone with odd things installed" but an everyday primary device. That is the end state, not the tinkering.

Each of the three stands on its own engineering merit: backupable, auditable, reproducible. The side effect is that the environment baseline is no longer the one everyone gets by default — apps that anchor on that baseline stop misjudging the device, so everyday apps and the workstation **share one phone**: payments, QR scans and Ghidra builds without interfering.

Процедуры — ниже, в разделе «Подробности сборки», §4.

Procedures are in **Build notes §4** below.

---

## Измеренное энергопотребление / Measured power profile

Прямое чтение с интерфейса батареи (8300 мА·ч, здоровье 100%):

Read directly from the battery interface (8300 mAh, 100% health):

| Сценарий / Scenario | Ток / Current | Мощность / Power | Оценка работы / Runtime est. |
|---|---|---|---|
| Глубокий простой (агент в памяти, экран выключен) / Deep idle | 250–650 мкА | 1–3 мВт | недели / weeks |
| Активная сессия AI (оркестрация + сеть) / Active AI session | ~400–600 мА | 1,5–2,5 Вт | 3–5 ч |
| Полная нагрузка одного ядра (сборка/анализ) / Single-core full load | ~900 мА | ~4 Вт | — |
| Тяжёлый анализ Ghidra (многоядерная JVM) / Ghidra heavy analysis | — | 4–6 Вт | ~1,5 ч |

**Главное / Key takeaways:**

- **Энергетическое преимущество этой формы: простаивающий агент стоит милливатты.** Процесс агента жив, но ничего не делает — телефон возвращается к своей базовой линии глубокого простоя и не ест больше обычного / The form factor's power advantage: a resident-but-idle agent costs milliwatts — the phone returns to deep-idle baseline, no more drain than a stock phone
- **Тяжёлая мощность — только для тяжёлой работы.** Ghidra и сборки — это заходы примерно на 1,5 часа: «режим рабочей станции», подключил питание, доделал, вышел. Не постоянное состояние / Heavy power only for heavy work: Ghidra/compile jobs last ~1.5 h bursts — workstation mode, plug in, finish, exit; not a persistent state
- Смешанное повседневное использование (сессии AI + простой) спокойно держит полный день. При длительном тяжёлом анализе — внешнее питание / Mixed daily usage lasts a full day with ease; sustained heavy analysis wants external power

---

## Цена (честно) / The costs (honest)

- **До настройки сосуществования** часть финансовых приложений может не запускаться. Три решения из §4 существуют именно для этого; после них они работают нормально — но результат зависит от модели, версии ОС и версии приложения. **Проверяйте сами**, не заменяйте повседневный аппарат непроверенным / **Before coexistence tuning**, some finance apps may refuse to start. Once §4 is done they work normally — but results vary. **Verify yourself.**
- Обслуживание ваше: совместимость ядра, управление зависимостями, возврат памяти / Maintenance is yours: kernel compatibility, dependency governance, memory reclamation
- Случай редкий — ответов на StackOverflow нет, всё разбираете сами / Rarity means no StackOverflow answers — you debug everything yourself
- **Это устройство может превратиться в кирпич.** Не трогайте основной телефон, а на запасном заранее пройдите весь путь восстановления сами / **It is a device that can brick.** Keep it off your daily driver, and rehearse the recovery chain on the spare unit first

---

## Порядок сборки / Build walkthrough

От нуля до единицы. Каждый шаг — публичное знание; трудное — дисциплина интеграции.

Zero to one. Every step is public knowledge; the hard part is integration discipline.

1. **Слой модулей на хосте / Host-side module layer** — установите два основных модуля в менеджере: менеджер жизненного цикла chroot и мост хоста для этой конфигурации
   ![Менеджер модулей: chroot и мост](docs/screenshots/01-module-manager.jpg)
2. **Жизненный цикл chroot / chroot lifecycle** — отдельное приложение управляет запуском, остановкой и резервированием; журналы монтирования и пространств имён выводятся в реальном времени, автозапуск — один флажок
   ![Приложение менеджера Ubuntu chroot](docs/screenshots/02-ubuntu-chroot-manager.jpg)
3. **Настройка сосуществования / Host coexistence tuning** — три рычага выше (разделённый путь данных, мост авторизации, автозапуск службы)
   Tune the three coexistence levers (separated data path, dedicated auth bridge, service autostart — see above)
4. **Тест на виртуальном дисплее / Virtual display for testing** — целевое приложение поднимается на изолированном втором экране; основной экран остаётся вашим
   ![Веб-интерфейс с панелью виртуального дисплея](docs/screenshots/04-web-ui-virtual-display.jpg)
5. **Хост остаётся обычным телефоном / The host stays a daily phone** — лончер, повседневные приложения, мониторинг на месте, AI живёт капсулой в строке состояния
   ![Главный экран хоста с капсулой состояния](docs/screenshots/11-host-home-a.jpg)
6. **Рабочее место в браузере / Browser-based workbench** — откройте веб-консоль агента в браузере телефона: задания, файлы, сессии на одной странице
   ![Стартовый экран веб-интерфейса](docs/screenshots/03-web-ui-start.jpg)
7. **Подключение моделей / Model onboarding** — настройте несколько провайдеров (включая локальный шлюз), любую модель можно сменить
   ![Настройки провайдеров моделей](docs/screenshots/08-model-providers.jpg)
8. **Работа сессий / Sessions in flight** — статистика контекста, обзор парка агентов, палитра команд, магазин плагинов, загрузка инструментов по требованию
   ![Палитра команд](docs/screenshots/10-command-palette.jpg)
   ![Статистика контекста](docs/screenshots/05-context-stats.jpg)
   ![Обзор парка агентов](docs/screenshots/06-agent-fleet.jpg)
   ![Магазин плагинов](docs/screenshots/07-plugin-market.jpg)
   ![Инструменты по требованию](docs/screenshots/09-lazy-toolbox.jpg)

---

## Полная процедура развёртывания / Full deployment walkthrough

Это путь от нуля до единицы в исполнимом виде: от прошивки первого модуля до последней команды приёмки. У каждого шага есть команда проверки — **не переходите к следующему, пока не проходит предыдущий.**

> **Сразу о границах документа.** Ниже — **примерный ход**, а не посимвольно воспроизводимый скрипт установки. Имена модулей, пакетов, порты, пути и способ автозапуска — это выбор данного устройства: другая модель, другая сборка ОС или другие предпочтения всё меняют. **Этого хода достаточно, чтобы воспроизвести ту же форму; но он не примет за вас каждое решение.** В каждом разделе помечено, что заменяемо.
>
> **Read this first.** What follows is a **rough flow**, not a character-for-character install script.

This is the zero-to-one executable path: from flashing the first module to the final acceptance command. Every step has a verification command — **do not move on until the previous one passes.**

### Порядок важен / The order matters

```
Шаг 0    запасной аппарат + отрепетированный путь восстановления
Шаг 0.5  тест доступности сети (если не проходит — зеркала или офлайн)
Шаг 1    модуль хоста: контейнер chroot
Шаг 2    внутри chroot: Node.js 22
Шаг 3    внутри chroot: сам DSH
Шаг 4    плагины DSH: локальная авторизация → память
Шаг 5    модуль хоста: AI Mobile Use (плитка + капсула + виртуальный дисплей)
Шаг 6    автозапуск: связать всё это с загрузкой
Шаг 7    настройка сосуществования (см. §4)
Шаг 8    чек-лист приёмки
```

**Почему такой порядок**: шаги 1–4 касаются только внутренностей chroot — ошибка там оставляет хост нетронутым, и всё можно снести целиком. С шага 5 вы начинаете трогать службы и точки входа хоста, где ошибки задевают устройство целиком. **Разложите риск по слоям: сначала то, что легко откатить.**

**Why this order**: steps 1–4 touch only the inside of the chroot — mistakes leave the host untouched. From step 5 you touch host-side services and entry points. **Layer the risk.**

---

### Предварительно · сеть и источники зависимостей / Prerequisite · network and dependency sources

**Прочитайте до шага 1.** Развёртывание скачивает с трёх видов хостов, и доступность сильно различается между сетями — одна и та же команда, занимающая десять секунд на одной машине, на другой уходит в таймаут. Сначала убедитесь, что можете скачать, потом устанавливайте.

| Что / What | Адрес по умолчанию / Default | Для чего / Used for |
|---|---|---|
| Бинарник Node.js | `nodejs.org/dist` | шаг 2 |
| DSH и плагины | `registry.npmjs.org` | шаги 3–4 |
| Репозитории модулей и Releases | `github.com` | шаги 1, 5 |

**Сначала измерьте, не угадывайте**

```sh
for u in https://nodejs.org/dist/ https://registry.npmjs.org/ https://github.com; do
  printf "%-32s " "$u"
  curl -s -o /dev/null -m 10 -w "%{http_code} %{time_total}s\n" "$u"
done
```

Как читать:

- **`200` меньше 2 с** — прямое соединение работает, идите по умолчанию
- **`200` больше 10 с** — работает, но медленно; без зеркала поймаете таймауты посреди установки
- **`000` или таймаут** — здесь недоступно, меняйте именно этот источник
- Всем трём работать **не обязательно**; меняйте только те, что упали

---

#### Зеркала Node.js / Node.js mirrors

Официальный хост недоступен или медленный? Используйте зеркало. Это публичные зеркала с дословными копиями официальных файлов релиза Node.

| Зеркало / Mirror | Базовый URL / Base URL |
|---|---|
| Aliyun | `https://mirrors.aliyun.com/nodejs-release/` |
| Huawei Cloud | `https://mirrors.huaweicloud.com/nodejs/` |
| Tencent Cloud | `https://mirrors.cloud.tencent.com/nodejs-release/` |
| Tsinghua TUNA | `https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/` |
| npmmirror | `https://npmmirror.com/mirrors/node/` |

Замените весь префикс на базу зеркала; путь и имя файла оставьте идентичными.

**`curl` обязан нести `-L`.** Некоторые зеркала (в том числе npmmirror) отвечают 302 на реальный файл; без `-L` вы получите страницу перенаправления в несколько сотен байт, а распаковка позже упадёт с «это не корректный xz-файл» — ошибка, указывающая куда угодно, кроме настоящей причины.

```sh
curl -fL -o node.tar.xz "https://<база-зеркала>/v22.19.0/node-v22.19.0-linux-arm64.tar.xz"
```

**Скорость зеркал различается в разы** — не берите первое из списка. Измерьте все в один момент и выберите быстрейшее:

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

Тест берёт только первые 100 КБ (`--range`), поэтому отвечает за секунды и не жжёт трафик. При `--range` ожидаемый статус — **`206`** (частичное содержимое), а не `200`; `206` и малое время означают здоровое зеркало.

Ориентиры на момент написания: все четыре зеркала отдали первые 100 КБ за 0,2–0,5 с, а полные 30 МБ качались 6–11 с — **быстрый первый пакет не значит быстрый файл целиком**, смотрите оба показателя.

```sh
# официально / official
https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
# зеркало (пример TUNA) / mirror (TUNA example)
https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
```

**Всегда проверяйте после скачивания.** Зеркала могут отставать или синхронизироваться с ошибкой; хеш — самая дешёвая проверка:

```sh
curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/v22.19.0/SHASUMS256.txt -o SHASUMS256.txt
grep "linux-arm64.tar.xz" SHASUMS256.txt
sha256sum node-v22.19.0-linux-arm64.tar.xz
```

Два хеша должны совпасть **посимвольно**. Не совпало — скачайте заново; снова не совпало — смените зеркало. Не продолжайте с бинарником, в котором не уверены.

---

#### npm: смена реестра / npm: switching registry

`npm i -g @deepseek-ai/dsh` использует `registry.npmjs.org`. Если медленно или закрыто, направьте npm на более быстрый публичный реестр:

```sh
# разово, только для этой команды / one-off
npm i -g @deepseek-ai/dsh --registry=https://registry.npmmirror.com

# или глобально / or global
npm config set registry https://registry.npmmirror.com
```

Проверить текущее значение / check:

```sh
npm config get registry
```

**После установки верните официальный реестр** — иначе все дальнейшие операции npm пойдут через зеркало и могут отставать от апстрима:

```sh
npm config set registry https://registry.npmjs.org
```

**Режим зеркала должен покрывать и `npx`, и `dsh plugin add`**, иначе получится полусобранное состояние: пакет на месте, а плагины не скачиваются:

```sh
export npm_config_registry=https://registry.npmmirror.com
dsh plugin add dsh-mnemon
unset npm_config_registry
```

---

#### GitHub: скачивание модулей / GitHub module downloads

Zip модулей лежат в Releases. Скорость сильно зависит от сети; типичный симптом — **страница открывается, а файл ползёт десятками КБ/с**.

Порядок попыток:

1. **Попробуйте в другое время** — скорость сильно зависит от часа
2. **Используйте прямую ссылку на ассет Release**, а не веб-кнопку
3. **Скачайте на доступной машине и перенесите** — следующий раздел
4. Если не помогает — проблема в пути; **закончите установку офлайн** и не застревайте здесь

---

#### Офлайн-развёртывание / Offline deployment

Самый надёжный путь и **единственный, не зависящий от сети телефона**. Используйте, когда у телефона нет интернета, трафик лимитирован или повторяются таймауты.

Подход: скачать всё три на подключённой машине и одним разом перекинуть на телефон.

**На подключённой машине:**

```sh
mkdir ai-host-offline && cd ai-host-offline

# 1) бинарник Node.js + список контрольных сумм
curl -fLO https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz
curl -fLO https://nodejs.org/dist/v22.19.0/SHASUMS256.txt
sha256sum -c --ignore-missing SHASUMS256.txt

# 2) DSH как tgz, чтобы телефон не разрешал дерево зависимостей
npm pack @deepseek-ai/dsh
```

**Перекинуть на телефон:**

```sh
adb push ai-host-offline /data/local/tmp/
```

Или скопируйте через файловый менеджер в `/sdcard/Download/` и достаньте изнутри chroot — здесь `/sdcard` примонтирован bind'ом внутрь chroot, видно с обеих сторон.

**Установка на телефоне:**

```sh
mkdir -p /opt && tar -xJf /data/local/tmp/ai-host-offline/node-v22.19.0-linux-arm64.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm

npm i -g --offline /data/local/tmp/ai-host-offline/deepseek-ai-dsh-*.tgz
```

**Две оговорки об офлайн-пути:**

- `npm pack` даёт tgz **только этого пакета**, без дерева зависимостей. Упакуйте зависимости тоже или перенесите весь `node_modules`
- Офлайн-установка — это **версия на день упаковки**. Для обновления процедуру надо повторить. Именно поэтому онлайн предпочтительнее, когда работает

---

#### Что ещё застревает / Other things that stall

**Рассинхрон часов ломает HTTPS сразу.** Проверка сертификата зависит от системного времени; только что поднятый chroot может отставать, и симптом — «все https-запросы падают без причины»:

```sh
date -u                          # текущее UTC
```

**Планируйте место с запасом, а не по размерам загрузок.** Распаковка rootfs + Node + кэш npm + зависимости DSH занимают куда больше, чем размеры файлов:

```sh
df -h /data /opt
```

Держите **минимум 2 ГБ** свободными. Типичный симптом нехватки места — сбой посреди распаковки, причём сообщение на диск не указывает.

**Всё, что похоже на компиляцию, — от розетки.** Установка зависимостей, распаковка больших деревьев и первичная индексация тянут энергию постоянно; обрыв посередине оставляет полузаписанный каталог.

**SELinux и права монтирования**: bind-монтированный `/sdcard` внутри chroot часто имеет неожиданные права, и это выглядит как «файл есть, но не читается»:

```sh
ls -ld /sdcard /data/local/tmp
id
```

Если сомневаетесь, складывайте временные файлы в `/data/local/tmp` (записывается с хоста и доступно из chroot), а не в `/sdcard`.

**Кэш npm тихо съедает гигабайты.** Чистите при нехватке места — но **никогда посреди установки**:

```sh
npm cache clean --force          # только после того, как всё установлено
du -sh ~/.npm
```

---

#### Резюме в три строки / Three-line summary

1. **Сначала прогоните тест доступности**; меняйте только упавший источник
2. **Проверяйте хеши при смене зеркал** — удобство не стоит непроверенного бинарника
3. **Не получается — уходите в офлайн**: разделить скачивание и установку быстрее, чем бороться с таймаутами

### Шаг 1 · модуль-контейнер chroot / Step 1 · the chroot container module

**Что**: Magisk/KernelSU-модуль, который распаковывает и поднимает полноценный Ubuntu chroot на ARM64 Android. На этом устройстве используется [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android) (id модуля `auto_ubuntu`, в комплекте rootfs Ubuntu 26.04 ARM64).

**What**: a Magisk/KernelSU module that unpacks and boots a full Ubuntu chroot on ARM64 Android. This device uses [`FLYCOM-E/Ubuntu-For-Android`](https://github.com/FLYCOM-E/Ubuntu-For-Android).

> Внимание: репозиторий **не объявляет лицензию** (на GitHub — no license). Отсутствие лицензии по умолчанию означает все права сохранены, то есть строго говоря — только личное использование. Перед распространением свяжитесь с автором.
>
> Note: this repository **declares no license**. Contact the author before redistributing.

**Установка**:

1. Скачайте zip модуля со страницы Releases (или `git clone` и запакуйте каталог).
2. В менеджере модулей выберите «установить из файла» и укажите zip.
3. **Не перезагружайтесь.** Скрипт установки делает ровно одно: распаковывает rootfs по жёстко заданному в модуле пути.
4. Откройте терминал, получите `su` и запустите лаунчер (здесь — `Ubuntu`). Первый запрос — `Login:`, входите как `root`.

```sh
su
Ubuntu
# Login: root
```

**Проверка**:

```sh
mount | grep -c "chroot\|Ubuntu"
cat /proc/mounts | grep -E "(dev|proc|sys).*(Ubuntu|chroot)"
```

Если `/dev`, `/proc` и `/sys` примонтированы bind'ом в каталог chroot — поднялось. Нет — не поднялось.

**Ловушка на этом шаге**

Лаунчер **жёстко задаёт** путь rootfs (`/data/Ubuntu`); файл `PATH` в каталоге модуля читается только при установке. То есть:

- чтобы сменить расположение, правьте переменную в лаунчере, а не файл `PATH` (или действуйте по §4.1 — перенос/симлинк)
- перед правкой прогоните `grep -rn` и перечислите **все** места с жёстко заданным путём

```sh
# посмотрите, кто жёстко задаёт путь, прежде чем трогать
grep -rn "/data/Ubuntu" /data/adb/modules/*/system/bin/ /data/adb/service.d/ 2>/dev/null
```

**Сначала запустите, потом переносите.** Никогда не меняйте путь при первом развёртывании — когда одновременно есть «не стартует» и «путь изменён», отладка превращается в мучение.

**Get it running before you relocate it.** Never change the path during the first deployment.

---

### Шаг 2 · Node.js внутри chroot / Step 2 · Node.js inside the chroot

DSH требует Node.js 22. Пакет Node из дистрибутива внутри chroot обычно сильно старше — не играйте в лотерею с `apt install nodejs`.

DSH requires Node.js 22. The distro package inside a chroot is usually far older — do not gamble on `apt install nodejs`.

```sh
# внутри chroot
uname -m                       # должно быть aarch64
apt update && apt install -y curl xz-utils
curl -fsSL https://nodejs.org/dist/v22.19.0/node-v22.19.0-linux-arm64.tar.xz -o /tmp/node.tar.xz
mkdir -p /opt && tar -xJf /tmp/node.tar.xz -C /opt
ln -sf /opt/node-v22.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -sf /opt/node-v22.19.0-linux-arm64/bin/npm  /usr/local/bin/npm
```

**Проверка**:

```sh
node -v     # должно напечатать v22.x
npm -v
```

**Если glibc в chroot старый**

Официальные бинарники Node 22 требуют сравнительно свежий glibc. Если `node -v` падает с `GLIBC_2.xx not found`:

```sh
ldd --version | head -1        # посмотрите текущий glibc
```

Если версия ниже требуемой — два пути: взять сборку Node, совместимую с glibc, или обновить дистрибутив внутри chroot (здесь Ubuntu 26.04, её glibc достаточно свежая). **Не замазывайте случайными сторонними сборками** — при несовпадении версий отладка тяжелее, чем при чистой установке.

If `node -v` fails with `GLIBC_2.xx not found`, use a glibc-compatible build or upgrade the distro inside the chroot.

---

### Шаг 3 · развёртывание DSH / Step 3 · deploy DSH

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

Все три флага обязательны:

- `--profile web` — подгружает набор плагинов веб-интерфейса
- `--port 3080` — фиксированный порт; плитка, капсула и сторожевой процесс ищут именно 3080
- `--no-open` — **без него запуск встаёт на попытке открыть браузер, которого внутри chroot нет. Процесс живёт, но никогда не занимает порт**

All three flags are required. Without `--no-open` the startup blocks trying to launch a browser that does not exist inside the chroot.

**Сначала запустите вручную.** При ручном запуске видно весь вывод и сразу ясно, на каком шаге отказ. Отдавать службе — только на шаге 6.

**Run it by hand first.** Manual runs print everything.

**Проверка** (второй терминал chroot):

```sh
ss -ltnp | grep 3080
# ожидается: LISTEN 127.0.0.1:3080  users:(("node",...))
curl -sI http://127.0.0.1:3080 | head -1
```

**Оставьте на `127.0.0.1` — это правильно.** Не добавляйте `--host 0.0.0.0` ради «доступа снаружи»: это выносит управление агентом устройства в LAN, и любой в той же подсети сможет им управлять.

**Leave it on `127.0.0.1`.** Do not add `--host 0.0.0.0`.

---

### Шаг 4 · два плагина / Step 4 · two plugins

В веб-консоли откройте магазин плагинов и ставьте по порядку:

**① локальная авторизация / local no-auth**

```sh
dsh plugin add github:zhj9709/dsh-local-no-auth
```

Эффект: пока привязка к `127.0.0.1`, вход в консоль идёт без повторной аутентификации.

**Единственное и обязательное условие: только loopback.** В день, когда привяжете что-то кроме `127.0.0.1`, первым делом снимите его — иначе порт 3080 не требует учётных данных ни от кого.

**Its one and only precondition: loopback only.**

**② память / memory**

```sh
dsh plugin add dsh-mnemon
```

Эффект: трёхуровневая память — уровень рантайма, внедряемый каждый ход (около 10 КБ), уровень документов по требованию и долговременный уровень с семантическим отзывом.

**Перезапустите DSH после установки** — обоим нужна свежая загрузка.

**Две проверки**:

```sh
dsh plugin list | grep -E "no-auth|mnemon"
```

Второе командой не проверить. **Откройте новую сессию и спросите о решении, принятом на прошлой неделе.** Ответила — уровень памяти работает.

**Второй плагин несравнимо важнее первого.** Пропуск авторизации экономит десять секунд; память решает, есть ли у агента непрерывность. Без неё это умный чат, каждый раз начинающий с нуля. Поэтому он идёт раньше выбора модели.

**The second matters far more than the first.** No-auth saves ten seconds; memory decides whether the agent has continuity at all.

---

### Шаг 5 · модуль AI Mobile Use / Step 5 · the AI Mobile Use module

**Что**: модуль `agent_mobile_use_0.8.6_fluidcloud` (пакет `com.agent.mobileuse`), источник — [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android) (MIT).

**What**: module `agent_mobile_use_0.8.6_fluidcloud` (package `com.agent.mobileuse`), upstream [`guzhou079-arch/deepseek-harness-android`](https://github.com/guzhou079-arch/deepseek-harness-android) (MIT).

Делает три вещи; без любой из них форма неполна:

| Возможность / Capability | Компонент / Component | Что видно / What you see |
|---|---|---|
| Плитка / tile entry | плитка быстрых настроек | одно нажатие в центре управления открывает консоль |
| Капсула состояния / status capsule | `GlowService` + рендер капсулы | постоянна в строке состояния, нажатие разворачивает карточку |
| Виртуальный дисплей / virtual display | `vd_server` | агент работает на втором экране; основной остаётся вам |

**Установка**:

1. Менеджер модулей → «установить из файла» → выбрать zip.
2. **Не перезагружайтесь сразу.** Запустите службу вручную один раз и убедитесь, что она работает:

```sh
su -c 'am start-service com.agent.mobileuse/.GlowService' 2>&1 | head -3
```

3. Только когда служба числится запущенной, добавьте плитку в настройках.

**Ловушка: перезагрузка сразу после установки может застать незавершённую инициализацию первого запуска.** Порядок: установка → ручной запуск → проверка → перезагрузка.

**The trap: rebooting right after install can hit an unfinished first-run init.**

**Проверка**:

```sh
dumpsys activity services com.agent.mobileuse | grep -c "ServiceRecord"
```

Больше нуля — служба зарегистрировалась.

---

### Шаг 6 · автозапуск / Step 6 · wire it into boot

К этому моменту все три части работают вручную — но **одна перезагрузка стирает всё**. Этот шаг связывает их.

**Скрипт живёт на стороне хоста, никогда внутри chroot.** Демон внутри chroot умирает вместе с пространством имён монтирования и уносит `/dev` (см. §5).

**It goes on the host side, never inside the chroot.** A daemon inside the chroot dies with the mount namespace and takes `/dev` with it.

```sh
# /data/adb/service.d/start-ai-host.sh
#!/system/bin/sh

ROOTFS="/data/Ubuntu"          # должен совпадать с реальным путём из шага 1
DSH_PORT=3080

log() { echo "[$(date '+%F %T')] $*" >> /data/local/tmp/ai-host.log; }

# ждём, пока chroot действительно смонтируется — не ставим на sleep
i=0
while [ $i -lt 60 ]; do
  [ -d "$ROOTFS/usr/bin" ] && grep -q "$ROOTFS/proc" /proc/mounts && break
  i=$((i+1)); sleep 2
done

# идемпотентность: если dsh уже работает, второй не запускаем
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

**Три жёстких требования** (§5 раскрывает; повторяю, потому что этот скрипт ломают постоянно):

1. **Идемпотентность** — сначала проверка живучести, иначе два dsh дерутся за 3080
2. **Самостоятельное ожидание** — при загрузке chroot ещё не смонтирован; `sleep 5` — это ставка
3. **Свои журналы с ротацией** — месяц без присмотра заполнит раздел

**Проверка (на этом шаге нужна перезагрузка)**:

```sh
reboot
# через минуту подключитесь заново:
ss -ltnp | grep 3080
cat /data/local/tmp/ai-host.log
```

В журнале `dsh started`, порт слушается — автозапуск работает.

**Важная ловушка: `service.d` выполняет только `*.sh` верхнего уровня.** Скрипты в подкаталогах не выполняются никогда. Аккуратный подкаталог — аккуратный способ никогда не запуститься.

**Critical: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run.**

---

### Шаги 7–8 / Steps 7–8

Настройка сосуществования — §4, чек-лист приёмки — §6. Только после обоих устройство готово быть повседневным телефоном.

Coexistence tuning is §4, the acceptance checklist is §6. Both done, and the device is ready to be a daily phone.

---

### Проверка одной командой / One-shot check

Когда всё установлено, запустите это, чтобы увидеть, держится ли цепочка целиком:

```sh
echo "=== chroot ==="        ; grep -c "$ROOTFS" /proc/mounts
echo "=== node ==="          ; nsenter -t 1 -m -- chroot "$ROOTFS" /usr/local/bin/node -v 2>/dev/null
echo "=== dsh слушает ==="    ; ss -ltnp 2>/dev/null | grep 3080
echo "=== dsh процесс ==="    ; ps -A 2>/dev/null | grep -c "[d]sh --profile"
echo "=== mobileuse ==="     ; dumpsys activity services com.agent.mobileuse 2>/dev/null | grep -c ServiceRecord
echo "=== автозапуск ==="     ; ls -l /data/adb/service.d/*.sh 2>/dev/null
```

Шесть строк с осмысленным выводом — цепочка собрана. Пустая строка отправляет вас назад к соответствующему шагу.

Six lines, all with sensible output, means the chain is wired.

---
## Подробности сборки / Build notes

Восемь шагов выше — скелет. Здесь то, на чём люди реально застревают. **Раздел 0 — до всего остального.**

> **Выше — инструкция, здесь — обоснование.** Где именно рвётся и почему компромиссы такие.
>
> **The walkthrough above is the manual; this section is the reasoning.**

The eight steps above are the skeleton. This section covers where people actually get stuck — and section 0 comes before all of it.

### 0. Собирайте на запасном — потом он станет основным / Build on a spare — then it becomes the daily phone

Сразу о цели: **если довести до конца, получится стабильный, безопасный аппарат, пригодный как основной повседневный телефон.** Платежи, QR-коды, банк, контакты, переписка — всё на том телефоне, который вы носите с собой. OnePlus Ace 6T из этой статьи заменил прежний основной аппарат после настройки из §4 и прохождения чек-листа приёмки. Теперь это единственный телефон в работе.

The goal, stated up front: **done properly, this ends as a stable, safe, daily-driver device.**

Но **этап сборки** и **этап эксплуатации** — разные вещи:

- **Этап сборки**: root, модули, правка монтирования, сторожевой процесс — это эксперимент на устройстве, которое может стать кирпичом. Одна ошибка стоит контактов и переписки. Поэтому сборка идёт на запасном, основной не трогаем.
- **Этап эксплуатации**: когда три решения из §4 выполнены и чек-лист приёмки пройден, аппарат возвращается в состояние обычного повседневного телефона. В карман он попадает именно на этом этапе.

The **build phase** and the **run phase** are different things. Build on a spare; ship to daily only after the checklist passes.

**Устройство из этой статьи**: OnePlus Ace 6T использовался как запасной во время сборки и настройки, затем — как повседневный телефон.

Rules before anything else: **this phone is expendable. Do not use your daily driver.**

If the plan involves root, kernel modules, mount tampering, and a resident watchdog process, you are experimenting on a device that can brick. One bad agent action, one misaimed mount repair, one killed zygote, and what you lose is the only phone carrying your contacts, banking apps and chat history.

**Use a spare phone.** The device documented here is a OnePlus Ace 6T kept exclusively as the test unit. The daily driver was never touched.

Конкретно:

- Пройдите весь путь восстановления на запасном телефоне один раз: прошивка, fastboot, вывод из кирпича. Телефон, который вы сами можете восстановить, — запасной; всё остальное — основной аппарат с лишними шагами
- Не кладите туда то, что нельзя потерять: без основного аккаунта, не единственный носитель второго фактора
- Запишите шаги восстановления на бумаге (пакет прошивки, команды fastboot, комбинации клавиш). Искать это перед чёрным экраном вы не захотите

- Walk the whole recovery chain on the spare phone once — flashing, fastboot, unbrick. A phone you can un-brick yourself is a spare phone; anything less is your daily driver with extra steps.
- Never put anything you cannot lose on it: no primary account, not the sole second-factor device.
- Write the recovery steps down before you start. You will not be in the mood to search for them while staring at a black screen.

**Устройство из этой статьи / The device documented here**

| Пункт / Item | Значение / Value |
|---|---|
| Модель / Model | **OnePlus Ace 6T** |
| Роль / Role | **запасной, выделенный тестовый аппарат** — без повседневной связи и платежей / **spare unit, dedicated test device** |
| ОС / OS | ColorOS (семейство OPPO / OPPO family) |
| Root | семейство KernelSU (ветка SukiSU), на уровне ядра / KernelSU family (SukiSU branch), kernel level |

**Другие бренды: адаптируйте, не копируйте / Other brands: adapt, don't copy**

Реализация здесь привязана к трём вещам семейства OPPO. На другом аппарате меняются все три.

The specifics here bind to three things that are OPPO-family. On another brand all three change:

| Возможность / Capability | OPPO (здесь) | Другие бренды / Other brands |
|---|---|---|
| Капсула в строке состояния / status capsule | Fluid Cloud | Xiaomi/Redmi — Focus Notifications; vivo/iQOO — Atomic Notifications; Huawei/Honor — Live Window; Samsung — Now Bar. **API разные, общего слоя нет** / Different APIs, no common layer |
| Менеджер модулей / module manager | семейство KernelSU (совместимо с SukiSU / ReSukiSU / APatch) | Magisk — те же команды, но другие пути и политики SELinux; часть кастомных прошивок отключает `service.d` / Magisk uses the same commands but different paths and SELinux policy; some custom ROMs disable `service.d` |
| Момент автозапуска / autostart timing | `service.d` ядра, выполняется рано | у части аппаратов добавлен порядок перекрытия служб вендора — точку проверяйте на железе / some devices add vendor service override ordering — verify on hardware |

**Как адаптировать / How to adapt**

Не ищите универсальное руководство, его нет. Проверяйте по порядку на целевом аппарате:

Do not hunt for a generic guide — there is none. Probe in this order:

1. **Можно ли вообще получить root** — открыт ли исходник ядра, есть ли готовая сборка GKI или сторонняя. Если нет — не начинайте / **Can it be rooted at all?** Is the model's kernel source available, is there an existing GKI or third-party kernel build. If not, stop.
2. **Можно ли перехватить капсулу** — посмотрите структуру одного уведомления-капсулы и проверьте, может ли стороннее приложение зарегистрировать свою. Если нет — откатитесь к «плитка + веб-консоль», теряете одну точку входа, не всю систему / **Can the capsule be taken over?** If not, drop to tile + web console.
3. **Работает ли автозапуск** — если `service.d` не срабатывает, переходите на аналог `init.d` или на приложение с foreground-службой (ценой батареи и сложности живучести) / **Does autostart work?** If `service.d` does nothing, move to an `init.d` equivalent, or fall back to a foreground service app.

**Не выкручивайте аппарат, чтобы «как в этой статье».** Плитка открывает консоль, браузер достаёт 3080, новая сессия помнит решения прошлой недели — эти три вещи работают, значит конфигурация состоялась. Называется капсула Fluid Cloud или нет — на суть не влияет.

**Do not contort the device to match this document.** Tile opens the console, browser reaches 3080, a new session remembers last week's decisions — those three working is the form factor.

### 1. Два модуля на хосте / Two host-side modules

Этому слою нужны два компонента с непересекающимися задачами.

This layer needs two components, with non-overlapping jobs:

| Компонент / Component | Источник / Upstream | Роль / Role |
|---|---|---|
| **Ubuntu Chroot** v4.x | установка из менеджера модулей / module manager | полный ARM64 Linux userspace; запуск/остановка/резервирование/автозапуск / full ARM64 Linux userspace; start/stop/backup/boot autostart |
| **AI Mobile Use** (`agent_mobile_use_0.8.6_fluidcloud`) | `guzhou079-arch/deepseek-harness-android` (содержит vd_server, GlowService, ToolMain) | веб-консоль как служба + плитка + капсула состояния + виртуальный дисплей / console-as-a-service, tile entry, status capsule, virtual display |

Имя пакета — `com.agent.mobileuse`, файл модуля — `agent_mobile_use_0.8.6_fluidcloud`. Имя каталога в менеджере зависит от того, кто собирал пакет: на этом устройстве он переименован в `harness_fluid_cloud_unified`, поэтому `MODDIR` в скрипте сторожевого процесса должен соответствовать, иначе восстановление шаблона молча провалится.

The package name is `com.agent.mobileuse`; the module file is `agent_mobile_use_0.8.6_fluidcloud`. The directory name depends on whoever packaged it — on this device it was renamed to `harness_fluid_cloud_unified`, so `MODDIR` must follow it or template restoration silently fails.

Три точки входа / Three entry points:

- **Плитка быстрых настроек / Quick-setting tile** — одно нажатие в центре управления открывает консоль / one tap in the control centre opens the console
- **Капсула в строке состояния / Status-bar capsule** — постоянный статус службы, нажатие открывает; во время работы агента всплывает карточка ответа с прокруткой / persistent service state, tap to open; a paged reply card surfaces while the agent works
- **Виртуальный дисплей / Virtual display** — агент управляет целевыми приложениями на изолированном втором экране; основной экран остаётся вам / the agent drives target apps on an isolated secondary display; your main screen stays yours

**Они ставятся вместе и запускаются вместе.** chroot владеет userspace, оболочка — точками входа и порядком запуска. По отдельности каждая половина сломана.

**They ship together.** chroot owns the userspace; the shell owns entry points and launch ordering. Either one alone is broken.

Здесь upstream доработан. На этом устройстве `com.agent.mobileuse` — **инфраструктура взаимодействия**: сторожевой процесс, su-мост, веб-окно, капсула, виртуальный диск — всё его; поэтому случайный перехват экрана — проектное поведение, а не баг. Обратная сторона столь же важна: **агент не должен захватывать основной экран через adb или специальные возможности.** Первое — действие самого компонента хоста, второе — выход агента за границы.

The upstream has been modified here. On this device `com.agent.mobileuse` is the **interaction infrastructure**: watchdog, su bridge, web window, capsule, virtual disk all belong to it, so occasional screen takeover is by design, not a bug. The flip side: **the agent must never grab the main screen via adb or accessibility.**

### 2. Установка DSH внутри chroot / Installing DSH inside the chroot

Когда chroot поднят, установите внутри Node.js 22, затем:

With the chroot up, install Node.js 22 inside it, then:

```sh
npm i -g @deepseek-ai/dsh
dsh --profile web --port 3080 --no-open
```

`--no-open` не опция. Внутри телефонного chroot нет браузера по умолчанию, который можно запустить; без этого флага запуск встаёт на попытке его открыть.

`--no-open` is not optional. There is no default browser to launch from inside a phone chroot; without it, startup blocks on the attempt.

Консоль слушает только `127.0.0.1`. Открывайте в браузере самого телефона `http://127.0.0.1:3080` или входите напрямую через плитку или капсулу.

The console binds to `127.0.0.1` only. Reach it from the phone's own browser, or straight through the tile or capsule.

### 3. Два плагина, которые ставят первыми / Two plugins to install first

| Плагин / Plugin | Назначение / Purpose |
|---|---|
| **dsh-local-no-auth** | пропуск повторного входа только на loopback / skip repeated login on loopback only |
| **dsh-mnemon** | трёхуровневая память: инъекция в рантайме → документы → долговременное хранилище / three-tier memory |

**dsh-local-no-auth имеет смысл только пока привязка к `127.0.0.1`.** В день, когда включите публичную привязку, сначала отключите его — иначе кто угодно в той же подсети сможет управлять вашим агентом.

**dsh-local-no-auth only makes sense while bound to `127.0.0.1`.** The day you enable public binding, disable it first — otherwise anyone on the subnet can drive your agent.

Второй гораздо важнее выбора модели. Именно он решает, помнит ли сегодняшняя сессия то, что вы решили на прошлой неделе. Это самый недооценённый слой здесь и тот, что сильнее всего меняет ощущение от работы.

The second one matters far more than which model you pick. It decides whether today's session still knows what you decided last week. It is the most overlooked layer here, and the one that changes the experience most.

После установки перезапустите `dsh --profile web`. Проверка живучести: в системном промпте новой сессии должен появиться раздел снимка памяти рантайма. Нет — плагин не загружен.

Restart `dsh --profile web` after installing. Liveness check: a new session's system prompt should contain the runtime memory snapshot section.

### 4. Настройка сосуществования / Coexistence tuning

Это первая стена, в которую упираешься.

This is the first wall you hit.

Штатный модуль Ubuntu Chroot рассчитан на «чистую установку»: один фиксированный путь, универсальный набор монтирований, стандартный маршрут авторизации. Для эксперимента на одной машине это нормально. Как только телефон становится **рабочей станцией**, появляются два конфликта.

The stock Ubuntu Chroot module is built for a clean install: one fixed path, one generic mount set, one standard authorization route. Once the phone is a **working station**, two conflicts appear:

- **Обновления модуля против владения данными** — данные лежат внутри каталога модуля и перезаписываются при обновлении; резервную копию не отделить / **Module upgrades vs. data ownership** — data sits inside the module directory and gets overwritten on upgrade
- **Коммерческие приложения с базовой линией целостности** — многие приложения считают «известный путь / известную подпись монтирования / известный артефакт авторизации» базовой линией окружения и отказываются запускаться при несовпадении / **Commodity apps with integrity baselines** — many apps treat known paths and mount signatures as the environment baseline

Другая половина — не «приложения злобствуют», они просто судят по своей базовой линии. Менять можно только свою сторону.

The other half is not "apps being hostile" — they judge by their own baseline. The only side you can change is yours.

#### 4.1 Отделить данные от каталога модуля / Decouple data from the module directory

**Причина**: каталог модуля — это код, `rootfs` — это данные. Вместе они означают: обновление уничтожает данные, резервная копия требует копирования всего модуля, несколько экземпляров невозможны.

**The reason**: the module directory is code; `rootfs` is data. Bundling them means upgrades destroy data, backups require whole-module copies, and multiple instances become impossible.

```sh
# 1) остановите службы — сначала chroot, затем сторожевой процесс, иначе он поднимет chroot обратно
<module-manager> stop

# 2) перенесите rootfs, сохранив владельца и права
mkdir -p /data/ws
mv /data/adb/ubuntu-chroot/rootfs /data/ws/rootfs

# 3) исправьте все жёстко заданные ссылки — это шаг, который пропускают
grep -rn "ubuntu-chroot/rootfs" /data/adb/service.d /data/adb/modules

# 4) запустите и проверьте, что точки монтирования указывают на новый путь
<module-manager> start
mount | grep /data/ws/rootfs
```

**Пропускают именно шаг 3.** Путь есть не только в собственном `chroot.sh` модуля — сторожевой процесс, скрипты автозапуска и скрипты резервирования каждый жёстко задают свою копию. Перед переносом прогоните `grep -rn` по всему. Пропустите одну — служба поднимется с половиной мёртвых функций.

**Step 3 is the one people skip.** The path is not only in the module's own `chroot.sh` — watchdogs, autostart scripts and backup scripts each hardcode their own copy. Miss one and the service comes up with half its features dead.

**Побочный результат**: после переноса рабочие данные больше не лежат в том единственном месте, куда ставят все. Это не дополнительный приём, а естественное следствие разделения путей — вы всё равно переносили ради обслуживаемости, а несовпадение базовой линии просто перестаёт возникать.

**A side effect, not a technique**: after the move, runtime data no longer sits at the one location everyone installs to. You were moving it anyway for maintainability.

**Откат**: `mv` обратно, восстановить пути, перезапустить. Без состояния, обратимо в любой момент.

**Rollback**: `mv` it back, restore the paths, restart. Stateless, reversible at any point.

#### 4.2 Сузить поверхность авторизации / Narrow the authorization surface

**Причина**: универсальный бинарник `su` на хосте — это неаудируемая точка входа в root для любого процесса на устройстве. Любое приложение, нашедшее его, может повысить права, и восстановить, кто именно это сделал, невозможно. С выделенным мостом поверхность авторизации сжимается до одного канала: с журналом, с атрибуцией, с возможностью выключить. Это обычный принцип минимальных привилегий.

**The reason**: a generic `su` binary on the host is an unaudited root entry point for every process on the device — any app that finds it can elevate, and you cannot reconstruct who did. Replace it with a dedicated bridge and the authorization surface collapses to one channel: loggable, attributable, switchable.

| Пункт / Point | Как / How |
|---|---|
| Единый вход / single entry | повышает только мост; универсального `su` в PATH нет / only the bridge elevates; no generic `su` on PATH |
| Доверие к вызывающему / caller trust | мост проверяет вызывающего по имени пакета и подписи / validates callers by package name and signature |
| Полный аудит / full audit | время, вызывающий, команда и результат при каждом повышении / timestamp, caller, command and result per elevation |
| Выключатель / kill switch | один переключатель снимает все повышения, без удаления / one switch cuts all elevation |
| Минимум возможностей / least capability | только нужные действия (выполнить команду, прочитать/записать файл), никогда полная оболочка / expose only needed actions, never a full shell |

На практике: постоянная служба держит root и слушает локальный сокет или только `127.0.0.1`; клиенты вызывают её вместо `su -c`. Сам мост живёт так же, как в §4.3.

In practice: a resident service holds root and listens on a local socket or `127.0.0.1` only; clients call it instead of `su -c`.

**Замечание**: список разрешённых вызывающих — это граница безопасности, а не настройка удобства. Открыть его «для любого вызывающего» — вернуть всю ту поверхность, которую вы только что сузили.

**Note**: the bridge's allowlist is a security boundary, not a convenience setting.

#### 4.3 Автозапуск в режиме службы / Service-mode autostart

**Причина**: ручные нажатия, удержание в foreground и «перезапуск каждые N минут» — это не автозапуск; одна перезагрузка стирает всё. Служебный каталог ядра выполняется раньше всех и не зависит ни от какого приложения.

**The reason**: manual taps, foreground keep-alive and "restart every N minutes" are not autostart — one reboot clears all of it. The kernel's service directory runs earliest.

```sh
# здесь; init выполнит при загрузке, без участия приложений
/data/adb/service.d/<your-name>.sh
chmod 755 /data/adb/service.d/<your-name>.sh
```

Три жёстких требования / Three hard requirements:

1. **Идемпотентность** — проверить живучесть, затем запускать. Что-то уже может работать (запущено вручную или осталось с прошлой загрузки); слепой запуск второй копии даёт два экземпляра, дерущихся за порт / **Idempotent** — check liveness, then start.
2. **Самостоятельное ожидание** — при загрузке chroot ещё не смонтирован. Опрашивайте готовность; никогда `sleep 5` наугад / **Self-waiting** — the chroot is not mounted yet at boot. Poll for readiness.
3. **Свои журналы с ротацией** — месяц без присмотра заполнит раздел / **Self-logging with rotation** — a month unattended will fill the partition.

**Ловушка каталога**: `service.d` выполняет только `*.sh` **верхнего уровня**; скрипты в подкаталогах не выполняются никогда. Аккуратная структура подкаталогов — аккуратный способ никогда не запуститься. Кладите на верхний уровень или оставьте там перенаправляющий скрипт.

**Directory gotcha**: `service.d` executes top-level `*.sh` only; scripts in subdirectories never run.

**Порядок важен**: 4.1 (путь), затем 4.3 (автозапуск), в конце 4.2 (авторизация). Наоборот — и у вас не останется рабочего канала, чтобы править первые два.

**Order matters**: 4.1 (path), then 4.3 (autostart), finally 4.2 (authorization).

**Последствия ваши.** Эти три касаются цепочки загрузки и цепочки авторизации; режим отказа — «не загружается» или «ничего не поднимается». Сначала резервная копия, проверяйте по одному шагу, не меняйте все три сразу.

**You own the consequences.** These three touch the boot chain and the authorization chain. Back up first, verify each step, and do not change all three at once.

### 5. Как реально пишется сторожевой процесс / Writing the watchdog

Живучесть не делается «перезапуском каждые N минут». Сторожевой процесс в этой конфигурации (`bin/watchdog.sh`, host-side guard) уже заплатил за эти уроки.

Keep-alive cannot be "restart it every N minutes". The watchdog in this setup (`bin/watchdog.sh`, host-side guard) has already paid for these lessons:

**Архитектурное правило: ноль демонов внутри chroot.** Автозапуск, живучесть, проверки и починка монтирований выполняются на стороне Android, с входом через `nsenter -t <pid> -m -- chroot <rootfs> /bin/sh -s`. Демон внутри chroot умирает вместе с пространством имён монтирования — и уносит с собой `/dev`.

**Architectural rule: zero daemons inside the chroot.** All autostart, keep-alive, liveness checks and mount repairs run on the Android side, entering via `nsenter`. A daemon living inside the chroot dies with the mount namespace — and takes `/dev` with it.

**Блокировка единственного экземпляра через `mkdir`, никогда через pidfile.** Устаревший pidfile переживает перезагрузку; PID переиспользуется; `kill -0` успешен; следующий экземпляр заключает «уже запущен» и выходит — и ничего ничего не сторожит. `mkdir` атомарен: ровно один процесс может его создать. Захватив просроченную блокировку, `trap` должен удалять только свою — иначе старый экземпляр удалит блокировку нового, и войдёт третий. Три одновременных сторожевых процесса реально случались, каждый поднимал свои службы.

**Single-instance lock via `mkdir`, never a pidfile.** `mkdir` is atomic: exactly one process can create it. When seizing an expired lock, the `trap` must remove only your own lock, or the old instance deletes the new one's and a third one walks in.

**Никогда не проверяйте живучесть голым `pgrep -f`.** Шаблон совпадает с собственным процессом. Читайте `/proc/$pid/cmdline` или используйте скобочный приём `[b]in/watchdog.sh`, чтобы уйти от самосовпадения.

**Never run bare `pgrep -f` for liveness.** The pattern matches its own process. Read `/proc/$pid/cmdline`, or use the `[b]in/watchdog.sh` bracket trick.

**Починка монтирования должна перебирать все пространства имён.** DSH, запущенный вручную из терминала, живёт вне пространства имён holder'а; чинить только holder — не чинить ничего. Проверяйте holder, node, слушающий 3080, и каждый процесс `dsh --profile` — чините нездоровый. Оборачивайте каждый `mount` в `timeout 5`, иначе одно зависшее пространство имён остановит весь цикл проверки.

**Mount repair must walk every namespace.** Wrap each `mount` in `timeout 5`, or one hung namespace freezes the whole sweep.

**Ротируйте свои журналы.** Свыше 512 КБ оставляйте последние 500 строк. Месяц без присмотра заполнит раздел.

**Rotate your own logs.** Above 512 KB keep the last 500 lines.

### 6. Чек-лист приёмки / Acceptance checklist

- плитка открывает консоль одним нажатием, капсула показывает состояние службы / the tile opens the console in one tap; the capsule shows service state
- браузер телефона достаёт `127.0.0.1:3080` без повторной аутентификации / the phone browser reaches 3080 without re-authenticating
- закрыли, открыли новую сессию — решения прошлой недели на месте / close it, open a new session, and last week's decisions come back
- повседневные приложения и сборки внутри chroot сосуществуют, не мешая друг другу / everyday apps and in-chroot builds coexist
- финансовые приложения, которыми пользуетесь, запускаются и работают нормально (проверяйте каждое сами; не проходит — вернитесь к §4) / the finance apps you actually use start and work normally (verify each one yourself; if not, go back to §4)
- десять минут с выключенным экраном — простой возвращается к милливаттам / ten minutes screen-off drops back to milliwatt idle
- выдернули питание, перезагрузили — вся цепочка поднимается без ручных нажатий / unplug, reboot, and the whole chain comes up with no manual taps

---

## FAQ

**Вопрос: почему не ПК? / Why not a PC?**

Свобода формы: не хватает вычислений — оркестрируй, мал экран — подключайся удалённо. Хост в кармане присутствует чаще, чем хост на столе.

Form-factor freedom: orchestrate when compute is short, remote in when the screen is small. The host in your pocket is more often present than the one on your desk.

**Вопрос: чем это отличается от серийных «AI-смартфонов»? / How is this different from commercial "AI phones"?**

У серийных AI — это приданный вендором функциональный модуль: границы возможностей задаёт OTA, память в облаке вендора, остановка сервиса равна амнезии. В этой конфигурации AI — постоянный оператор машины: права системного уровня, память локальная и экспортируемая, жизнь не привязана ни к одному вендору.

Commercial AI phones ship a vendor-stationed feature: capability bounded by OTA, memory in vendor cloud, amnesia on shutdown. In this form factor the AI is the resident operator.

**Вопрос: это воспроизводимо? / Can this be replicated?**

Да. «Порядок сборки» выше — полный путь: слой модулей → chroot → настройка сосуществования → виртуальный дисплей → веб-консоль → подключение моделей. Каждый шаг — публичное знание; трудное — дисциплина интеграции и обслуживания.

Yes. The build walkthrough above is the full path. Every step is public knowledge; the hard part is integration and maintenance discipline.

---

## Измеренные свидетельства / Live evidence

Документация без подтверждений неубедительна, поэтому здесь — живые показания с самой машины. Не схемы, а воспроизводимый вывод команд.

This is documentation, so here are live readings taken from the machine itself — not diagrams, but reproducible command output.

**Момент снятия / Captured**: `2026-12-08T00:32:27+08:00` (Asia/Shanghai)

| Пункт / Item | Значение / Reading | Команда / Command |
|---|---|---|
| Ядро / Kernel | `6.12.38-android16-5-g8c67d4274c0a-ab14275539-4k` | `uname -r` |
| Прослушивание консоли / Console listener | `LISTEN 127.0.0.1:3080  pid=22906 (node)` | `ss -ltnp \| grep 3080` |
| Работа агента / Agent uptime | `PID 22906  ELAPSED 02:55:38  RSS 726884 KB` | `ps -o pid,etime,rss,comm -p 22906` |
| Память хоста / Host memory | `total 15141 MB  used 10336 MB  available 4804 MB` | `free -m` |
| Батарея / Battery | `current_now=406  voltage_now=4250000 µV  capacity=86%  health=Good` | `cat /sys/class/power_supply/battery/*` |
| Накопитель / Storage | `218G total  102G avail  54% used` | `df -h /` |

**Как читать / How to read this:**

- Консоль слушает **только loopback**. Это живой вывод `ss`, а не пример конфигурации: с других устройств в локальной сети порт 3080 недоступен / The console listens on **loopback only**. That is live `ss` output, not a config example.
- RSS агента около 710 МБ, `ELAPSED 02:55:38` — время непрерывной работы. Перезапусков не было, значит цепочка живучести работает / Agent RSS is roughly 710 MB with **02:55:38 of continuous elapsed time** — no mid-run restart.
- `current_now=406` — сырое значение интерфейса; единица (мкА или мА) зависит от реализации ядра. В ватты здесь **не переводится**: выдуманное число хуже отсутствующего. Запустите ту же команду на своём аппарате и сравните / `current_now=406` is a raw interface value; its unit varies by kernel implementation. This document does **not** convert it to watts.
- `capacity=86% / health=Good` описывает здоровье самой батареи и ничего не говорит о состоянии ПО / describes battery health only.

**Как воспроизвести / Reproducing this.** Каждая строка выполняется на вашем аппарате. Числа не совпадут (модель, нагрузка, износ батареи), но **форма** должна совпасть: 3080 только на loopback, процесс агента в памяти, непрерывные показания батареи, запас накопителя. Если форма не сходится — где-то цепочка не собрана.

Every row above runs on your own device. Your numbers will differ — model, load, battery age — but the **shape** should match. If the shape is wrong, something in the chain is not wired.

**О том, «настоящее ли это» / On whether this is real.** Доказывать скриншотами я не стану: изображения правят, текст сочиняют. Способ проверки ровно один — **собрать это на своём аппарате**. Таблица выше нужна лишь как базовая линия для сверки: если такая конфигурация действительно работает на OnePlus Ace 6T, её показания выглядят так.

I am not going to prove anything with screenshots — screenshots can be edited, text can be invented. There is exactly one way to verify this stack: **build it on your own device.**

---

## О ссылках и распространении / On links and sharing

Раздел объясняет, почему ссылки даются скупо.

This section explains why links are handed out sparingly.

**Даны домашние страницы репозиториев, а не прямые ссылки на пакеты.** Каждый модуль указывает на репозиторий GitHub, и читатель сам скачивает из Releases. Причины две: прямые ссылки умирают с каждой версией, а зайдя на страницу Releases, видно номер версии и историю обновлений — проверить дату публикации до установки дешевле, чем разбираться после.

**Repository home pages, not direct package links.** Direct links rot with every version, and the Releases page shows the version and history.

**Ссылки только на репозитории самих авторов.** Всё указывает на домашнюю страницу оригинального автора или исходного проекта. Никакого перехостинга, зеркал, «всё-в-одном сборок» и никакого распространения в любой форме.

**Only the author's own repositories.** No re-hosting, no mirrors, no "all-in-one packs", no redistribution in any form.

**В этом репозитории нет исполняемых инструментов.** Только документация и скриншоты — команды в тексте, читатели запускают их на своих устройствах. Поэтому каждый получает актуальный релиз автора, а не снимок, который я однажды упаковал.

**This repository ships no executable tools.** Only documentation and screenshots — everyone gets the author's current release.

**Перед установкой проверьте сами:**

- допускает ли лицензия репозитория ваше использование
- дату последнего коммита (если год без движения — сначала проверьте на запасном)
- что именно делает скрипт установки (`cat customize.sh` / `service.sh` — две минуты)

**Before installing, check for yourself:** the license, the date of the last commit, and what the install script does.

**И последнее: ни один шаг здесь не обязателен к дословному повторению.** Модуль можно заменить, порт — заменить, способ автозапуска — тоже. Сохранить нужно три вещи: chroot работает, 3080 слушает loopback, а закрытая и заново открытая сессия помнит, что вы делали сегодня. Остальные детали лучше адаптировать под своё устройство, чем копировать.

**Last thing: none of this is mandatory to copy.** Three things must survive: the chroot runs, 3080 listens on loopback, and reopening a session still remembers what you did today.

---
## Связь / Contact

**Сначала Issues.** Вопросы, ошибки, предложения — в [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues): публично и находится поиском, следующий человек с той же проблемой увидит ответ, и отвечать дважды не придётся.

**Use Issues first.** Questions, errors and suggestions belong in [Issues](https://github.com/ZengXingCun/mobile-ai-host/issues) — publicly searchable.

Прямая связь / Direct contact:

| Канал / Channel | Значение / Value |
|---|---|
| Группа QQ / QQ group | `1080174640` |

При входе сразу пишите суть — на «ты тут?» не отвечают. Группа только про эту конфигурацию; реклама и наборы удаляются.

State your question when you join — "you there?" gets ignored. The group is for this form factor only; ads and recruiting get removed.

**Область / Scope** — только технические вопросы этой конфигурации: выбор модулей, монтирование chroot, устройство сторожевого процесса, настройка DSH, адаптация под другие бренды.

Technical discussion of this form factor only: module choices, chroot mounts, watchdog design, DSH configuration, cross-brand adaptation.

**Что не предлагается / Not offered** — сборка под заказ, индивидуальные работы, продажа готовых устройств, аккаунты и подписки. Что ставить, что покупать и каким аккаунтом пользоваться — оформляйте через официальные каналы.

No commissioned builds, no custom work, no finished devices for sale, no accounts or subscriptions.

**Одно предупреждение / One warning** — не собирайте на основном телефоне: сначала соберите и проверьте, потом переезжайте. Конечная точка — повседневный основной аппарат, но **«работает» — это результат настройки, а не установки**. Сорвётся что-то посередине — цена этому всё, что лежит в единственном телефоне. Сначала пройдите чек-лист на запасном, потом говорите о замене.

Do not try this on your daily phone. Section 0 says it, and it bears repeating.

---

## Лицензия / License

CC BY-NC-SA 4.0 (документация / documentation)

Полный текст — в [LICENSE](LICENSE).

Full text in [LICENSE](LICENSE).