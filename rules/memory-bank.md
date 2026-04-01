# Управление Банком Памяти проекта learning-ai-assistant

Этот документ определяет локальную политику работы с Memory Bank проекта и дополняет глобальный регламент из [`memory-bank.md`](../../../../../.kilocode/rules/memory-bank.md).

## Назначение
- хранить актуальный продуктовый, архитектурный и операционный контекст проекта;
- фиксировать текущий фокус работы по задачам из [`tasks_descriptions/tasks/`](tasks_descriptions/tasks/);
- обеспечивать согласованность между архитектурными документами в [`docs/`](docs/) и текущими планами.

## Состав локального Memory Bank
- [`active.md`](.kilocode/rules/memory-bank/active.md) — текущая активная задача, фокус и открытые вопросы;
- [`product.md`](.kilocode/rules/memory-bank/product.md) — продуктовая цель и ценность PoC;
- [`systemPatterns.md`](.kilocode/rules/memory-bank/systemPatterns.md) — ключевые архитектурные паттерны и принципы;
- [`techContext.md`](.kilocode/rules/memory-bank/techContext.md) — стек, инфраструктурные ограничения и внешние зависимости;
- [`progress.md`](.kilocode/rules/memory-bank/progress.md) — история значимых изменений;
- [`gitContext.md`](.kilocode/rules/memory-bank/gitContext.md) — карта репозиториев и правила навигации.

## Правила обновления
1. Перед архитектурной работой читать [`active.md`](.kilocode/rules/memory-bank/active.md) и [`systemPatterns.md`](.kilocode/rules/memory-bank/systemPatterns.md).
2. После согласования архитектурных решений синхронизировать как минимум [`active.md`](.kilocode/rules/memory-bank/active.md), [`systemPatterns.md`](.kilocode/rules/memory-bank/systemPatterns.md) и [`progress.md`](.kilocode/rules/memory-bank/progress.md).
3. Не дублировать детальные проектные документы: вместо этого ссылаться на [`README.md`](README.md), [`docs/product-proposal.md`](docs/product-proposal.md) и будущие артефакты в [`docs/system-design.md`](docs/system-design.md).
4. Если появляются новые ограничения, NFR или открытые вопросы, фиксировать их в локальном Memory Bank до передачи задачи в режим реализации.
