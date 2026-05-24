# Effective Mobile — nginx → backend (Docker Compose)

## Структура

```
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

## Запуск

```bash
docker compose up --build -d
```

Переменные окружения для Docker Compose лежат в `.env` (пример: `.env.example`).

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ:

```
Hello from Effective Mobile!
```

## Остановка

```bash
docker compose down
```

## Как работает

- Пользователь обращается к `http://localhost` (порт 80 проброшен только у контейнера nginx).
- Nginx принимает запрос и проксирует путь `/` на сервис `backend` внутри docker-сети.
- Backend слушает `0.0.0.0:8080` и отвечает текстом `Hello from Effective Mobile!`.

Схема (упрощённо):

```
curl http://localhost
        |
        v
 [nginx контейнер] :80  --->  [backend контейнер] :8080
         (порт наружу)          (только внутри сети)
```

## Технологии

- Docker, Docker Compose
- Nginx (официальный образ)
- Python (http.server)
