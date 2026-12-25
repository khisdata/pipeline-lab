# Задание 2. Версия из git-тега

## Что сделано

В workflow добавлен триггер по тегам `v*` и подключён `docker/metadata-action@v5`.
Он сам формирует теги образа:

- `sha-<хэш>` — на каждый коммит;
- semver из git-тега (`v0.1.0` → `0.1.0`);
- `latest` — только при пуше в `main`.

Ручной `docker tag` / `docker push` убран: теги передаются из `metadata-action`
в `build-push-action` (`tags` + `push: true`).

`APP_VERSION` теперь передаётся как `github.ref_name`: при пуше тега в образ
попадает версия релиза (`v0.1.0`), при пуше в `main` — `main`.

`Trivy` сканирует образ по тегу из `metadata-action`, а не по захардкоженному
`github.sha`.

## Проверка

Образ с тегом `0.1.0` скачан через Artifactory и запущен:

    $ docker pull localhost:8081/docker/khisdata/pipeline-lab:0.1.0
    Status: Downloaded newer image for localhost:8081/docker/khisdata/pipeline-lab:0.1.0

    $ curl -s localhost:8080
    {"service":"demo-app","version":"v0.1.0"}

## Файлы

- [ci_fragment.yml](ci_fragment.yml) — фрагмент workflow с `metadata-action`
- [ghcr_tags.png](ghcr_tags.png) — теги пакета в GHCR: `latest`, `0.1.0`, `sha-...`
- [curl_tag.txt](curl_tag.txt) — вывод `curl` с версией из тега
