# Занятие 2 — задания

Практика по CI/CD: кэширование, версионирование образов, Trivy, сломанный
workflow, smoke-тест, promotion в Artifactory, откат и полный цикл.

| # | Задание | Кратко | Отчёт |
|---|---------|--------|-------|
| 1 | [task01-cache](task01-cache/README.md) | Кэш pip и Docker-слоёв в GitHub Actions | [README](task01-cache/README.md) |
| 2 | [task02-tag-version](task02-tag-version/README.md) | Версия образа из git-тега через `metadata-action` | [README](task02-tag-version/README.md) |
| 3 | [task03-trivyignore](task03-trivyignore/README.md) | HIGH-находки Trivy и `ignore-unfixed` / `.trivyignore` | [README](task03-trivyignore/README.md) |
| 4 | [task04-broken-pipeline](task04-broken-pipeline/README.md) | Починка сломанного workflow | [README](task04-broken-pipeline/README.md) |
| 5 | [task05-smoke-test](task05-smoke-test/README.md) | Smoke-джоба после сборки образа | [README](task05-smoke-test/README.md) |
| 6 | [task06-promotion](task06-promotion/README.md) | Promotion образа staging → release | [README](task06-promotion/README.md) |
| 7 | [task07-rollback](task07-rollback/README.md) | Откат на предыдущую версию без сборки | [README](task07-rollback/README.md) |
| 8 | [task08-full-cycle](task08-full-cycle/README.md) | Полный цикл с нуля: релиз 1.0.0, 1.0.1, откат | [README](task08-full-cycle/README.md) |

Итоговый пайплайн — в [`.github/workflows/ci.yml`](../.github/workflows/ci.yml),
стенд — в [`docker-compose.yml`](../docker-compose.yml), деплой — в
[`docker-compose.deploy.yml`](../docker-compose.deploy.yml).
