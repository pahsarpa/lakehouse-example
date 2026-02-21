<img align="center" width="430" height="130" src="dar-logo.png">

# Lakehouse Simple Example

## Introduction


Репозиторий для демонстрации основных компонентов Lakehouse архитектуры

---
## Project structure

- **docker** - Папка для сборки docker образов  
- **jupyter** - Jupyter notebooks
- **docker-compose.yml** - файл с конфигурацией сервисов для запуска в docker

## Инструкция запуска

1. Установить Docker (выбрать один из вариантов):
   - Docker Desktop Windows, macOS, and Linux [Docker Desktop Download](https://www.docker.com/products/docker-desktop/)
   - Docker Engine  on Linux https://docs.docker.com/engine/install/
2. Выполнить команду ```docker-compose up -d```

## Ссылки на ресурсы

- [Jupyter](http://localhost:8888/)
- [MinIO UI](http://localhost:9077/)
- [Spark History Server](http://localhost:18080/)
- [Spark Standalone Master UI](http://localhost:9090/)
- [Spark Session UI](http://localhost:4040/)
- [Trino](http://localhost:8084/ui/)
- PostgreSQL Iceberg Rest:
  - host: *localhost*
  - port: *5441*
  - database: *metastore_db*
  - user: *iceberg*
  - password: *iceberg*

