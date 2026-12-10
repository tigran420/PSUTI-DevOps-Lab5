
# Лабораторная работа № 5 — вариант 22
## Инструкция по запуску

### 1. Требования

Для запуска приложения на компьютере необходимы:

- Docker Engine 29.10.1 или совместимая версия.
- Docker Compose Plugin v5.8.0 или совместимая версия.
- Git для клонирования репозитория.
- Доступ к интернету для загрузки Docker-образов, библиотеки Leaflet и карт OpenStreetMap.
- Свободный порт 8080.

На Windows можно использовать Docker Desktop с поддержкой Docker Compose.

### 2. Получение проекта

В терминале выполнить:

```bash
git clone https://github.com/tigran420/PSUTI-DevOps-Lab5.git
```

Перейти в папку проекта:

```bash
cd PSUTI-DevOps-Lab5
```

### 3. Запуск приложения

Проверить конфигурацию:

```bash
docker compose config
```

Запустить все компоненты:

```bash
docker compose up -d
```

При первом запуске Docker автоматически загрузит необходимые образы, создаст контейнеры, сеть и хранилище базы данных.

### 4. Проверка запуска

Выполнить:

```bash
docker compose ps
```

Контейнеры `db`, `backend` и `frontend` должны иметь статус Up. Для базы данных и backend ожидается статус healthy.

Проверить готовность backend:

```bash
curl http://localhost:8080/health/ready
```

### 5. Открытие приложения

Открыть браузер и перейти по адресу:

http://localhost:8080

### 6. Остановка приложения

Для остановки контейнеров выполнить:

```bash
docker compose down
```

Данные базы данных сохраняются в Docker volume `postgres_data`.

Для полного удаления контейнеров вместе с данными базы используется:

```bash
docker compose down -v
```

Внимание: команда с параметром `-v` удаляет сохранённые данные базы данных.

---

## Используемые компоненты и версии

| Компонент | Версия |
|---|---|
| Docker Engine | 29.10.1 (проверенная версия) |
| Docker Compose | 5.8.0 (проверенная версия) |
| Frontend | HTML5, CSS3, JavaScript |
| Leaflet | 1.9.4 |
| Nginx | 1.31.10 (образ nginx:alpine) |
| Backend | kazan-events 1.0.0 |
| Docker-образ backend | ghcr.io/nelkor/kazan-events:latest |
| PostgreSQL | 17.11 |
| PostGIS | 3.6 |
| Docker-образ базы данных | postgis/postgis:17-3.6 |
| Картографические данные | OpenStreetMap |

Примечание: версии Docker Engine и Docker Compose указаны по проверенному окружению разработки. Для Nginx и backend в Docker Compose используются теги образов `alpine` и `latest`, поэтому при последующей загрузке могут быть получены более новые версии.

