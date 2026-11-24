# Workflow AI-агента и git

## Git — только чтение (важно)

AI-агент **не выполняет git-операции**: не коммитит, не пушит, не создаёт/переключает ветки,
не мержит, не делает reset/checkout. Полный git-жизненный цикл обеспечивает сервис **devorc**
(`make devorc`) — вмешательство агента нарушает его работу. От агента допустимо только чтение
состояния (`git status`, `git diff`, `git ls-files`, `git submodule status`). Любые git-действия —
исключительно по прямой команде оператора.

## Процесс

Пошаговый процесс (этапы 0.0–5) — рекомендательный, не обязательный (решение пользователя,
2026-11-24). `docs/workflow` теперь содержит архитектурные подходы проекта как образец для новых
проектов (`docs/workflow/architecture.md`), а не процесс работы агента.
Изменения в `docs/context` делаются свободно. Задачи ведутся в Plane (проект DODGEPOINT).

## Структура репозиториев

- Монорепо `infra` хранит gitlinks (mode 160000) всех субмодулей.
- Отдельные репозитории `beartrando/*`: все сервисы, `proto`, `make`, `shared/*`,
  `docs/context`, `docs/wiki`, `docs/workflow`.

## Конвенции git

- Ветка: `feature-<ID issue>-<описание>` (ID извлекается `make git-create-prs`).
- PR: в `dev`, title = имя ветки, body с `Related issue: #<ID>`.
- Коммит делается в том субмодуле, где изменён код; монорепо коммитит сдвиг gitlink'ов.

## make git-* команды

| target | что делает |
|---|---|
| `git-check-dev` | проверка: все репо на `dev` и worktree чист |
| `git-list-prs` | открытые PR по всем репо (gh) |
| `git-create-prs` | branch → commit → push → PR в dev → комментарий в issue со ссылками |
| `git-commit-all` / `git-push-all` / `git-commit-and-push-all` | коммит/пуш по всем репо (`COMMIT_MSG`) |
| `git-pull-all` | checkout dev + pull --ff-only во всех репо (требует чистоты) |
| `git-check-push-and-switch-dev` | проверит пуш, вернёт всё на dev |

## Полезное

- Главная доска проекта: https://github.com/users/beartrando/projects/2 (docs/wiki/notions.md).
- `make install` перед первым запуском: создаёт `.env`, compose, генерирует proto.
