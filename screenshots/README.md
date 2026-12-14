# Скриншоты стенда

Снимки сгруппированы по этапам. Имена отражают видимое содержание, а не запланированные номера. Карта на стандартной панели скрыта в публичной копии.

## Инфраструктура

- [Выбор образа Ubuntu ARM64](01-infrastructure/ubuntu-arm64-download.png)
- [Две виртуальные машины](01-infrastructure/virtual-machines.png)
- [Подключение Host-only](01-infrastructure/host-only-adapter.png)
- [Параметры LabNetwork](01-infrastructure/labnetwork-settings.png)
- [Интерфейсы до настройки](01-infrastructure/host-network-before.png)
- [Применение Netplan на monitored-host](01-infrastructure/host-netplan-applied.png)
- [Ping с первой ВМ](01-infrastructure/ping-server-to-host.png)
- [Ping со второй ВМ](01-infrastructure/ping-host-to-server.png)
- [Проверка доступа в интернет](01-infrastructure/internet-connectivity.png)
- [SSH-подключения](01-infrastructure/ssh-connections.png)

## Установка

- [Репозиторий Zabbix](02-installation/zabbix-repository.png)
- [Версии компонентов сервера](02-installation/server-component-versions.png)
- [База и права MySQL](02-installation/mysql-database-grants.png)
- [Импорт 203 таблиц](02-installation/database-import.png)
- [Параметры подключения к БД](02-installation/server-configuration.png)
- [Работа служб сервера](02-installation/server-running-services.png)
- [Прослушиваемые порты](02-installation/listening-ports.png)
- [Мастер установки](02-installation/frontend-welcome.png)
- [Требования PHP](02-installation/php-requirements.png)
- [Сводка установки](02-installation/installation-summary.png)
- [Успешная установка](02-installation/frontend-install-success.png)
- [Стандартная панель (карта скрыта)](02-installation/initial-dashboard.png)
- [Локальный узел](02-installation/local-host.png)
- [Метрики локального узла](02-installation/local-latest-data.png)

## Агент и узлы

- [Версии компонентов второй ВМ](03-agent-configuration/host-component-versions.png)
- [Конфигурация агента](03-agent-configuration/agent-configuration.png)
- [Службы второй ВМ](03-agent-configuration/host-services.png)
- [Ручные запросы (включая разовую ошибку CPU)](03-agent-configuration/agent-cli-checks.png)
- [Страница Nginx](03-agent-configuration/nginx-homepage.png)
- [Настройки удалённого узла](03-agent-configuration/host-configuration.png)
- [Оба узла доступны](03-agent-configuration/both-hosts-available.png)
- [Метрики удалённого узла](03-agent-configuration/remote-latest-data.png)
- [График памяти](03-agent-configuration/memory-utilization-graph.png)

## Мониторинг

- [Веб-сценарий](04-monitoring/nginx-web-scenario.png)
- [HTTP-проверка OK](04-monitoring/nginx-monitoring.png)
- [Триггер Nginx](04-monitoring/nginx-trigger.png)
- [Триггер CPU](04-monitoring/cpu-trigger.png)

## Испытания

- [Остановка Nginx](05-failure-testing/nginx-service-stopped.png)
- [Обнаружение отказа Nginx](05-failure-testing/nginx-problem-detected.png)
- [Ошибка HTTP](05-failure-testing/nginx-http-error.png)
- [Закрытие проблемы Nginx](05-failure-testing/nginx-problem-resolved.png)
- [Запуск Nginx](05-failure-testing/nginx-service-started.png)
- [Повторный снимок закрытой проблемы](05-failure-testing/nginx-resolved-history.png)
- [Запуск stress-ng](05-failure-testing/cpu-stress-test.png)
- [CPU достигает 100%](05-failure-testing/cpu-load-graph.png)
- [Срабатывание Warning](05-failure-testing/cpu-problem-detected.png)
- [Закрытие проблемы CPU](05-failure-testing/cpu-problem-resolved.png)
- [Остановка агента](05-failure-testing/agent-service-stopped.png)
- [Красный ZBX](05-failure-testing/agent-unavailable.png)
- [Зелёный ZBX и вывод stress-ng](05-failure-testing/agent-recovered.png)

## Панель мониторинга

- [Пользовательская панель](06-dashboard/custom-dashboard.png)
- [Отказ Nginx на панели](06-dashboard/dashboard-problem.png)
- [Восстановление Nginx на панели](06-dashboard/dashboard-recovery.png)
