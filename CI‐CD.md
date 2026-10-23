# Сборка и проверки

## GitHub Actions
- [Автоматический CI](https://github.com/Traktor-2004/deadlineator/blob/main/.github/workflows/ci.yml): компиляция Python и модульные тесты.
- [Локальный runner](https://github.com/Traktor-2004/deadlineator/blob/main/.github/workflows/local-runner.yml): ручной запуск на собственном Windows-компьютере.

```mermaid
flowchart LR
  A[Коммит] --> B[GitHub Actions CI]
  B --> C[Компиляция]
  C --> D[Тесты]
  D --> E[Артефакт]
```

## Команды для локальной проверки
```powershell
py -3 -m compileall -q src scripts
py -3 -m unittest discover -s tests -v
py -3 src/server.py
```

Исторический CI GitFlic сохранён в исходном коде. Его успешный запуск не доказывает работу нового GitHub runner; состояние GitHub Actions проверяется отдельно.