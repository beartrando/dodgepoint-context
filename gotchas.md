# Грабли и обнаруженные особенности

## Субмодули

- `docs/context`, `proto`, `make`, `docs/workflow` — **standalone-репозитории** (собственный
  `.git`-каталог), а не классические субмодули (gitfile). `git submodule status` помечает их
  как неинициализированные (`-`), хотя файлы на месте. `docs/wiki` — классический субмодуль
  (gitfile → `.git/modules/docs/wiki`).
- Расхождение регистрации `docs/context`: в `.gitmodules` — `submodule.context`,
  url `git@github.com:beartrando/dodgepoint-context.git`; в `.git/config` —
  `submodule.docs/context`, url `git@github.com:beartrando/context.git`.
  `git submodule update --init docs/context` отработает некорректно.
- `services/postgres` и `services/pgbouncer` — просто конфиги в монорепо, не сервисы и не субмодули.

## Makefile

- `make install`: `git submodule update --init --recursive` **закомментирован** — субмодули
  нужно инициализировать вручную.
- `make install-deploy`: путь `$(SERVICE_DIR)/.env.$$service` не содержит имя сервиса
  (вероятно, должно быть `$(SERVICE_DIR)/$$service/.env`).
- `make migrate` внутри контейнера: `docker compose exec -w ... npx prisma migrate dev` —
  интерактивная команда, в CI не подходит (для прода — `prod-migrate`).

## Google Play

- Play Developer API не создаёт приложения: первоначальное создание package и
  формы App content — только руками (чеклист `services/front/docs/google-play-setup.md`).
- `404 Package not found` от API = «приложения нет» **или** «service account не
  выдан в Play Console» — различить можно только по консоли.
- `r0adkll/upload-google-play` читает release notes **только** из файлов
  `whatsnew-<LOCALE>` непосредственно в `whatsNewDirectory` (рекурсивно и с
  другими именами — нет); в deploy.yml готовится `whatsnew/` из
  `release-notes/<locale>/default.txt`.
- `secret/set_secrets_for_front_services.pl` нацелен на старое репо
  `beartrando/tic-tac-toe-front` (нужно `beartrando/dodgepoint-front`).
- Секреты GitHub и локальный ключ: `secret/keys/googlePlay/google-play-key.json`
  (service account со старым именем `tictactoy-deploy@...`).

## Процесс

- Свежий клон: `docs/context` пуст — сначала восстанавливается/инициализируется вручную.
- `make reset` останавливает и удаляет **все** контейнеры и volumes на машине, не только проекта.
- turbo-кэш и логи сборки лежат в `services/*/.turbo/`.
- Сгенерированные `src/contracts/proto` и prisma-клиент не закоммичены. Перед сборкой
  сервиса их нужно сгенерировать (`make proto-generate`, `make prisma-generate`), иначе
  `pnpm --filter <svc> build` падает на отсутствующих типах (напр. `TracedBattle`, `PrismaClient`).
- `shared/elastic` — обычный workspace-пакет (не субмодуль), создан локально; отдельный
  репозиторий/субмодуль `beartrando/elastic` пока не заведён.

## Наблюдаемость

- До 2026-11-25 Tempo на `10.100.0.1` публиковал только `:3200`, OTLP-порты `4317/4318`
  не были проброшены — трейсы сервисов молча терялись (метрики шли, т.к. Prometheus
  принимает OTLP на уже проброшенном `:9090`). Исправлено в `platform/infra`.
- Каждый управляющий пакет порождает спаны (`ws.battle.request`, `grpc.engine.send`,
  `ws.battle.send` в боте) — при ~10 пакетах/с на игрока это основной объём трейсов в Tempo.
- Метрики OTel попадают в Prometheus с переводом имён: точки → `_`, суффикс единицы
  (`ms` → `_milliseconds`, `By` → `_bytes`), у монотонных счётчиков — `_total`.

- `opentelemetry-collector` в compose не удалять: это заглушка, которая принимает телеметрию через алиасы
  `tempo`/`prometheus` в сети `backend`, чтобы сервисы не падали с ошибками, когда Tempo/Prometheus
  платформы (`10.100.0.1`) недоступны. Exporter сейчас `debug`, данные дальше не уходят. Учти, что
  `extra_hosts: tempo/prometheus:10.100.0.1` у сервиса перебивает алиас, и такой сервис ходит мимо заглушки.

## Платформа на 10.100.0.1: только имена хостов (2026-11-28)

Postgres и pgbouncer вынесены из compose на хост платформы `10.100.0.1` (WireGuard `wg0`), туда же
смотрят kafka, elasticsearch, prometheus, tempo. В конфигах (`.env*`, дефолты в `src`) IP не пишем,
только имена: `kafka:9092`, `postgres:5432`, `pgbouncer:6432`, `http://elasticsearch:9200`, `http://tempo:4318`,
`http://prometheus:9090`. Имена резолвятся через общий якорь `x-platform-hosts` в начале каждого
docker-compose (`*.dist`, `docker-compose.yml`), сервисы подключают его через `extra_hosts: *platform-hosts`.
Новый хост платформы добавлять в якорь, а не в отдельные сервисы. Локальных `postgres`/`pgbouncer` в compose нет,
`depends_on: pgbouncer` ломает `docker compose` ("depends on undefined service").

## Env-файлы на сервере docker-compose деплоя

Деплой (`.github/workflows/deploy-docker-compose.yml`) запускает сервисы с `./services/.env.<service>` на сервере.
Эти файлы не в репозитории и сами не обновляются при смене `.env.dist`/дефолтов в коде: переменная, оставшаяся
в серверном env, перебивает новый дефолт. Пример: `BATTLE_PARTICIPANT_SPAWN_INVULNERABILITY=0` в
`services/.env.engine` выключал неуязвимость при появлении после смены дефолта на 5 (2026-12-01).
При изменении дефолта параметра — проверить/обновить серверный env.
