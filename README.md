# Lab 3 - Nginx + PostgreSQL

## Запуск

```bash
cp .env.template .env
docker compose up --build
```

Остановка: `docker compose down`

## Структура

```
.
├── docker-compose.yml
├── nginx/
│   ├── Dockerfile
│   ├── conf.d/
│   └── index.html
├── .env.template
└── .env
```
