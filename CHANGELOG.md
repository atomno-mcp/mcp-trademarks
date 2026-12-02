# Changelog

Все заметные изменения фиксируются здесь. Формат — [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версии — [SemVer](https://semver.org/lang/ru/).

## [0.1.8] — 2026-12-03

### Fixed

- Поиск карточки по номеру свидетельства принимает префикс `№` и узкий неразрывный
  пробел. Справка уточняет, какой номер нужен для запроса.

## [0.1.7] — 2026-11-23

### Fixed

- Обновлён публичный адрес автора пакета.

## [0.1.6] — 2026-09-04

### Changed

- Карточка по номеру свидетельства разбирает живую вёрстку открытого реестра ФИПС: правообладатель, классы МКТУ, срок (в том числе продление), статус.
- Если документ есть, а содержательные поля разобрать нельзя — ответ `parse_failed` со ссылкой на первоисточник, не пустое «найдено».

## [0.1.5] — 2026-09-04

### Added

- Карточка товарного знака по номеру свидетельства из открытого реестра ФИПС (`get_trademark_status`). Ключ не нужен.
- Переменные `MCP_TRADEMARKS_FIPS_LOGIN` и `MCP_TRADEMARKS_FIPS_PASSWORD` для платного поиска по договору клиента с ФИПС.

### Changed

- Поиск по названию принимает учётку клиента ФИПС. Без учётки отвечает `source_not_configured`. Если учётка задана, а открытой спецификации обмена нет — `spec_closed`.
- Неверный ключ нашего размещения отвечает `invalid_credentials`.

## [0.1.0] — 2026-07-04

### Added

- Тонкий MCP-клиент `atomno-mcp-trademarks` (публичный клиент + hosted corporate API, тариф Pro).
- 4 тула через hosted API (тариф Pro): `search_trademark`, `assess_similarity`,
  `get_trademark_status`, `search_tmview`.
- Фильтр по классам МКТУ во всех поисковых тулах.
- Обязательный дисклеймер о справочном характере оценки сходства в каждом ответе.
- CLI argparse (`--help/--version/--transport/--host/--port/--log-level`), env `MCP_TRADEMARKS_*`.
- Метаданные для офиц. MCP Registry (`server.json` + workflow OIDC + маркер `mcp-name`), `glama.json`, `Dockerfile`.

[0.1.8]: https://github.com/atomno-mcp/mcp-trademarks/releases/tag/v0.1.8
[0.1.7]: https://github.com/atomno-mcp/mcp-trademarks/releases/tag/v0.1.7
