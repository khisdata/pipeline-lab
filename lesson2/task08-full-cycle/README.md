# Задание 8. Полный цикл с нуля (зачётное)

## Что сделано

1. В корень репозитория добавлен `.trivyignore` с комментарием-обоснованием (активных подавлений нет: HIGH-находки отфильтрованы `ignore-unfixed`). Пайплайн на `main` зелёный: run `51850327672`, финальный прогон после отчёта — run `51851407406` (`lint-test` → `docker`: build, Trivy, push в GHCR → `smoke`).
2. Выпущен релиз `v1.0.0`: тег `v1.0.0` на коммите `256dcf7`, CI зелёный — run `51850575401`. В GHCR появились теги `1.0.0` и `sha-256dcf7`, образ закэширован в Artifactory.
3. Образ `1.0.0` проведён через staging → release: получен через виртуальный репозиторий `docker` (кэш GHCR), загружен в `docker-staging-local`, продвинут в `docker-release-local` через `jf rt docker-promote ... --copy`.
4. Выполнен деплой из **release**-репозитория (`docker-compose.deploy.yml` → `localhost:8081/docker-release-local/pipeline-lab:1.0.0`):
   - `curl localhost:8080/health` → `{"status":"ok"}`;
   - `curl localhost:8080` → `{"feature":"new-version","service":"demo-app","version":"v1.0.0"}`;
   - `docker compose -f docker-compose.deploy.yml ps` → `demo-app` в состоянии `Up`.
5. Проверен полный цикл на версии `1.0.1` без ручной сборки: тег `v1.0.1` → зелёный CI (run `51850934403`) → загрузка образа в staging → promotion в release → деплой → `curl` показал `v1.0.1`.
6. Выполнен откат на `1.0.0` переключением тега в `docker-compose.deploy.yml` и `docker compose up -d`: 10,374 с (< минуты), `curl` снова показывает `v1.0.0`.

## Чек-лист самопроверки

- [x] в репозитории нет сломанных/лишних workflow — в `.github/workflows/` только `ci.yml`;
- [x] `.trivyignore` с осмысленным комментарием лежит в корне репозитория;
- [x] пайплайн зелёный по тегу (`v1.0.0` — run `51850575401`, `v1.0.1` — run `51850934403`) и по ветке `main` (run `51850327672`, финальный — run `51851407406`);
- [x] deploy-файл смотрит в release-репозиторий Artifactory (`localhost:8081/docker-release-local/pipeline-lab:1.0.0`);
- [x] откат к `1.0.0` занимает меньше минуты — 10,374 с.

## Скриншоты (по одному на пункт чек-листа)

- [01_workflows_no_broken.png](01_workflows_no_broken.png) — в `.github/workflows` только `ci.yml`, `broken.yml` отсутствует
- [02_trivyignore.png](02_trivyignore.png) — содержимое `.trivyignore` с комментарием
- [03_pipeline_green_branch_tag.png](03_pipeline_green_branch_tag.png) — зелёные прогоны на `main` и по тегам `v1.0.0`/`v1.0.1`
- [04_deploy_release.png](04_deploy_release.png) — `docker-compose.deploy.yml` смотрит в release Artifactory и контейнер `Up`
- [05_rollback_under_minute.png](05_rollback_under_minute.png) — откат на `1.0.0` и время меньше минуты

## Файлы

- [full_cycle_log.txt](full_cycle_log.txt) — полный лог команд, выводов `curl`, CI-прогонов и тайминга отката
