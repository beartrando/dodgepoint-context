# Google Play — публикация dodgepoint

## Картина

- Фронт: `services/front` (Flutter, package `org.beartrando.dodgepoint`).
- Релизы: GitHub Actions `services/front/.github/workflows/deploy.yml`
  (push `uat` → трек **internal**, push `prod` → трек **production**).
- Инструменты Play Developer API: CLI `tools/play-publish` (сборка
  `pnpm --filter @tools/play-publish build`), make-цели `play-*`.
- Ручное создание приложения в Play Console: чеклист
  `services/front/docs/google-play-setup.md`.
- Документация CLI: `tools/play-publish/README.md`.

## Ключевые факты

- **API не умеет создавать приложение** в Play Console (в Android Publisher
  API v3 нет метода create application) — только edits для существующего
  package: listings, images, tracks, testers, dataSafety, reviews.
  Первоначальное создание и формы App content — руками (чеклист).
- **404 `Package not found`** означает либо «приложения нет», либо «service
  account не выдан в Play Console» — API не различает эти случаи.
- Первый релиз — только вручную через консоль (internal testing); после этого
  `make play-status` подтверждает доступ API.
- Google не принимает production без предварительного релиза через ранний
  трек (internal/closed).
- Стратегия треков проекта: **internal → closed testing → production**.
  Для personal-аккаунта разработчика closed testing обязателен:
  12 тестеров × 14 дней (состав тестеров — `make play-testers-sync`).

## Make-цели (`tools/play-publish.mk`)

| target | что делает |
|---|---|
| `play-build` | сборка CLI (tsc → dist) |
| `play-status` | треки/релизы, загруженные AAB, наличие listing |
| `play-release-wait track=... [version-code=] [timeout=]` | ждёт принятия релиза Play (для CI-verify) |
| `play-listing-sync dir=... [replace-images=1]` | тексты + картинки store listing |
| `play-testers-sync [track=closed] file=...` | замена состава тестеров трека |

Окружение: `GOOGLE_PLAY_KEY_FILE` (по умолчанию
`../secret/keys/googlePlay/google-play-key.json`) или
`GOOGLE_PLAY_SERVICE_ACCOUNT` (JSON-текст, в CI).

## CI (deploy.yml)

1. bump версии по тегу → тег `vX.Y.Z`;
2. сборка AAB (keystore/google-services из секретов);
3. release notes: `release-notes/<locale>/default.txt` → `whatsnew/whatsnew-<locale>`
   (action `r0adkll/upload-google-play` читает только `whatsnew-*` файлы
   непосредственно в `whatsNewDirectory`);
4. загрузка: uat → `internal`, prod → `production`;
5. **verify**: `play-publish release-wait --track <трек>` — job падает, если
   релиз halted/не принят за 600с.

Секреты front: `GOOGLE_PLAY_SERVICE_ACCOUNT`, `ANDROID_KEYSTORE_BASE64`,
`ANDROID_STORE_PASSWORD`, `ANDROID_KEY_PASSWORD`, `ANDROID_KEY_ALIAS`,
`GOOGLE_SERVICES_JSON`, `GH_PAT` (раскатывает
`secret/set_secrets_for_front_services.pl`).

## Грабли

- Service account называется `tictactoy-deploy@project-fa6c9779-dcad-4e55-a85.iam.gserviceaccount.com`
  — историческое имя проекта tic-tac-toe, ключ рабочий.
- `secret/set_secrets_for_front_services.pl` до сих пор указывает на репо
  `beartrando/tic-tac-toe-front` — перед прогоном заменить на
  `beartrando/dodgepoint-front`.
- Монорепо для sparse-checkout в deploy.yml — `beartrando/dodgepoint-infra`
  (не `dodgepoint`).
- Релиз в CI verify шаге опрашивает свежий read-only edit каждые 20с; edit
  создаётся и удаляется — параллельные ручные edits в консоли могут конфликтовать.
