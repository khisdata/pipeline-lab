# Занятие 1 — сквозной пайплайн: отчёт

## Кратко

Собрана цепочка `git push → GitHub Actions (lint → test → build → Trivy → push в GHCR) → Artifactory (кэш GHCR) → docker compose → curl`. В отчёте — шаги 0–7 с пояснениями и артефактами: скриншоты репозитория, Actions, падения/починки Trivy, пакета GHCR и вывод `curl`/`docker compose ps`.

## Что делали

Собрали сквозную цепочку от коммита до работающего контейнера:

    git push → GitHub Actions (lint → test → build → Trivy → push в GHCR)
             → JFrog Container Registry (remote-репозиторий, кэширует GHCR)
             → docker compose pull → up → curl /health

Цель — показать, что CI/CD, сканирование уязвимостей и реестр образов работают вместе, а не по отдельности.

## Шаг 0. Подготовка

Создан репозиторий `khisdata/pipeline-lab` (пустой, без README), в него выгружен код демо-приложения (`app/`), шаблоны (`templates/`), `docker-compose.yml` стенда JCR и `pytest.ini`. Первый коммит — `6a1d8dc init: демо-приложение и стенд`.

Стенд реестра — JFrog Container Registry (JCR): `docker compose up -d` поднимает два контейнера (`artifactory` и `artifactory-postgres`). Старый `artifactory-oss` из прошлой лабы остановлен, т.к. он не поддерживает docker-репозитории.

Скриншот `01_step0_repo.png` сделан на главной странице позже первого пуша и показывает историю из 10 коммитов, а не состояние репозитория сразу после первого пуша. В нём видны даты коммитов (`3 days ago`), по которым видно, что работа начата с первого коммита `6a1d8dc`; отдельный скриншот начального состояния не сохранился.

Файл: [`01_step0_repo.png`](01_step0_repo.png).

## Шаг 1. Локальный прогон

Перед тем как доверять CI, всё проверено руками: `ruff check .` и `pytest tests -v` — зелёные. Это гарантирует, что пайплайн не делает ничего, чего нельзя сделать локально.

## Шаг 2. lint + test

Создан `.github/workflows/ci.yml` с одной джобой `lint-test`: `actions/checkout`, `setup-python 3.12`, установка зависимостей, `ruff check app`, `pytest app/tests -v`.

Прогон **#1** (`806b3bb`, `ci: lint и тесты`) — зелёный, в логе `pytest` видно `3 passed`. Это подтверждает, что workflow синтаксически корректен и тесты проходят на раннере GitHub.

Файл: [`02_step2_actions_green.png`](02_step2_actions_green.png).

## Шаг 3. Сборка Docker-образа

В workflow добавлена вторая джоба `docker` с `needs: lint-test` — она стартует только после успешного `lint-test`. Образ собирается из `app/` с `--build-arg APP_VERSION=${{ github.sha }}`, тег — `ghcr.io/khisdata/pipeline-lab:${{ github.sha }}`. Пока образ просто собирается на раннере — проверяем, что Dockerfile рабочий.

## Шаг 4. Trivy: сканирование и фикс

В джобу `docker` добавлен шаг `aquasecurity/trivy-action@v0.36.0` с `severity: CRITICAL` и `exit-code: "1"`.

Прогон **#3** (`f6acf47`, `ci: сканирование Trivy`) **упал** — это ожидаемо: Dockerfile наследовал `python:3.8-slim`, а образ старый, поддержка прекращена. Trivy нашёл **9 CRITICAL CVE** и завершился с `exit code 1`, что и роняет пайплайн. Это хорошо: сканер уязвимостей становится частью пайплайна, а не отдельной процедурой «когда-нибудь потом».

Файл: [`03_step4_trivy_failed.png`](03_step4_trivy_failed.png).

Фикс: в `app/Dockerfile` базовый образ заменён на свежий (`python:3.12-slim`), убран дублирующий `FROM`. Прогон **#5** (`569e402`, `fix: убрать дублирующий FROM python:3.8-slim`) — зелёный, обе джобы (`lint-test` и `docker`) прошли.

Файл: [`04_step4_trivy_fixed.png`](04_step4_trivy_fixed.png).

## Шаг 5. Публикация в GHCR

В `permissions` добавлен `packages: write`. В джобу `docker` добавлены `docker/login-action@v3` (логин в `ghcr.io` по `GITHUB_TOKEN`) и `docker/build-push-action@v6` с `push: true`. Пушутся два тега: `ghcr.io/khisdata/pipeline-lab:${{ github.sha }}` и `...:latest`.

Пакет `pipeline-lab` появился в GHCR; сделан **Public**, чтобы Artifactory мог его забрать. Видны теги `latest` и `7a54a0260b67c6197987a84167b0eb241bd26239`.

Файл: [`05_step5_ghcr_package.png`](05_step5_ghcr_package.png).

## Шаг 6. Artifactory перед деплоем

JCR настроен как единая точка входа:

- **remote-репозиторий** `docker-ghcr` → `https://ghcr.io`, логин `khisdata`, токен из шага 0.3;
- **virtual-репозиторий** `docker` → включает `docker-ghcr`.

Проверка pull-through: `docker login localhost:8081` и `docker pull localhost:8081/docker/khisdata/pipeline-lab:latest` — образ скачался, JCR сходил в GHCR и закэшировал его в `docker-ghcr-cache`.

## Шаг 7. Деплой

Создан `docker-compose.deploy.yml` с образом `localhost:8081/docker/khisdata/pipeline-lab:latest`, порт `8080:8000`. После `docker compose up -d` приложение отвечает:

    $ curl -s localhost:8080/health
    {"status":"ok"}
    $ curl -s localhost:8080
    {"service":"demo-app","version":"7a54a0260b67c6197987a84167b0eb241bd26239"}

`version` совпадает с sha последнего коммита — значит, цепочка «коммит → CI → GHCR → JCR → контейнер» замкнулась. Полный вывод `curl` и `docker compose ps` — в файле [`06_step7_curl_ps.txt`](06_step7_curl_ps.txt).

## Примечания

- `docker-compose.deploy.yml` использует тег `latest`; при необходимости деплоя конкретного коммита тег можно пинить на sha.
- В `ci.yml` Trivy запускается после push в GHCR: образ уже в реестре, но деплой ручной, поэтому уязвимый образ не уходит в прод.
- JCR (Artifactory) кэширует `latest` на TTL; после обновления тега в GHCR кэш `latest` в `docker-ghcr-cache` был сброшен, после чего `docker pull` подтянул актуальный образ (`7a54a02`).
