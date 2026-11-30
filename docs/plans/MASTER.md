# wtf-agent-self-improvement-cycle — master plan

Оценки: S ~ час, M ~ день. Проект текстовый: гейт = проверка структуры и
читаемости, живые прогоны цикла на реальных репо = главная валидация.

## Rows

| Источник | Описание | Оценка | Статус |
|---|---|---|---|
| user 2026-11-30 | Извлечь цикл из OpenCode-скилла в отдельный harness-agnostic проект с wtf-префиксом | S | done 0.1.0 |
| scaffold | Прогнать цикл живьём минимум на двух разных harness'ах (OpenCode + второй: Claude Code/Codex/cron+CLI) — таблица адаптеров сейчас заявлена, но не верифицирована прогонами | M | open |
| scaffold | Решить публикацию: GitHub `wtfsoftware/wtf-agent-self-improvement-cycle` + релизный тег v0.1.0 | S | open — решение за пользователем (создание remote = публикация) |
| scaffold | Пример scout-prompt, заполненный для реального репо (кандидат: wtf-ui-audit), как sample в README | S | open |

## Что уже есть (не дублировать)

Контракт уровня C Autopilot (permissive commit по «строка плана + зелёные
гейты», decision-гейты явно), семь шагов цикла, stop-условия, анти-паттерны,
канонический scout-prompt, таблицы install/wiring, требования к репо-участнику.
