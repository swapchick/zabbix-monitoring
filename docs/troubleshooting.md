# Возникшие ошибки и способы устранения

## 1. Внешний ping не проходит

**Симптом:** 100% потерь при ping 8.8.8.8 и google.com; связь между ВМ работала без потерь.

**Диагностика:**

```bash
sudo apt update
curl -I --connect-timeout 10 https://repo.zabbix.com
ip route
```

**Результат:** репозитории Ubuntu доступны, HTTPS-запрос к репозиторию Zabbix вернул HTTP 200. Доступ к необходимым ресурсам подтверждён; сетевую конфигурацию не меняли. Точная причина отсутствия внешнего ICMP-ответа не установлена.

## 2. Изменился SSH host key

**Симптом:** `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`, затем `Host key verification failed`.

Вероятная причина — повторное использование IP-адреса от предыдущего виртуального стенда. Сначала в локальной консоли соответствующей ВМ проверяется отпечаток ключа:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Только при совпадении ожидаемого отпечатка на Mac удалить старую запись для нужного IP и повторить соединение:

```bash
ssh-keygen -R 192.168.56.10
ssh zabbix-server@192.168.56.10
```

**Результат:** SSH-подключение установлено. Проверку ключей не следует отключать.

## 3. Ошибка авторизации MySQL

**Симптом:** `ERROR 1045 (28000): Access denied for user 'zabbix'@'localhost'` во время импорта структуры БД.

Проверить наличие пользователя из административной консоли MySQL:

```sql
SELECT user, host, plugin FROM mysql.user WHERE user = 'zabbix';
```

При наличии пользователя задать новый собственный пароль (вместо `CHANGE_ME`):

```sql
ALTER USER 'zabbix'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
```

Проверить вход отдельно:

```bash
mysql -u zabbix -p zabbix
```

Затем при пустой базе повторить импорт и указать новый пароль в конфигурации сервера и веб-интерфейсе. Если таблицы уже имеются, сначала проверить полноту импорта. При повторном импорте соблюдать требования к log_bin_trust_function_creators из [инструкции установки](installation.md).

**Результат:** авторизация и импорт структуры БД успешно завершены. Точная первоначальная причина ошибки авторизации не подтверждена.

## 4. Разовый отказ ручного запроса CPU

При `zabbix_get -s 192.168.56.20 -k system.cpu.util` получен `ZBX_NOTSUPPORTED: Received empty response`. В том же сеансе `agent.ping`, `system.hostname` и `system.uptime` возвращали значения. Точную причину по имеющимся материалам установить нельзя; позднее CPU успешно отображался в Zabbix. При повторении ошибки проверить журнал агента, разрешённые адреса и ключ метрики.

[Ручная проверка](../screenshots/03-agent-configuration/agent-cli-checks.png) · [Фактический график CPU](../screenshots/05-failure-testing/cpu-load-graph.png)
