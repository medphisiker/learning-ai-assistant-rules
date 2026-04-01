# Technical Context

## Технологический стек
- **Язык**: Python 3.13+ согласно [`pyproject.toml`](pyproject.toml:1).
- **Менеджер пакетов**: структура проекта указывает на Python-проект без зафиксированного менеджера зависимостей; для PoC это нужно уточнить в архитектуре.
- **Основные библиотеки**: пока не зафиксированы в [`pyproject.toml`](pyproject.toml:1), архитектура должна определить целевые фреймворки orchestration, retrieval и serving.

## Среда разработки
- **ОС**: Linux.
- **IDE**: VS Code.
- **Управление стеком**: HSM-first workflow согласно [`README.md`](README.md:93).

## Внешние зависимости
- LLM provider API.
- Web search интеграция.
- Obsidian vault пользователя.
- Docker sandbox для запуска решений и тестов.
- Хранилище markdown-отчётов и БД метрик.
