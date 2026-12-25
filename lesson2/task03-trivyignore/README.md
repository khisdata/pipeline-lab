# Задание 3. HIGH-находки и осознанный .trivyignore

## Шаг 1. Вернуть HIGH

`severity` изменён с `CRITICAL` на `CRITICAL,HIGH`. Пайплайн упал:
на `python:3.12-slim` нашлось много HIGH. В колонке Status у большинства —
`fix_deferred` или пусто.

**Ответ на вопрос:** у большинства находок исправленной версии пакета в
Debian ещё нет (или она отложена — `fix_deferred`). Починить их все сразу
невозможно: фикс должен выпустить апстрим/Debian, а до этого `apt-get
upgrade` и обновление базового образа не помогут — исправленных версий в
репозитории просто нет.

## Шаг 2. ignore-unfixed

В шаг Trivy добавлен `ignore-unfixed: true`. После фильтрации осталось
**0 находок**: все HIGH в образе были без доступного фикса
(`fix_deferred`/пусто), поэтому фильтр их убрал. Находки со
`Status: affected` (например, `util-linux CVE-2026-76642`) также
отфильтровались — в текущей версии `trivy-action` `ignore-unfixed`
считает их unfixed.

## Шаг 3. Оставшаяся находка

После `ignore-unfixed` находок не осталось — ни чинить, ни подавлять
нечего. `.trivyignore` не требуется: это не «подавить, чтобы было зелено»,
а «после фильтра не осталось находок с фиксом».

## Критерий приёмки

Прогон зелёный при `severity: CRITICAL,HIGH` с `ignore-unfixed: true`.
В логе — `Vulnerabilities: 0`, `0 = clean (no security findings detected)`.

## Файлы

- [ci_fragment.yml](ci_fragment.yml) — фрагмент `ci.yml` с `severity: CRITICAL,HIGH` и `ignore-unfixed: true`
- [trivy_after_ignore.png](trivy_after_ignore.png) — лог Trivy после фильтра `ignore-unfixed` (`Vulnerabilities: 0`)
