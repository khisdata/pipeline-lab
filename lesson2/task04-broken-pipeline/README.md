# Задание 4. Отладка сломанного pipeline

В `broken.yml` было три ошибки. Чинил по очереди, глядя в логи Actions.

## Ошибка 1 — отступ в YAML

GitHub написал `error in yaml syntax on line 24`, но на деле лишний отступ
был у строки `- run: ruff check app` (строка 26): она была вложена в предыдущий
`run` вместо того, чтобы стоять на одном уровне с соседними шагами. Выровнял
отступ — workflow начал запускаться.

Скриншот: [01_yaml_error.png](01_yaml_error.png)

## Ошибка 2 — заглавные буквы в имени образа

В `env.IMAGE` стояло `DEMO-APP`. Docker отказался собирать образ:
`repository name must be lowercase`. Перевёл имя в нижний регистр — `demo-app`.

Скриншот: [02_lowercase_error.png](02_lowercase_error.png)

## Ошибка 3 — push без логина в GHCR

Шаг `Push image` падал с `403 Forbidden` / `failed to authorize`: перед пушем
не было логина в реестр. Добавил `docker/login-action@v3` с `GITHUB_TOKEN`.

Скриншот: [03_push_error.png](03_push_error.png)

## Результат

После всех трёх исправлений `broken.yml` стал зелёным:

Скриншот: [04_green_run.png](04_green_run.png)

Затем `broken.yml` удалён — в `.github/workflows/` остался только `ci.yml`.
