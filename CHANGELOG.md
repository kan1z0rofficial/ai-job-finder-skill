# Changelog

Формат: [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/), версии по [SemVer](https://semver.org/lang/ru/).

## [1.4.1] — 2026-12-14

### Исправлено

- `scripts/format_results.py`: итог Markdown показывает символ валюты из вакансий вместо фиксированного ₽; при смешанных валютах медиана не выводится.
- `tests/test_format_results.py`: тесты на USD, KZT и смешанные валюты в итоге.
- `scripts/hh_url.py`, `scripts/hh_api.py`: `flexible` больше не превращается в `hybrid`; для гибрида фильтр `schedule` не передаётся; User-Agent берётся из одной версии (1.4.1).
- `scripts/salary_report.py`: предупреждение о выборке меньше 10 вакансий с зарплатой в Markdown и поле `small_sample` в JSON-отчёте.
- `INSTALL.md`, `README.md`, `README.en.md`, `SKILL.md`, `SKILL.en.md`: установка в OpenCode; английская версия упоминает `hh_url.py` и `hh_api.py`.
- `scripts/check_contract.py`: проверки установки в OpenCode, паритета RU/EN и версии в User-Agent.

## [1.4.0] — 2026-11-10

### Добавлено

- `SKILL.en.md` — англоязычный скилл для международного рынка: LinkedIn, Indeed, Glassdoor, карьерные страницы и hh.ru для России/СНГ.
- `references/sources-intl.md` — параметры URL, ограничения площадок и правила дедупликации.
- Проверки английского frontmatter и обязательных правил в `check_contract.py`.

### Изменено

- README и README.en: установка английской версии и обновлённая структура.
- Roadmap закрыт полностью.

## [1.3.0] — 2026-11-10

### Добавлено

- `scripts/salary_report.py` — отчёт по зарплатам: медиана, 25/75-й процентили, минимум и максимум, разрезы по городам, опыту, формату и работодателям.
- Фильтр по периоду публикации (`--from` / `--to`) и защита от смешивания валют.
- `tests/test_salary_report.py` — 16 тестов на процентили, фильтры, разрезы и CLI.
- В `references/output.md` — правила отчёта и ограничения выборки.

### Изменено

- `SKILL.md`: отдельный режим «отчёт по рынку» и правило про размер выборки.
- README и README.en: примеры отчёта.

## [1.2.0] — 2026-11-10

### Добавлено

- `scripts/hh_api.py` — поиск через официальный API hh.ru с пагинацией, фильтрами и нормализацией в общую схему.
- Поддержка токена приложения (`--token` или `HH_ACCESS_TOKEN`) и понятная ошибка при `403` с откатом на веб-поиск.
- `tests/test_hh_api.py` — 11 тестов на параметры, нормализацию, пагинацию и CLI.
- В `references/sources.md` — раздел про API, маппинг полей и ограничения.

### Изменено

- `SKILL.md` предпочитает API при наличии shell и токена, иначе использует веб-поиск.
- README и README.en: примеры API и ограничения.

## [1.1.0] — 2026-11-10

### Добавлено

- `references/output.md` — единая схема результата: поля запроса, вакансии, сводка, правила CSV.
- `scripts/format_results.py` — конвертация JSON в CSV, Markdown или нормализованный JSON, пересчёт медианы.
- `tests/test_format_results.py` — 13 тестов на медиану, форматирование, валидацию и CLI.
- В `SKILL.md` добавлен режим машинного вывода: JSON/CSV по схеме, без выдуманных значений.

### Изменено

- README и README.en: раздел про JSON/CSV, обновлённая структура и roadmap.

## [1.0.0] — 2026-11-10

Первая версия с репозиторной обвязкой.

### Добавлено

- Скилл `SKILL.md` для поиска вакансий: параметры, источники, формат ответа, правила безопасности.
- Плагин и маркетплейс Claude Code (`.claude-plugin/`) — установка командой `/plugin install`.
- `INSTALL.md` с инструкциями для Claude Code, Claude Projects, OpenClaw, Codex, ChatGPT и Kimi.
- `references/sources.md` — параметры URL и правила фильтрации по источникам.
- `scripts/hh_url.py` — генератор ссылок hh.ru с area-id, опытом, графиком и зарплатой.
- `scripts/check_contract.py` — статическая проверка frontmatter, ссылок и согласованности файлов.
- `evals/cases.json` и `scripts/run_evals.py` — поведенческие кейсы и опциональный прогон через LLM.
- CI: контрактные проверки и юнит-тесты на каждый push и pull request.
- `README.en.md`, `CONTRIBUTING.md`, `SECURITY.md`, шаблоны issue.

### Исправлено

- Опечатка в пути установки Claude Code (`ai-job-finder-skillh`).
- `SKILL.md` ссылался на README.md вместо INSTALL.md.
- Устаревшее описание структуры репозитория в README.

## [0.1.0] — 2026-10-29

- Первый публичный релиз: `SKILL.md`, `README.md`, `INSTALL.md`, `LICENSE`.
