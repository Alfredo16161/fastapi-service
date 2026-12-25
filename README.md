# fastapi-service

Домашнее задание по DevOps.

Сервис на FastAPI с двумя эндпоинтами:

- GET / — выводит приветствие.
- GET /health — проверяет работу сервиса.

Запуск через Docker Compose:

```bash
docker compose up --build -d
```

Остановка:

```bash
docker compose down
```

В GitHub Actions настроена автоматическая сборка контейнера и проверка двух эндпоинтов.
