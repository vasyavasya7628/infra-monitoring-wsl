Репозиторий содержит готовый шаблон для быстрого развертывания локальной инфраструктуры веб-сервера и системы мониторинга системных ресурсов хоста (CPU, RAM, Disk, Network) на базе Docker.
---
Технологический стек
 Контейнеризация: Docker, Docker-Compose (v3.8)
 Веб-сервер: Nginx (Alpine-based, легкий и производительный)
 Мониторинг: Prometheus (v2.47.0) — база данных временных рядов (TSDB)
 Сборщик системных метрик: Node Exporter (v1.6.1) — сборщик метрик ядра ОС Linux
---
📐 Архитектура проекта
<p align="center">
  <img src="https://github.com/user-attachments/assets/38af787f-29f7-4948-9812-606a4ed4a4ba" alt="Схема архитектуры проекта" max-width="100%">
</p>


1. Nginx (web_proxy): Принимает внешние HTTP-запросы на порту 8080 и отдает статическую веб-страницу.
2. Node Exporter (node_exporter): Работает внутри контейнера, собирает низкоуровневые метрики ОС Linux и экспортирует их по HTTP на порт 9100.
3. Prometheus: С заданной периодичностью (scrape_interval: 5s) опрашивает Node Exporter, забирает метрики и сохраняет их в своей TSDB. Доступен для анализа метрик на порту 9090.
---
🚀 Быстрый запуск
Инструкция:
1. Клонируйте репозиторий:
   ```bash
   git clone git@github.com:USERNAME/infra-monitoring-wsl.git
   cd infra-monitoring-wsl

1. Nginx (web_proxy): Принимает внешние HTTP-запросы на порту 8080 и отдает статическую веб-страницу.
2. Node Exporter (node_exporter): Работает внутри контейнера, собирает низкоуровневые метрики ОС Linux и экспортирует их по HTTP на порт 9100.
3. Prometheus: С заданной периодичностью (scrape_interval: 5s) опрашивает Node Exporter, забирает метрики и сохраняет их в своей TSDB. Доступен для анализа метрик на порту 9090.
---
🚀 Быстрый запуск
Инструкция:
1. Клонируйте репозиторий:
   ```bash
   git clone git@github.com:USERNAME/infra-monitoring-wsl.git
   cd infra-monitoring-wsl
   docker-compose up -d


🔍 Проверка работоспособности
Статический веб-сайт: откройте http://localhost:8080
Сборщик Node Exporter: откройте http://localhost:9100/metrics
Веб-интерфейс Prometheus: откройте http://localhost:9090
