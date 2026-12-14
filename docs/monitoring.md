# Настройка мониторинга

## 1. Узлы

В Data collection → Hosts имеется локальный узел `Zabbix server`. Для второй ВМ создаётся новый узел:

| Поле | Значение |
|---|---|
| Host name | monitored-host |
| Visible name | Monitored Ubuntu Server |
| Host group | Linux servers |
| Template | Linux by Zabbix agent |
| Interface | Agent, 192.168.56.20:10050 |
| Status | Enabled |

Используется шаблон пассивных проверок, без суффикса active. Сервер самостоятельно опрашивает удалённого агента.

## 2. Системные показатели

В Monitoring → Latest data проверяется поступление данных с обоих узлов. Linux-шаблон обеспечивает сбор CPU utilization, CPU load, Memory utilization, доступной памяти, времени работы, дискового пространства, сетевых метрик и других показателей. Часть метрик появляется после обнаружения ресурсов.

## 3. Веб-сценарий

Data collection → Hosts → Web (в строке второй ВМ) → Create web scenario.

| Параметр сценария | Значение |
|---|---|
| Name | Nginx availability |
| Update interval | 30s |
| Attempts | 1 |
| Enabled | Yes |

Вкладка Steps → Add:

| Параметр шага | Значение |
|---|---|
| Name | Homepage |
| URL | http://192.168.56.20/ |
| Timeout | 5s |
| Required status codes | 200 |
| Required string | Welcome to nginx! |
| Retrieve mode | Body |
| Follow redirects | No (по фактическому YAML) |

Веб-сценарий автоматически формирует метрики, в том числе код ответа, время отклика и номер неудачного шага. При изменении страницы требуемую строку нужно адаптировать или убрать. Результат проверки доступен в Monitoring → Hosts → Web.

## 4. Собственные триггеры

Data collection → Hosts → Triggers (monitored-host) → Create trigger.

### Недоступность Nginx

- Name: `Nginx web server is unavailable`
- Severity: High
- OK event generation: Expression
- PROBLEM event generation mode: Single

```text
last(/monitored-host/web.test.fail[Nginx availability])<>0
```

`web.test.fail` возвращает 0 при успешном сценарии; ненулевое значение означает номер неудачного шага. При следующем успешном результате условие становится ложным и проблема закрывается.

### Высокая загрузка CPU

- Name: `Lab: CPU utilization exceeds 80%`
- Severity: Warning
- OK event generation: Expression
- PROBLEM event generation mode: Single

```text
avg(/monitored-host/system.cpu.util,2m)>80
```

Проверяется средняя загрузка по имеющимся измерениям за последние две минуты. При снижении среднего до 80% или ниже условие перестаёт выполняться. Это дополнительное учебное правило, а не замена стандартных триггеров Linux-шаблона.

## 5. Экспорт и восстановление конфигурации

В Data collection → Hosts выбрать оба узла → Export → YAML. Экспорт `configs/zabbix_export_hosts.yaml` предназначен для переноса настроек узлов, собственных триггеров и веб-сценариев. Связанные стандартные шаблоны должны присутствовать в целевой системе. При импорте в существующий стенд проверить соответствие узлов, правила обновления и удаления; не включать удаление существующих объектов без необходимости.

Из публичной копии YAML удалены координаты инвентаризации; остальные настройки экспорта сохранены. Экспорт не содержит всей истории мониторинга и не заменяет резервное копирование базы. Настройки пользовательской панели описаны отдельно в [dashboard.md](dashboard.md).

## Подтверждение

- [Два доступных узла](../screenshots/03-agent-configuration/both-hosts-available.png)
- [Метрики удалённого узла](../screenshots/03-agent-configuration/remote-latest-data.png)
- [График памяти](../screenshots/03-agent-configuration/memory-utilization-graph.png)
- [Веб-сценарий](../screenshots/04-monitoring/nginx-web-scenario.png) и [успешная проверка](../screenshots/04-monitoring/nginx-monitoring.png)
- [Триггер Nginx](../screenshots/04-monitoring/nginx-trigger.png) и [триггер CPU](../screenshots/04-monitoring/cpu-trigger.png)
