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
  параметр сервера `BATTLE_INTENT_DURATION`. Бонусы — `BATTLE_PICKUP_SPAWN_INTERVAL` /
  `BATTLE_PICKUP_MAX_COUNT` (0 отключает). Тесты домена: `battle.domain.spec.ts`.
- **streaming**: `move` → engine с `intent`; закрытие сокета → `BattleDisconnect` (а не leave);
  управляющие пакеты и снимки STARTED в persistent-logger не пишутся.
- **battle**: история = итог + статистика участников; таблица `battle_participants`
  (state, lives), `battles.finished_at`; миграция `20261124120000_dodgepoint_battle_result`.
- **matchmaking**: размер битвы `MATCHMAKING_BATTLE_SIZE` (по умолчанию 2); `join` атомарный
  raw SQL, MATCHED при наборе battleSize.

Проверка: typecheck engine/streaming/battle/matchmaking/gateway/orchestration/auth/profile на
новых контрактах; jest engine. Запуск на окружении не проводился.

Для локального typecheck: prisma-клиент общий для всех сервисов (`node_modules/.prisma`), поэтому
`prisma generate` нужно запускать для сервиса прямо перед его `tsc`; в pnpm-сторе
`@shared/persistent-logger` может не быть `dist` — скопировать из `shared/persistent-logger/dist`.

## Бесконечная арена и добор (2026-11-24, решения пользователя)

- matchmaking держит очередь неполных битв: CREATED (набирается) и MATCHED (идёт в engine).
  Размер комнаты `MATCHMAKING_BATTLE_SIZE` (X), старт при `MATCHMAKING_BATTLE_START_SIZE` (2).
  `battles.active_player_ids` — кто сейчас в битве; ушедшие (LEFT/ELIMINATED) вычитаются по
  `engine.battle_updated`, битва снова неполная. Повторный вход в ту же битву запрещён
  (`player_ids`). Миграция `20261124130000_battle_active_players`.
- Добор в идущую битву: matchmaking → orchestration `JoinBattle` → engine `Join` (unary gRPC).
  Если engine не принял — вход в matchmaking откатывается.
- engine: битва стартует сразу при создании (подтверждения старта и таймера старта нет);
  добавленный участник входит сразу с неуязвимостью `BATTLE_PARTICIPANT_SPAWN_INVULNERABILITY`;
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
