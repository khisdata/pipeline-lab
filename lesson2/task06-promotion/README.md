# Задание 6. Promotion: staging → release

## Что сделано

В JCR созданы два локальных Docker-репозитория: `docker-staging-local` и `docker-release-local`. Образ `pipeline-lab:0.1.0` залит в staging, затем проведён promotion в release через jfrog CLI с `--copy` (по умолчанию образ перемещается, а нам нужна копия в release).

## Promotion

    $ jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag=0.1.0 --copy
    Promoted image pipeline-lab to: docker-release-local repository.

    $ jf rt s "docker-release-local/"
    Found 14 artifacts.

В `docker-release-local/pipeline-lab/0.1.0/` — `list.manifest.json`, манифест, конфиг и слои образа. Полный вывод — в [promote_log.txt](promote_log.txt).

## Деплой из release

`docker-compose.deploy.yml` переключён на `localhost:8081/docker-release-local/pipeline-lab:0.1.0` — копия в [deploy_compose.yml](deploy_compose.yml).

    $ curl -s localhost:8080
    {"service":"demo-app","version":"v0.1.0"}

## Ответ на вопрос

`docker push` сразу в release — это запись в прод-репозиторий без контроля. Promotion — отдельный шаг: образ сначала попадает в staging, проверяется (smoke, ручной просмотр), и только потом переносится в release. Выигрываем контроль: в release попадает только проверенное, плюс есть история (кто, когда, какой тег продвинул) и возможность отката — в release не уедет случайно непроверенный образ.

## Файлы

- [promote_log.txt](promote_log.txt) — вывод `jf rt docker-promote` и `jf rt s "docker-release-local/"`
- [deploy_compose.yml](deploy_compose.yml) — обновлённый `docker-compose.deploy.yml` (release)
