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

## Архитектурные риски миграции

- Нет серверной непрерывной симуляции — её придётся строить в engine с нуля.
- `engine.battle_updated` + запись в Postgres на каждое изменение не выдержит непрерывных
  обновлений.
- In-memory таймеры и broadcast во все stream'ы — ограничения на несколько инстансов engine.
- Механика описана только в клиентском прототипе, который однопользовательский (PvE).
