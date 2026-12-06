# Архитектура

## Общее

- Монорепо `infra`, корневой npm-пакет `game`; pnpm workspaces (`services/*`, `shared/*`) + turborepo.
- turbo: `build` (зависит от `^build`, outputs `dist/**`), `dev` (persistent, parallel).
- Каждый сервис — отдельный git-репозиторий (субмодуль `beartrando/*`), монорепо хранит gitlinks.

## Сервисы

| сервис | репозиторий | зависимости (docker-compose) | порты | ответственность |
|---|---|---|---|---|
| gateway | dodgepoint-gateway | — | HTTP 9090, gRPC 50051 | единый вход; HTTP API, прокси, агрегация health |
| auth | dodgepoint-auth | kafka, pgbouncer | gRPC 50051 | сессии/токены: Logout, RefreshTokens, AnonymousSignIn, Get |
| profile | dodgepoint-profile | kafka, pgbouncer | 50051 | профили: GetByUser, Get, GetOrCreate |
| orchestration | dodgepoint-orchestration | kafka, pgbouncer | 50051 | оркестрация сценариев, rpc Proxy; HTTP-маршруты /auth, /profile, /battle (init, get, getProperties, connectBot, leave) |
| battle | dodgepoint-battle | kafka, pgbouncer | 50051 | бои: Get/GetMany (BattleObject), GetProperties, FindActiveProperties |
| engine | dodgepoint-engine | kafka, pgbouncer, redis | 50051 | движок игры, bidi-стрим BattleChannel |
| matchmaking | dodgepoint-matchmaking | kafka, pgbouncer | 50051 | баттлы: Init (очередь/heartbeat/добор → BattleProperties; признак бота → bot_ids), Leave; Kafka matchmaking.matched, bot.connecting-request ×10 при создании битвы человеком, bot.leave-request (битва без людей 60 с), владеет battles в БД matchmaking (issue #75, выделен из battle) |
| bot | dodgepoint-bot | pgbouncer | 50051 | бот-игрок; сообщает о себе при initBattle (type = BOT), опрашивает свойства битвы; пул из 10 ботов (свои профили), входят в битву по bot.connecting-request {battleId, slot}, выходят по bot.leave-request |
| streaming | dodgepoint-streaming | — | HTTP 8080 | стриминг данных клиентам |
| front | dodgepoint-front | — | — | Flutter-клиент |

## Инфраструктура (docker-compose)

- postgres 17.6 (:5432), edoburu/pgbouncer (пулинг), apache/kafka 4.1.1 (:9092),
  redis 7.2, provectuslabs/kafka-ui.
- elasticsearch 8.15.0 (:9200) + kibana 8.15.0 (:5601) — ES single-node, security выключен
  (`xpack.security.enabled=false`), Kibana поднимается после healthy ES. Порт наружу
  закомментирован; доступ из сервисов по имени `elasticsearch`.
- Volumes: `postgres_data`, `kafka_data`, `elasticsearch_data`. Сеть `backend` (bridge).
- Контейнеры: `dodgepoint-<service>`; команда dev: `pnpm dlx turbo run dev --parallel --filter <svc>`;
  монтируются `src/` и `package.json` сервиса.

## Взаимодействие

- gRPC между сервисами (порт 50051), клиенты через `@shared/grpc-client-manager`.
- HTTP наружу — через gateway (:9090); health-агрегация в gateway
  (`src/application/use-cases/health/`).
- Kafka (`@shared/kafka-manager`) — события между сервисами.
- pg-boss (`@shared/pg-boss-manager`) — очереди/фоновые задачи в postgres.
- Redis — используется engine.
- `@shared/state-store`, `@shared/cache-store` — состояние/кэш.
- Elasticsearch (`@shared/elastic`) — запись документов в ES. Engine складывает все операции
  по баттлу (всё, что несёт `track_id`) в индекс `battle-operations`: один документ на
  операцию с полями `@timestamp`, `service`, `operation`, `track_id`, `request` (что пришло)
  и `response` (как обработано: `success`, `terminated`, `battle`, `error`). Запись
  fire-and-forget: ошибка ES только логируется и не ломает операцию.

## Наблюдаемость и сетевая телеметрия

- Стек мониторинга — на хосте `10.100.0.1` (он же `192.168.31.175` по ssh), репозиторий
  `platform/infra` (`docker-compose.yml.dev.dist` / `docker-compose.yml.dist`): Prometheus
  (`:9090`, OTLP write receiver), Tempo (`:3200` API, `:4317/:4318` OTLP), Grafana
  (`grafana.beartrando.org`, provisioning из `platform/infra/services/observability/grafana`).
- Сервисы шлют OTLP напрямую (`@shared/otel`): в docker-compose `extra_hosts: *platform-hosts`
  (якорь `x-platform-hosts`: `prometheus`/`tempo`/... → `10.100.0.1`). Job в Prometheus = `service.name` (`dodgepoint-<svc>`).
  Локальный `opentelemetry-collector` из docker-compose сервисами не используется.
- Сетевая телеметрия — у каждого участка своя, участки смотрятся независимо
  (время между машинами не сравнивается):
  - **front** копит измерения (`features/game/infrastructure/telemetry/network_telemetry.dart`)
    и раз в 10 с шлёт `streaming.ClientTelemetry` по тому же WebSocket; streaming публикует
    их как метрики отдельного сервиса `dodgepoint-front` (`createServiceMeter`), метки
    `platform`, `app_version` (значения ограничены — защита от кардинальности);
  - **bot** — те же метрики `client.*` от своего имени (`dodgepoint-bot`), эталон без мобильной сети;
  - **streaming** — `streaming.ws.*` (клиенты ↔ streaming), `streaming.engine.*`
    (streaming ↔ engine), `streaming.forward.duration`;
  - **engine** — `engine.tick.*`, `engine.move.*`, `engine.snapshot.*`, `engine.stream.*`.
- Механизмы в proto: `BattleMove.seq` (номер намерения в рамках соединения → пропуски
  по разрывам), `BattleObject.tick` (номер шага симуляции → пропущенные снимки; 0 — снимок
  не с шага), `BattleResponse.pong` (эхо ping клиента → RTT по часам клиента).
  Клиент шлёт ping раз в 1 с. Интервалы длиннее 1 с считаются паузой и в гистограммы не идут.
- Только агрегаты по сервису, без разбивки по битвам/игрокам.
- Дашборд: `services/infra/grafana/dashboards/dodgepoint-network.json`
  (uid `dodgepoint-network`, datasource uid `prometheus`).
  Выкладка: `make grafana-dashboards-publish` (`tools/grafana.mk` →
  `tools/grafana/publish-dashboards.sh`) — создаёт/обновляет дашборды через HTTP API Grafana
  (`GRAFANA_URL`, по умолчанию `https://grafana.beartrando.org`) в папке `Dodgepoint`
  (uid `dodgepoint`); доступ — `GRAFANA_TOKEN` (service account, Editor) или
  `GRAFANA_USER`/`GRAFANA_PASSWORD`. В provisioning `platform/infra` дашборды проекта не кладутся.

## Шаблон сервиса (Node/TS)

```
src/
├── app.ts
├── application/use-cases/      # бизнес-логика
├── composition/build-application.ts
├── contracts/proto/            # СГЕНЕРИРОВАНО из proto/ (не редактировать)
└── infrastructure/
    ├── grpc/{handlers,clients,config,mappers,service}
    ├── http/{controllers,routes,middlewares,server.service}
    ├── db/                     # prisma-схемы и миграции
    └── job/                    # pg-boss задачи
```

- Тесты: jest, `*.spec.ts` рядом с кодом (`pnpm test`).
- Prisma-сервисы: auth, battle, bot, engine, orchestration, profile, matchmaking, streaming.

## shared-модули (`shared/*`, все — субмодули beartrando/*)

`cache-store`, `elastic`, `errors`, `grpc-client-manager`, `kafka-manager`, `logger`,
`pg-boss-manager`, `state-store`, `timer`.
`elastic` — тонкая обёртка над `@elastic/elasticsearch` (`ElasticService`), создан локально
как workspace-пакет; отдельный репозиторий/субмодуль заводится отдельно.
В корневом `pnpm-workspace.yaml` все `@shared/*` зафиксированы как `workspace:*`
(override'ы внутри субмодулей игнорируются).

## proto-контракты (`proto/`, репозиторий dodgepoint-proto)

`auth.proto`, `battle.proto`, `engine.proto`, `matchmaking.proto`, `orchestration.proto`, `profile.proto`,
`streaming.proto`, `common/{empty,ping,health,error,response,key_value}.proto`.
Генерация: `make proto-generate` (ts-proto для Node в `src/contracts/proto`, dart для front).
