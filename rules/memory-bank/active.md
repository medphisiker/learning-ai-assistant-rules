# Active Context: learning-ai-assistant

## Текущая задача
- [x] Подготовить архитектурный дизайн PoC по задаче [`tasks_descriptions/tasks/architectural_design.md`](tasks_descriptions/tasks/architectural_design.md)

## Фокус
- Зафиксирована целевая architecture-first схема PoC в [`docs/system-design.md`](docs/system-design.md).
- Подготовлены модульные спецификации в [`docs/specs/`](docs/specs) для orchestrator, retrieval, memory, tools, serving и observability.
- Подготовлены архитектурные диаграммы в [`docs/diagrams/`](docs/diagrams) для контекста, контейнеров, компонентов, workflow и data flow.

## Открытые вопросы
- Выбрать конкретный storage engine для метрик и metadata на этапе реализации.
- Определить, нужен ли отдельный reranker в первом implementation increment.
- Выбрать канонический формат fixed problem bank.
- Решить, нужен ли отдельный background worker для deferred AI jobs.
