# Dojo

Статическая образовательная платформа с интерактивными курсами и статьями, работающая целиком в браузере (GitHub Pages).

## Возможности
- Пошаговая подача теории с закреплением после каждого блока.
- Интерактивные задачи с автопроверкой на **Go**, **C#**, **SQL** (PostgreSQL в браузере через PGlite), **JavaScript** и **Python**.
- Встроенный **Git-терминал** с визуализацией графа коммитов.
- Интерактивные статьи с калькуляторами, формулами KaTeX, схемами Mermaid, роадмапом и системой прогресса.

## Стек
- **Фронтенд:** React 18, TypeScript, Vite, React Router
- **Редактор и раннеры:** CodeMirror 6, PGlite, isomorphic-git, WASM-рантаймы Go и C#
- **Контент и схемы:** YAML (`js-yaml`), Zod, React Markdown, KaTeX, Mermaid, React Flow

## Запуск
```bash
npm install
npm run build:go-runtime   # опционально, нужен Go 1.22+
npm run dev
```

Проверка контента и продакшен-сборка:

```bash
npm run check
npm run build
npm run preview
```

## Структура
| Путь | Назначение |
| --- | --- |
| `courses/` | Исходники курсов в YAML |
| `articles/` | Интерактивные статьи и вычислительные модули |
| `src/` | Веб-приложение (React + TypeScript) |
| `runtimes/` | Сборка браузерных рантаймов (`go`, `cs`) |
| `tools/` | Валидатор контента (`check.ts`) и утилиты раскладки роадмапа |
| `docs/`, `skills/` | Руководства по созданию курсов и статей |

## Документация
- Как писать курсы — [`docs/AUTHORING.md`](docs/AUTHORING.md)
- Скиллы и правила оформления контента — [`skills/README.md`](skills/README.md)
