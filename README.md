# pipeline-lab

Лабораторная по CI/CD: сквозной пайплайн от коммита до работающего контейнера.
Приложение собирается и сканируется в GitHub Actions, образы хранятся в GHCR и
JFrog Container Registry (Artifactory), деплой идёт через Docker Compose.

## Схема пайплайна

```text
git push / git tag
        ↓
GitHub Actions: lint → test → build → Trivy → push в GHCR
        ↓
Artifactory: docker-ghcr (кэш GHCR) → staging → release
        ↓
docker compose -f docker-compose.deploy.yml up -d → demo-app на :8080
```

## Структура

- `app/` — демо-приложение на Flask (`/` и `/health`) и тесты;
- `.github/workflows/ci.yml` — основной workflow: `lint-test`, `docker` (build,
  Trivy, push в GHCR), `smoke`;
- `docker-compose.yml` — локальный стенд JFrog Container Registry и PostgreSQL;
- `docker-compose.deploy.yml` — деплой образа из release-репозитория Artifactory;
- `.trivyignore` — правила подавления находок Trivy;
- `templates/` — заготовки для заданий;
- [`lesson1/`](lesson1/README.md) — занятие 1: сквозной пайплайн и отчёт;
- [`lesson2/`](lesson2/README.md) — занятие 2: задания 1–8 и отчёты по ним.

## Локальный стенд

```bash
docker compose up -d
```

- Artifactory UI: http://localhost:8082 (admin / password)
- Docker-реестр Artifactory: `localhost:8081`
- Проверка приложения после деплоя:

```bash
curl localhost:8080/health
curl localhost:8080
```

## CI/CD

Workflow запускается на push в `main` и на теги `v*`. Для тега `vX.Y.Z`
`docker/metadata-action` формирует теги образа `X.Y.Z` и `sha-<хэш>`, для
`main` — `latest` и `sha-<хэш>`. Образ проходит Trivy-скан и smoke-проверку,
затем его можно продвинуть из staging в release через `jf rt docker-promote`.

## Отчёты

- [Занятие 1](lesson1/README.md) — скриншоты шагов и вывод `curl`/`docker compose ps`;
- [Занятие 2](lesson2/README.md) — оглавление заданий и ссылки на отчёты.
