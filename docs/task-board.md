# Доска TheOshno
GitHub Issues и Projects — источник актуальных статусов. Этот файл описывает рабочий процесс, не является копией статусов.

Статусы: Backlog → To Do → In Progress → Code Review → Testing → Done. Blocked отмечается отдельно.
Каждый Issue содержит одного основного ответственного; оба разработчика работают на Java и C++.
PR с Closes #N, review второго автора, успешный CI, merge — условие закрытия.
Отчёты в docs/reports/YYYY-MM-DD-username.md с ссылками на Issue, PR, commit, файлы и результаты проверок.

## Backlog первого дня
| ID | Задача | Ответственный (предварительно) | Приёмка |
|---|---|---|---|
| MH-001 | Spring Boot и Maven Wrapper | @Imronaxl | Сборка, health endpoint |
| MH-002 | userver и CMake | @umedmukhitdinov | Сборка, health endpoint |
| MH-003 | Protobuf и gRPC сервер C++ | @Imronaxl | Ping отвечает на запрос |
| MH-004 | Java gRPC клиент | @umedmukhitdinov | REST вызывает C++ |
| MH-005 | PostgreSQL и Docker Compose | @Imronaxl (вместе) | Отдельные БД и healthchecks |
| MH-006 | Java CI | @Imronaxl | Сборка и тесты в CI |
| MH-007 | C++ CI | @umedmukhitdinov | Сборка и тесты в CI |
| MH-008 | Smoke-проверки инфраструктуры | @umedmukhitdinov (вместе) | Kafka, Redis, Elasticsearch, Prometheus, Grafana доступны |
| MH-009 | Проверка kind | @umedmukhitdinov (вместе) | Локальный кластер готов |
| MH-010 | Сквозная интеграция и отчёт | @Imronaxl (вместе) | Проверенный Ping, ссылки на тесты и PR |

Участники: @Imronaxl и @umedmukhitdinov. Совместные задачи выполняются обоими; основной ответственный указан ниже.
