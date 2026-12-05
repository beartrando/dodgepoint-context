# Миграция Tic-Tac-Toe → Dodgepoint: исследование (2026-11-24)

Снимок фактического состояния системы перед миграцией. Порядок этапов задан:
Engine → Proto contracts → Backend services → Frontend. Тикеты — Plane, проект DODGEPOINT.

## Игровой поток сейчас

```
front / bot ──WS (streaming.BattleRequest)──▶ streaming ──bidi gRPC Engine.BattleChannel──▶ engine
     ▲                                            │  ◀── battle.BattleObject (broadcast во все stream'ы)
     └──────────── battle.BattleObject ───────────┘
matchmaking.Init ─Kafka matchmaking.matched─▶ engine ─Kafka engine.battle_started/updated/terminated─▶ battle (Postgres)
streaming ─Kafka bot.connecting-request─▶ bot (подключается к streaming как обычный WS-клиент)
```

## engine (`services/server/engine`)

- Домен: `domain/battle` — `BattleEntity` (id, playerIds, approvals, board[9], status, winnerId,
  lastMoveAt), правила `turn/win/draw/cell/status-*`, операции `init/start/move/leave`.
- Use-cases: `battle-init/start/move/leave/timeout`. Модель событийная: состояние меняется только
  при входящем запросе, тик-цикла нет.
- Состояние баттла — Redis (`CachedIdStateStore`), удаляется при Finished.
- Таймеры `@shared/timer` в памяти процесса: старт 5 с (`BATTLE_START_TIME_LIMIT`), ход 21 с
  (`BATTLE_TURN_TIME_LIMIT`).
- gRPC: `EngineHandler.battleChannel` обрабатывает `create/start/move/leave/ping`;
  **`disconnect` объявлен в proto, но не обрабатывается**. `EngineStreamContainer.broadcast`
  пишет каждый ответ во все подключённые stream'ы.
- Kafka: consumer `matchmaking.matched`; producers `engine.battle_started`,
  `engine.battle_updated` (на каждое изменение), `engine.battle_terminated`.
- prisma-схема пустая (только datasource). Операции логируются в ES (`battle-operations`).

## proto (`proto/`)

- `battle.proto`: `BattleObject` {id, board: repeated BattleCellValue, player_ids, status,
  winner_id, last_move_at, created_at, updated_at}; enum `BattleCellValue` (X/O);
  `BattleStatus` CREATED…TIMEOUT; сервис `Battle` Get/GetMany/Leave.
- `engine.proto`: `BattleChannel` bidi; `BattleRequest` {create: BattleObject, start, move,
  leave, disconnect, ping}; `BattleMove` {battle_id, profile_id, cell_idx}.
- `streaming.proto`: `BattleRequest` {init, start, move{battle_id, cell_idx}, ping, leave,
  connect_bot}; ответ — `battle.BattleObject`. `disconnect` нет.
- `matchmaking.proto`: `Init` → `battle.BattleResponse`.
- `BattleObject` — общий тип для engine/streaming/matchmaking, Kafka-сообщений и маппинга в БД
  battle, поэтому его изменение затрагивает всех потребителей.

## Остальные сервисы

- **streaming**: WS-сервер, реестр ws↔battle, idle-таймер сокета перезапускается на
  start/move; при обрыве сокета шлёт в engine `leave` (не `disconnect`); опрашивает
  `battle.GetMany` для терминальных статусов; пушит BattleObject в сокеты.
- **bot**: анонимный вход, подключение через WS streaming (тот же путь, что у игрока);
  реагирует на обновления баттла: `Ready` → `start`, `isMyTurn` → `BattleNextMoveResolver`
  (эвристика крестиков-ноликов). Отправка через pg-boss job → WS.
- **battle**: Postgres `battles` (player_ids, board, status, winner_id, last_move_at);
  consumers `engine.battle_updated/terminated`; timeout sweep → `battle.timeout`.
- **matchmaking**: `battles` (player_ids, status), create/join на 2 игроков, `Matched` →
  `matchmaking.matched`.
- **gateway / orchestration / auth / profile**: от механики не зависят.
  В orchestration есть `grpc/clients/engine.client.ts`, но он нигде не используется.

## front (`services/front`)

- Сетевой бой крестиков-ноликов уже удалён (`lib/features/battle`, `lib/domain/battle`).
- `/battle` → локальный однопользовательский Flame-прототип `lib/features/game`
  (`GameSession`: игрок, противники, снаряды по траекториям Безье, пикапы, уровни, жизни;
  ввод `GameInput{move, aimX}` + смена цели + кнопка огня). Требования:
  `services/front/docs/game-prototype-requirements.md`.
- WebSocket-инфраструктура (`lib/infrastructure/websocket`) и `lib/contracts` сохранены,
  но к игре не подключены.
- Основа клиента для Dodgepoint **не выбрана** (решение пользователя, 2026-11-24): либо развивать
  текущий прототип, либо взять исходный проект, из которого прототип был сгенерирован.

## Принятые решения

- 2026-11-24: формат битвы — все против всех (игроки + боты, без NPC и уровней); управляющее
  намерение как в прототипе (move, aim, switchTarget, fire), автоогонь и цель — на сервере.
  Полная модель предметной области Engine — в описании DODGEPOINT-2 (Plane).
- Тикеты: DODGEPOINT-1 (родитель), -2 Engine, -3 Proto, -4 Backend, -5 Frontend; цепочка blocked_by.
  Тип Epic не создан — у MCP-аккаунта нет прав admin в проекте.

## Реализация backend (2026-11-24)

Proto и backend переведены на Dodgepoint; front и bot не тронуты (bot — отдельная задача
DODGEPOINT-6, до неё не собирается на новых контрактах).

- **proto**: `battle.proto` — `BattleObject` {player_ids, status, winner_id, created_at,
  updated_at, finished_at, map, participants, projectiles, pickups}; `BattleIntent`
  {move, aim, switch_target, fire}; enums `ParticipantState`, `WeaponKind`, `PickupKind`,
  `TargetSwitch`. `board`, `last_move_at`, `cell_idx` удалены (`reserved`).
  `engine.BattleMove`/`streaming.BattleMove` несут `BattleIntent`.
- **engine**: домен по модели DODGEPOINT-2 (`src/domain/battle`: entities, VO, rules, operations,
  services, events, фасад `BattleDomain` + `buildBattleOperations`). Тик-цикл `BattleTicker`
  (`BATTLE_TICK_RATE`, dt = фактически прошедшее время, ≤ 0,25 с). Попадания проверяются по
  отрезку, пройденному снарядом за шаг (иначе на 20 Гц снаряд проскакивает цель).
  Рассылка полного `BattleObject` на каждом шаге (без записи в persistent-logger);
  `engine.battle_updated` — на события жизненного цикла и heartbeat `BATTLE_UPDATED_HEARTBEAT`
  (30 с), иначе battle-sweep (180 с) пометит идущую битву TimeOut. Срок намерения —
  параметр сервера `BATTLE_INTENT_DURATION`. Бонусы — `BATTLE_PICKUP_SPAWN_INTERVAL` и
  адаптивное целевое число `BATTLE_PICKUP_TARGET_*` (интервал 0 или `TARGET_MAX` 0 отключают). Тесты домена: `battle.domain.spec.ts`.
- **streaming**: `move` → engine с `intent`; закрытие сокета → `BattleDisconnect` (а не leave);
  управляющие пакеты и снимки STARTED в persistent-logger не пишутся.
- **battle**: история = итог + статистика участников; таблица `battle_participants`
  (state, lives), `battles.finished_at`; миграция `20261124120000_dodgepoint_battle_result`.
- **matchmaking**: размер битвы `MATCHMAKING_BATTLE_SIZE` (по умолчанию 20, с DODGEPOINT-9; было 2);
  `join` атомарный raw SQL, MATCHED при наборе `MATCHMAKING_BATTLE_START_SIZE`.

Проверка: typecheck engine/streaming/battle/matchmaking/gateway/orchestration/auth/profile на
новых контрактах; jest engine. Запуск на окружении не проводился.

Для локального typecheck: prisma-клиент общий для всех сервисов (`node_modules/.prisma`), поэтому
`prisma generate` нужно запускать для сервиса прямо перед его `tsc`; в pnpm-сторе
`@shared/persistent-logger` может не быть `dist` — скопировать из `shared/persistent-logger/dist`.

## Бесконечная арена и добор (2026-11-24, решения пользователя)

- matchmaking держит очередь неполных битв: CREATED (набирается) и MATCHED (идёт в engine).
  Размер комнаты `MATCHMAKING_BATTLE_SIZE` (по умолчанию 20), старт при `MATCHMAKING_BATTLE_START_SIZE` (2).
  `battles.active_player_ids` — кто сейчас в битве; ушедшие (LEFT/ELIMINATED) вычитаются по
  `engine.battle_updated`, битва снова неполная. Автоподбор (без battleId) ведёт только в битвы,
  где игрок ещё не был (`player_ids`); вернуться в ту же битву можно по battleId (с 2026-11-27). Миграция `20261124130000_battle_active_players`.
- ~~Добор: matchmaking → orchestration `JoinBattle` → engine `Join`~~ — заменён 2026-12-03
  (см. «BattleObject / BattleProperties»): добор идёт через `matchmaking.matched`, отката нет.
- Размер комнаты 20 (DODGEPOINT-9, 2026-12-02): игрок без battleId входит в самую старую неполную
  битву, в том числе в идущую. Создание новой битвы сериализовано `pg_advisory_xact_lock`
  (`createIfNoIncomplete`): два одновременных Init при пустой очереди попадают в одну битву.
  Отказ в создании не считается неудачным входом (лимит раундов `MAX_ROUNDS`), поэтому при всплеске
  игроки не разбегаются по одиночным битвам. front показывает `WaitingPanel` (и вызывает бота)
  только для CREATED; при входе в идущую битву (ответ MATCHED) показывается спиннер до STARTED от engine.
  На арене 2000×2000 при `spawnMinDistance` 400 помещается примерно 10–12 участников, дальше
  `SpawnPointResolver` берёт самую дальнюю из 30 точек.
- engine: битва стартует сразу при создании (подтверждения старта и таймера старта нет);
  добавленный участник входит сразу с неуязвимостью `BATTLE_PARTICIPANT_SPAWN_INVULNERABILITY`
  (с DODGEPOINT-7 = 0);
  выбывание = уход; битва завершается, когда активных участников 0, победителя нет.
- bot: простой пилот (`src/domain/battle/services/bot-pilot.ts`), намерения раз в 100 мс напрямую
  в WebSocket (не через pg-boss); подключается через `connect_bot` → Init с battleId.
- front: `lib/features/game` — сетевой клиент: `BattleChannel` (WS streaming), снимки →
  `BattleView` → Flame (экстраполяция между снимками только визуально), `IntentSender` шлёт
  намерения раз в 100 мс, пока есть ввод. Локальная симуляция `GameSession` удалена.
  `docs/game-prototype-requirements.md` во front описывает старый офлайн-прототип.

## Архитектурные риски миграции

- Нет серверной непрерывной симуляции — её придётся строить в engine с нуля.
- `engine.battle_updated` + запись в Postgres на каждое изменение не выдержит непрерывных
  обновлений.
- In-memory таймеры и broadcast во все stream'ы — ограничения на несколько инстансов engine.
- Механика описана только в клиентском прототипе, который однопользовательский (PvE).

## Концепция боя DODGEPOINT-7 (2026-11-27)

- Неуязвимости нет: `BATTLE_PARTICIPANT_INVULNERABILITY` = 0 и `BATTLE_PARTICIPANT_SPAWN_INVULNERABILITY` = 0,
  каждое попадание снимает жизнь, в том числе в соседних тиках. Стартовые жизни 5, верхнего лимита нет.
- Значков ExtraLife до 10, появляются раз в 1,5 с (с 2026-11-27 — адаптивное число, см. ниже).
  Значения заданы в `config.ts` (запасные), `.env`/`.env.dist` и `k8s/base/services/engine/configmap.yaml`.
- Стрельба: сначала ×10, затем дважды вдвое реже (решения пользователя) — автоогонь 0,24 с,
  кулдаун fire 0,08 с (только дефолты в коде).
- Готовность автоогня копится (`ParticipantEntity.takeAutoFireShots`): следующий выстрел отсчитывается
  от предыдущего, а не от времени тика, поэтому темп не привязан к 20 Гц и за тик может быть
  несколько выстрелов. Готовность не копится дальше начала текущего шага, поэтому залпа после
  простоя без цели нет. Выстрел по `fire` разовый: один запрос = один выстрел при прошедшем кулдауне.
- Снаряды одного тика создаются в одной точке. При интервале автоогня меньше тика (сейчас 240 мс
  против 50 мс, такого нет) они летят слитно.
- Рамка игрока по числу жизней отложена.

## Камера «цель вверху» (2026-11-27, решения пользователя)

- Арена бесконечная, победителя нет (решение пользователя 2026-11-27: вариант «последний
  оставшийся побеждает» отклонён). Битва завершается только при 0 активных.
- Прицел: боковой сдвиг `aimX × maxAimOffset` — перпендикулярно линии «стрелок → цель»
  (вправо, если смотреть на цель), а не по оси X мира (`TrajectoryFactory`).
- Камера front (`DodgeGame`): мир повёрнут так, что выбранная цель всегда вверху; игрок на 70%
  высоты экрана (`Anchor(0.5, 0.7)`); поворот плавный (τ = 0,08 с), без цели угол сохраняется,
  первый угол — сразу. Математика — `presentation/camera_rotation.dart`
  (угол = atan2(направление на цель) + π/2; Flame рисует `экран = R(−angle)·мир`).
- Ввод относительно экрана: движение (джойстик, WASD) поворачивается на угол камеры перед
  отправкой (`GameControls.cameraAngle`); ползунок прицела не поворачивается — он уже
  «влево/вправо» относительно цели. `OffscreenTargetIndicator` учитывает поворот и сдвиг игрока.

## Возврат в арену и переподключение бота (2026-11-27, решения пользователя)

- Выбывший или ушедший участник может вернуться в ту же арену по battleId — для всех, не только
  для бота. engine `Join`: неактивная запись заменяется новой (`BattleEntity.replaceInactiveParticipant`):
  стартовые жизни, новая точка появления, оружие по умолчанию. matchmaking `init(battleId)`:
  если игрок уже активен в битве — она возвращается; иначе вход разрешён, если игрок не в
  `active_player_ids` (в `player_ids` повторно не пишется); откат неудачного возврата
  оставляет игрока в `player_ids`.
- bot: при снимке STARTED, где бот не активен, через `BOT_REJOIN_DELAY` (3 с; `.env`, configmap)
  отправляет `init{battleId}` — возврат в ту же арену. Пока возврат запланирован, повторно не
  планируется; если вход не удался, следующий снимок планирует новую попытку; завершение битвы
  отменяет ожидание.

## Адаптивные значки жизни и переключатель вида (2026-11-27, решения пользователя)

- engine (`PickupSpawner.adapt`, вызывается в tick): у битвы целевое число значков
  `pickupTarget` (хранится в кэше вместе с `lastEliminationAt`). Каждое окончательное выбывание
  (`ParticipantEliminated`) +`BATTLE_PICKUP_TARGET_ELIMINATION_STEP` (10); если выбываний нет дольше
  `BATTLE_PICKUP_TARGET_DECAY_DELAY` (15 с) — −`BATTLE_PICKUP_TARGET_DECAY` (1) в секунду.
  Старт `BATTLE_PICKUP_TARGET_START` (50 — «жизней на карте ×5»), границы `TARGET_MIN`/`TARGET_MAX`
  (10/150). Новый значок — раз в `BATTLE_PICKUP_SPAWN_INTERVAL` (0,3 с), пока значков меньше
  ⌊цели⌋; лишние не убираются. `BATTLE_PICKUP_MAX_COUNT` удалён. Всё в `.env`/`.env.dist`/configmap.
- front: кнопка в HUD переключает вид «цель вверху» (вращающийся мир, игрок на 70% высоты) ↔
  «север вверху» (игрок в центре, ввод по миру — угол камеры 0). Переход плавный. Выбор хранится
  в настройках (`Setting.rotatingView`, ключ `rotatingView` в shared_preferences; по умолчанию —
  вращающийся мир).

## Круглая арена и разовые действия в намерениях (2026-11-27, решения пользователя)

- Арена круглая: круг, вписанный в `BATTLE_ARENA_WIDTH × BATTLE_ARENA_HEIGHT` (центр — середина,
  радиус — половина меньшей стороны; при 2000×2000 — радиус 1000). proto не менялся: клиенты
  получают `map.width/height` и сами строят вписанный круг. engine `BattleMap`: `clamp` — по
  окружности (вдоль луча из центра), `contains` — внутри круга (снаряд за стеной удаляется),
  `pointAt` — равномерная точка в круге (появление участников и значков). Бот разворачивается к
  центру ближе `BOT_WALL_MARGIN` к окружности. front `ArenaComponent` рисует круглый пол, сетку
  внутри круга и стену по окружности. Тесты домена engine используют арену 6000×6000 и сдвиг
  координат (`OFFSET`), чтобы прежние расстановки оставались внутри круга.
- Намерения: новое намерение заменяет текущее, но неисполненные `fire`/`switch_target` текущего
  переносятся в новое (`Intent.withPendingActionsOf`) — иначе пакет без действий, пришедший до шага
  симуляции, затирал выстрел или смену цели из предыдущего пакета. Своя смена цели нового важнее.

## Пространственная линза — отклонена (2026-11-27)

- Визуальная линза (сжатие пространства сбоку от линии «игрок → цель» и позади игрока)
  была реализована во front и убрана по решению пользователя. Кода и настройки `lensEnabled`
  больше нет; круглая арена, вращающийся вид и вид «север вверху» остались.

## BattleObject / BattleProperties (2026-12-03, решения пользователя)

Без обратной совместимости. Тикетов не заводили (указание пользователя).

- **proto**:
  - `battle.BattleObject` — результат engine, идёт по streaming: id, status, tick, participants,
    projectiles, pickups (остальные номера reserved).
  - `battle.BattleProperties` — редко меняющиеся данные, идут через gateway: id, status,
    player_ids, bot_ids, map, created_at, finished_at, active_player_ids (bot_ids и
    active_player_ids — см. «Признак бота и выход ботов»).
    Рождаются в matchmaking, map добавляет engine.
  - `winner_id` удалён, в engine внутреннего winnerId тоже нет.
  - battle: `GetProperties`, `FindActiveProperties{profile_id, battle_id}`.
  - matchmaking: `Init → BattlePropertiesResponse`; Touch удалён; Kafka-сообщение
    `BattleMatched{battle: BattleProperties, joined_player_ids}`.
  - engine: Join и `create` удалены; ответ на start — `BattleStartResult{battle_id, profile_id, accepted}`
    только в тот stream, откуда пришёл start.
  - streaming: `init`/`connect_bot` удалены; ответ `start: BattleStartResult{battle_id, accepted}`.
  - orchestration: только `Proxy`.
- **Клиентский поток** (front и bot одинаково):
  1. HTTP `POST /battle/init {battleId?}`. orchestration сначала спрашивает battle
     (`FindActiveProperties`: идущая битва, где игрок ACTIVE), потом matchmaking `Init`.
     Кеш перед battle — отдельная задача, не сделан.
  2. Пока CREATED, init повторяется раз в секунду. Это heartbeat очереди: matchmaking
     touch-ит очередь, `queueTtl` 10 с, sweep 5 с.
  3. MATCHED/STARTED: раз в секунду `GET /battle/getProperties?battleId`, и до боя, и во время.
     Когда в свойствах есть map, клиент шлёт WS `start{battleId}`. Отказ — повтор через 1 с;
     после 10 отказов — снова init.
  4. Бот: `POST /battle/connectBot {battleId}` → Kafka `bot.connecting-request {battleId}`.
     Выход из очереди или до подключения — `POST /battle/leave` → matchmaking Leave.
     Выход из идущей битвы — WS `leave`.
- **engine**:
  - `matchmaking.matched`: битвы нет — создаётся и стартует; есть — joined принимаются (admit).
  - Принятый игрок попадает в `pending`. Он не виден в снимках (`visibleParticipants`) и становится
    участником по своему `BattleStart`.
  - Не подключился за `BATTLE_PARTICIPANT_START_TIMEOUT` (30 с) или ушёл → запись LEFT,
    matchmaking освобождает место.
  - Битва завершается, когда нет ни активных, ни pending.
  - Свойства публикуются в `engine.battle_properties` раз в `BATTLE_PROPERTIES_INTERVAL` (1 с)
    и при завершении. `restore` перезапускает отсчёт для pending.
- **battle**:
  - `matchmaking.matched` → создать битву со свойствами, если её нет.
  - `engine.battle_properties` → свойства с приоритетом статусов.
  - `engine.battle_updated` → статус и участники.
  - Миграция `20261203170000_battle_properties`: drop winner_id; bot_ids, map_width, map_height;
    индекс `battle_participants(profile_id, state)`.
  - `Get`/`GetMany` → BattleObject (id, status, participants).
- **streaming**:
  - Удалены init, connectBot, queue-heartbeat, matchmaking-клиент и Leave в matchmaking при разрыве.
  - `BattleStartRegistry` хранит неотвеченные start (ttl 10 с). Ответ engine → `subscribeBattle`,
    если принят, и `BattleStartResult` в сокет.
- **orchestration**: `BattleController` + маршруты `/battle/{init,get,getProperties,connectBot,leave}`;
  клиенты matchmaking и battle. JoinBattle, engine-клиент и `SERVICE_ENGINE_URL` удалены.
- **bot**: `ConnectToBattleUseCase` — init/start/retry по HTTP и WS. Если init вернул другую битву
  (свою уже закрыли), бот уходит из новой очереди. Лимиты: 60 опросов очереди и 5 повторных init.
  Карта — из свойств (после accepted — `getProperties`). Ветка READY удалена.
- **front**:
  - `BattleClient` (HTTP), `BattleJoinFlow` (`presentation/battle_join_flow.dart`) — стадии
    searching/queued/connecting/joined/cancelled.
  - Карта снимка берётся из `BattleChannel.properties`.
  - Поправка часов неуязвимости по `updated_at` убрана: поля больше нет.
- **env/k8s**:
  - engine: `MESSAGE_PRODUCER_TOPIC_BATTLE_PROPERTIES`, `BATTLE_PROPERTIES_INTERVAL`,
    `BATTLE_PARTICIPANT_START_TIMEOUT`;
  - battle: consumer-топики `engine.battle_properties`, `matchmaking.matched`;
  - orchestration: `SERVICE_MATCHMAKING_URL`, `MESSAGE_PRODUCER_TOPIC_BOT_CONNECTING_REQUEST`;
  - streaming: убраны `SERVICE_MATCHMAKING_URL`, bot-producer, `MATCHMAKING_QUEUE_HEARTBEAT`.
- **Проверено**: tsc и jest во всех серверных сервисах (matchmaking 22, engine 62, battle 21,
  orchestration 6, streaming 33, bot 28, gateway 20), flutter analyze и test (26).
- **Не проверено**: реальные Postgres/Kafka/Redis, миграция на живой БД, UAT, gateway-прокси
  для новых маршрутов и query-параметров.
- **Риски**:
  - битва, пересозданная после завершения запоздалым matched, принимается;
  - matchmaking Leave для MATCHED-битвы не освобождает pending-место сразу, это делает
    startTimeout (30 с).

## Признак бота и выход ботов (2026-12-04, DODGEPOINT-10, DODGEPOINT-11, решения пользователя)

- **proto**: `battle.ParticipantType {UNSPECIFIED, BOT}`; `matchmaking.BattleInitRequest.type`;
  `BattleProperties.active_player_ids = 8`. Смыслы полей свойств:
  - `player_ids` — все, кто когда-либо входил (история, не меняется);
  - `bot_ids` — все боты, когда-либо входившие;
  - `active_player_ids` — кто сейчас в битве: принятые (в том числе ещё не подключившиеся) и
    подключившиеся, без вышедших и выбывших. Тот же смысл, что `activePlayerIds` в matchmaking.
  `BattleParticipant.type` в снимке не добавляли; фронт ботов не знает.
- **Путь признака**: bot `POST /battle/init {battleId, type: "PARTICIPANT_TYPE_BOT"}` →
  orchestration (`participantType`: строка или число, неизвестное → UNSPECIFIED) → matchmaking
  `Init(type)` → `battles.bot_ids` (миграция `20261204120000_battle_bot_ids`; бот дописывается при
  создании битвы и при входе, без дублей) → `bot_ids` и `active_player_ids` в ответе Init и в
  `matchmaking.matched` → engine. Признаку доверяем. Если orchestration нашёл идущую битву в
  battle (`FindActiveProperties`), matchmaking не вызывается — бот туда уже записан.
- **engine**: `BattleEntity.botIds` (объединение по всем `matchmaking.matched`, порядок старта и
  добора не гарантирован; хранится в Redis, старые снимки без поля → `[]`);
  `BattleEntity.activePlayerIds()` = активные участники + pending. Оба поля — в
  `engine.battle_properties`.
- **battle**: колонка `active_player_ids` (миграция `20261204120000_battle_active_player_ids`),
  пишется из `matchmaking.matched` (создание) и `engine.battle_properties` (перезапись), отдаётся
  в свойствах.
- **Выход ботов (решает бот, engine не менялся — битва завершается, когда участников 0)**:
  - `HumanlessLeaveUseCase`: пока бот в битве (с первого снимка STARTED), раз в
    `BOT_PROPERTIES_POLL_INTERVAL` (1 с) — `GET /battle/getProperties`;
  - «остались только боты» — каждый из `active_player_ids` есть в `bot_ids` (пустой список тоже);
  - бот уходит, только если люди в битве уже были (кто-то не из `bot_ids` был среди активных)
    и их нет `BOT_HUMANLESS_LEAVE_DELAY` (60 с) подряд; отсчёт идёт от первого опроса без людей,
    человек среди активных сбрасывает его; выбывания и возвраты самого бота отсчёт не трогают;
  - истекло — `LeaveBattleUseCase`: WS `leave` один раз, бот битвой больше не управляет и не
    возвращается (запланированный возврат отменяется);
  - наблюдение прекращается при терминальном статусе в свойствах или снимке;
  - прежнее правило «ушёл, оставшись один в снимке» удалено.
  - Отключившийся человек остаётся в `active_player_ids` до `disconnectTimeout`; выбывший
    единственный человек может вернуться, пока боты ждут; matchmaking битву с одними ботами
    по-прежнему добирает людьми.
- **env/k8s**: bot — `BOT_HUMANLESS_LEAVE_DELAY=60`, `BOT_PROPERTIES_POLL_INTERVAL=1`
  (`.env.dist`, configmap).
- **Проверено**: tsc и jest (matchmaking 27, engine 68, battle 22, orchestration 9, bot 37),
  tsc streaming и gateway, flutter analyze контрактов.
- **Не проверено**: миграции на живой БД, реальные Kafka/Redis, UAT.
- **Риски**: пока битв, начатых до выкладки, `bot_ids` пуст — бот считает себя человеком и из
  них сам не уходит (engine завершит, когда все уйдут).
