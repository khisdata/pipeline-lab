# Задание 2. Версия из git-тега

## Что сделано

- В `on.push` добавлены теги `tags: ['v*']` — workflow запускается и на пуш ветки `main`, и на пуш релизных тегов.
- Подключён `docker/metadata-action@v5`:
  - `type=sha,prefix=sha-` — тег `sha-<хэш>` на каждый коммит;
  - `type=semver,pattern={{version}}` — semver-тег из git-тега (`v0.1.0` → `0.1.0`);
  - `type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}` — `latest` только для ветки `main`.
- Ручной `docker tag`/`docker push` убран — теги приходят из `metadata-action` в `build-push-action` (`tags: ${{ steps.meta.outputs.tags }}`, `push: true`).
- `build-args: APP_VERSION=${{ github.ref_name }}` — при прогоне по тегу версия становится `v0.1.0`, при прогоне по `main` — `main`.
- `Trivy` сканирует образ по `image-ref: ${{ fromJSON(steps.meta.outputs.json).tags[0] }}` (после перехода на `metadata-action` теги изменились, это учтено).

## Проверка

```
$ docker pull localhost:8081/docker/khisdata/pipeline-lab:0.1.0
...
Status: Downloaded newer image for localhost:8081/docker/khisdata/pipeline-lab:0.1.0

$ curl -s localhost:8080
{"service":"demo-app","version":"v0.1.0"}
```

## Файлы

- [`ci_fragment.yml`](ci_fragment.yml) — фрагмент workflow с `metadata-action`;
- [`ghcr_tags.png`](ghcr_tags.png) — теги пакета в GHCR (`latest`, `0.1.0`, `sha-...`);
- [`curl_tag.txt`](curl_tag.txt) — вывод `curl` с версией из тега.
