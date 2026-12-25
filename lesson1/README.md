# Занятие 1 — сквозной пайплайн: отчёт

Цепочка: `git push → Actions (lint → test → build → Trivy → push в GHCR) → JCR (pull-through) → docker compose up → curl /health`.

## Шаг 0. Подготовка

Репозиторий `khisdata/pipeline-lab` создан пустым, первый пуш — коммит
`6a1d8dc init: демо-приложение и стенд`. Скриншот состояния после первого
пуша не сохранился; приложен скриншот главной страницы репозитория
(даты первых коммитов — 3 days ago).

![](01_step0_repo.png)

## Шаг 2. lint + test

Зелёный прогон Actions #1 (`ci: lint и тесты`, `806b3bb`), в логе
`pytest` — `3 passed`.

![](02_step2_actions_green.png)

## Шаг 4. Trivy

Упавший прогон #3 (`ci: сканирование Trivy`, `f6acf47`): 9 CRITICAL CVE
на `python:3.8-slim`, `exit code 1`.

![](03_step4_trivy_failed.png)

Зелёный прогон #5 (`fix: убрать дублирующий FROM python:3.8-slim`,
`569e402`) после перехода на свежий базовый образ.

![](04_step4_trivy_fixed.png)

## Шаг 5. GHCR

Пакет `pipeline-lab` в GHCR, теги `latest` и `7a54a02...`, Public.

![](05_step5_ghcr_package.png)

## Шаг 7. Деплой

Вывод `curl` и `docker compose ps` — в файле
[`06_step7_curl_ps.txt`](06_step7_curl_ps.txt).

## Примечания

- `docker-compose.deploy.yml` использует тег `latest`; при необходимости
  деплоя конкретного коммита тег можно пинить на sha.
- В `ci.yml` Trivy запускается после push в GHCR: образ уже в реестре,
  но деплой ручной, поэтому уязвимый образ не уходит в прод.
- JCR (Artifactory) кэширует `latest` на TTL; после обновления тега в
  GHCR кэш `latest` в `docker-ghcr-cache` был сброшен, после чего
  `docker pull` подтянул актуальный образ (`7a54a02`).
