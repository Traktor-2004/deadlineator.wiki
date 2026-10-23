# Начало работы

## Требования
- Windows, Linux или macOS;
- Python 3.10+;
- Git.

Внешние Python-библиотеки не требуются.

## Запуск на Windows
```powershell
py -3 --version
py -3 scripts/seed_demo_data.py
py -3 src/server.py
```
Откройте http://127.0.0.1:8000. Подготовка не затрагивает существующие данные.

## Проверка
```powershell
py -3 -m unittest discover -s tests -v
```

Остановка сервера: `Ctrl+C`. Локальные данные хранятся в `data/tasks.json`, путь можно заменить переменной `DEADLINEATOR_DATA`.