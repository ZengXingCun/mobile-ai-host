# Мобильный AI-хост / Mobile AI Host

**Я превратил OnePlus в Linux-станцию, умеющую запускать AI — и теперь это мой единственный телефон.**

**I turned a OnePlus into an AI-capable Linux workstation — and now it is the only phone I carry.**

> Android-смартфон с root, на котором работают полноценный Ubuntu chroot, среда выполнения AI-агента и локальная система памяти.
> A rooted Android phone running a full Ubuntu chroot, an AI agent runtime, and a local memory system.

[简体中文](README.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | **Русский**

Этот репозиторий документирует архитектуру и критерии данной самодельной конфигурации. Только документация, исполняемых инструментов нет.

This repository documents the architecture and criteria of this self-built setup — documentation only, no executable tools.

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

```
┌─────────────────────────────────────────────┐
│              Android (с root)                │
│  ┌───────────────────────────────────────┐  │
│  │         Ubuntu chroot (ARM64)         │  │
│  │                                       │  │
│  │  ┌─────────┐   ┌──────────────────┐  │  │
│  │  │ Среда    │──▶│ Слой инструментов│  │  │
│  │  │ агента   │   │ (MCP и др.)      │  │  │
│  │  └────┬────┘   └──────────────────┘  │  │
│  │       │                                │  │
│  │  ┌────▼────┐   ┌──────────────────┐  │  │
│  │  │ Память   │◀──│ Локальный шлюз   │  │  │
│  │  │ 3 уровня │   │ моделей          │  │  │
│  │  └─────────┘   └──────────────────┘  │  │
│  │                                       │  │
│  │  Инструментарий: Ghidra · jadx · …    │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Задачи уровней / Layer responsibilities

| Уровень / Layer | Компоненты / Components | Задача / What it does |
|---|---|---|
| Хост / Host | Android с root, root на уровне ядра | оболочка и системные вызовы / shell and syscalls |
| ОС | Ubuntu chroot (настоящий chroot, не proot) | полноценный Linux userspace / full Linux userspace |
| Агент / Agent | среда выполнения + протокол вызова инструментов | планирование, исполнение, проверка / plan, execute, verify |
| Память / Memory | 3 уровня: инъекция в рантайме → документы → долговременное хранилище | непрерывность между сессиями / cross-session continuity |
| Модели / Models | локальный агрегирующий шлюз, несколько источников | свобода выбора и смены модели / model freedom, swappable |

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

## Что даёт такая конфигурация / What this form factor can do

- **Полный цикл реверс-инжиниринга на самом устройстве** — распаковка → декомпиляция → патч → переподпись → проверка
- **Full reverse-engineering loop closed on-device** — unpack → decompile → patch → re-sign → verify
- **Оркестрация служб и живучесть** — надзор за несколькими процессами, автозапуск при загрузке, восстановление после сбоев
- **Service orchestration and keep-alive** — multi-process supervision, boot autostart, crash recovery
- **Рабочая память между сессиями** — сегодняшняя сессия помнит решения прошлой недели и уроки за ними
- **Cross-session working memory** — today's session remembers last week's decisions and the lessons behind them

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

## Подробности сборки / Build notes

Восемь шагов выше — скелет. Здесь то, на чём люди реально застревают. **Раздел 0 — до всего остального.**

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