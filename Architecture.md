# Архитектура

## Компоненты
```mermaid
flowchart TB
  B[Браузер] -->|HTTP| A[Python API]
  A --> R[Правила задач]
  R --> J[(Локальный JSON)]
```

## API
| Метод | Путь | Назначение |
| --- | --- | --- |
| `GET` | `/api/tasks` | Список задач |
| `POST` | `/api/tasks` | Создание |
| `PATCH` | `/api/tasks/{id}` | Смена статуса |

## Данные
`Task = { id, title, description, due_date, priority, team, status }`. Статусы: `backlog`, `in_progress`, `done`.

## Оценка приоритета
$$Score = \frac{Impact \times Urgency}{Effort}$$
Каждая величина оценивается от 1 до 5. Формула служит ориентиром для обсуждения, а не обещанием срока.