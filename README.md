# TheOshno

Учебный маркетплейс на Java и C++. Репозиторий организован как монорепозиторий для сервисов, protobuf-контрактов и локальной инфраструктуры.

## Структура

| Путь | Назначение | Состояние |
| --- | --- | --- |
| `services/commerce-service/` | Java-сервис на Spring Boot | Каркас и Actuator health endpoint готовы |
| `services/inventory-service/` | C++-сервис на userver | Каркас готовится в задаче #23 |
| `contracts/proto/` | Общие protobuf-контракты | Контракт Inventory Ping готовится в задаче #34 |
| `infra/` | Docker Compose и локальная инфраструктура | Две базы PostgreSQL настроены |

## Требования

- JDK 21 или новее в поддерживаемом диапазоне Spring Boot
- Docker Compose v2 для локальных баз данных
- Git для получения исходников

Maven отдельно устанавливать не нужно. Maven Wrapper скачает нужную версию Maven при первом запуске.

## Подготовка окружения

Создайте локальный файл переменных из шаблона.

```powershell
Copy-Item .env.example .env
```

Для macOS и Linux используйте `cp .env.example .env`. Значения шаблона предназначены только для локальной разработки. Файл `.env` исключён из Git.

## Запуск

Запустите отдельные базы commerce и inventory.

```sh
docker compose --env-file .env -f infra/docker-compose.yml up -d
docker compose --env-file .env -f infra/docker-compose.yml ps
```

Базы доступны с компьютера на портах `5432` и `5433`. Внутри сети Compose сервисы доступны по адресам `commerce-db:5432` и `inventory-db:5432`. Каркас commerce-service пока не подключён к базе данных.

Соберите и запустите Java-сервис из каталога `services/commerce-service/`.

```sh
bash ./mvnw --batch-mode verify
bash ./mvnw spring-boot:run
```

В Windows используйте `mvnw.cmd --batch-mode verify` и `mvnw.cmd spring-boot:run`.

Health endpoint отвечает по адресу <http://localhost:8080/actuator/health>.

## Порты и переменные

| Порт или переменная | Значение в `.env.example` | Назначение |
| --- | --- | --- |
| `8080` | — | HTTP commerce-service |
| `COMMERCE_DB_PORT` | `5432` | Порт базы commerce на компьютере |
| `INVENTORY_DB_PORT` | `5433` | Порт базы inventory на компьютере |
| `COMMERCE_DB_NAME` | `commerce` | Имя базы commerce |
| `COMMERCE_DB_USER` | `commerce` | Локальный пользователь базы commerce |
| `COMMERCE_DB_PASSWORD` | `local-only-change-me` | Локальный пароль базы commerce |
| `INVENTORY_DB_NAME` | `inventory` | Имя базы inventory |
| `INVENTORY_DB_USER` | `inventory` | Локальный пользователь базы inventory |
| `INVENTORY_DB_PASSWORD` | `local-only-change-me` | Локальный пароль базы inventory |

Compose публикует порты баз только на `127.0.0.1`. Для любого окружения за пределами локальной разработки задайте собственные секреты и настройки.

## Проверки

- Java-сборка и тест health endpoint: `bash ./mvnw --batch-mode verify` из `services/commerce-service/`
- Состояние PostgreSQL и healthchecks: `docker compose --env-file .env -f infra/docker-compose.yml ps`
- GitHub Actions собирает и тестирует Java-сервис при изменениях в нём и на feature-ветках.
