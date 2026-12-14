# Zabbix Infrastructure Monitoring

![Zabbix](https://img.shields.io/badge/Zabbix-7.0_LTS-D40000)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420)
![Architecture](https://img.shields.io/badge/Architecture-ARM64-555555)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1)
![Nginx](https://img.shields.io/badge/Nginx-Web_server-009639)

Учебный проект по развёртыванию системы мониторинга информационной инфраструктуры на базе Zabbix. Стенд состоит из двух виртуальных машин Ubuntu Server, объединённых локальной сетью VirtualBox.

## Результат

![Пользовательская панель мониторинга](screenshots/06-dashboard/custom-dashboard.png)

Панель объединяет доступность серверов, состояние веб-мониторинга, загрузку CPU, использование памяти и список проблем.

| Проверка | Фактический результат |
|---|---|
| Nginx | High → Resolved; событие длилось 3 мин |
| CPU | Максимум 100%; Warning → Resolved; событие длилось 2 мин |
| Agent 2 | Красный → зелёный ZBX после перезапуска |

Длительность события — интервал между регистрацией и закрытием проблемы, а не задержка обнаружения.

В ходе практических испытаний проверены обнаружение остановки Nginx, превышение порога загрузки CPU, потеря связи с агентом и восстановление после устранения неисправностей. Подробные сценарии и результаты приведены в [testing/results.md](testing/results.md).

## Цель проекта

Развернуть центральный сервер мониторинга, подключить удалённый Linux-узел и проверить обнаружение неисправностей и восстановление работоспособности контролируемых сервисов.

## Реализованные возможности

- Мониторинг двух Linux-серверов с использованием Zabbix Agent 2.
- Сбор показателей CPU, RAM, дискового пространства и сетевой активности.
- HTTP-мониторинг Nginx с проверкой доступности страницы.
- Собственные триггеры недоступности веб-сервиса и высокой загрузки CPU.
- Эксперименты с остановкой Nginx, нагрузкой на процессор и остановкой агента.
- Пользовательская панель мониторинга с состоянием узлов, графиками и проблемами.
- Экспорт конфигурации узлов и сохранение примеров настроек служб.

## Архитектура

```mermaid
flowchart TD
    Internet((Internet))
    Mac[macOS / VirtualBox / Browser / SSH]
    subgraph Lab["LabNetwork: 192.168.56.0/24"]
        subgraph VM1[VM 1 — 192.168.56.10]
            Front[Apache + PHP / Zabbix frontend]
            Server[Zabbix Server]
            DB[(MySQL)]
            A1[Zabbix Agent 2]
        end
        subgraph VM2[VM 2 — 192.168.56.20]
            A2[Zabbix Agent 2]
            Nginx[Nginx]
        end
    end
    Mac -->|HTTP 80| Front
    Mac -->|SSH 22| VM1
    Mac -->|SSH 22| VM2
    Front <--> DB
    Server <--> DB
    Server -->|TCP 10050| A1
    Server -->|TCP 10050| A2
    Server -->|HTTP 80| Nginx
    VM1 -. NAT .-> Internet
    VM2 -. NAT .-> Internet
```

| Узел | IP-адрес | Назначение |
|---|---|---|
| `zabbix-server` | `192.168.56.10` | Zabbix Server, MySQL, Apache, Agent 2 |
| `monitored-host` | `192.168.56.20` | Agent 2, Nginx, stress-ng |

## Технологии

VirtualBox, Ubuntu Server 24.04 LTS ARM64, Netplan, OpenSSH, Zabbix 7.0.32 (ветка 7.0 LTS), Zabbix Agent 2, MySQL, Apache/PHP, Nginx, stress-ng.

## Документация

| Раздел | Содержание |
|---|---|
| [Архитектура](docs/architecture.md) | Компоненты, взаимодействие и порты |
| [Сеть](docs/network.md) | VirtualBox, Netplan, SSH |
| [Установка](docs/installation.md) | Развёртывание сервера и агента |
| [Мониторинг](docs/monitoring.md) | Узлы, веб-сценарий, триггеры |
| [Dashboard](docs/dashboard.md) | Состав панели мониторинга |
| [Устранение ошибок](docs/troubleshooting.md) | Проблемы при развёртывании |
| [Эксперименты](testing/results.md) | Проверки отказов и восстановления |
| [Источники](docs/sources.md) | Официальная документация |

## Структура репозитория

```text
zabbix-monitoring/
├── configs/         # Примеры конфигураций и экспорт узлов
├── screenshots/     # Скриншоты работы стенда
├── docs/            # Техническая документация
├── testing/         # Методика и результаты испытаний
├── README.md
└── .gitignore
```

[Каталог скриншотов](screenshots/README.md) · [Описание конфигураций](configs/README.md)

## Воспроизведение

1. Создать две ВМ с Ubuntu Server 24.04 LTS согласно [описанию архитектуры](docs/architecture.md).
2. Настроить [локальную сеть и SSH](docs/network.md).
3. Выполнить [установку Zabbix и агента](docs/installation.md).
4. Настроить [мониторинг](docs/monitoring.md) и [панель](docs/dashboard.md).
5. Провести [испытания](testing/results.md).

Файлы из `configs/` служат примерами настроек, а не полной резервной копией. Перед применением необходимо задать собственные пароли и при необходимости изменить IP-адреса и имена интерфейсов.

## Безопасность и ограничения

Стенд предназначен для локального обучения. Используются HTTP и незашифрованные пассивные проверки агента в изолированной сети. Для промышленной эксплуатации потребуются TLS, ограничения сетевого доступа, управление секретами, резервное копирование и дополнительные меры защиты. Пароли, SSH-ключи и образы виртуальных машин не входят в репозиторий.
