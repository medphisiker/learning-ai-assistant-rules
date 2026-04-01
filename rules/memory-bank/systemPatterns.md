# System Patterns

## Архитектурные принципы
- LLM отвечает за reasoning, генерацию и диалог, а детерминированные слои отвечают за исполнение, валидацию и side effects.
- Все операции записи в пользовательские артефакты проходят через explicit confirm, preview и post-check.
- Архитектура строится как orchestration-first система с разделением ролей assistant, interviewer и mentor.
- Недоверенный контент из заметок и web-источников изолируется как untrusted input и не влияет напрямую на policy и tool allowlist.

## Ключевые паттерны
- Agent orchestrator с режимами и role-scoped state.
- Retrieval-слой для заметок, тегов и внешних материалов с инкрементальным обновлением индекса.
- Tool-gated execution для Obsidian write, web search, sandbox и persistence.
- Dual persistence: markdown-отчёты для человека и LLM, численные метрики для UI и аналитики.
- Graceful degradation при недоступности LLM или внешних сервисов.

## Структура проекта
- [`README.md`](README.md) — обзор продукта, PoC-сценарии и high-level архитектура.
- [`docs/product-proposal.md`](docs/product-proposal.md) — цели, сценарии, метрики и продуктовые ограничения.
- [`docs/governance.md`](docs/governance.md) — risk register, data policy и guardrails.
- [`docs/system-design.md`](docs/system-design.md) — целевой архитектурный документ стадии design.
- [`docs/diagrams/`](docs/diagrams) — C4, workflow и data flow диаграммы.
- [`docs/specs/`](docs/specs) — модульные технические спецификации.
