# Развёртывание Zabbix

Инструкция для чистого учебного стенда Ubuntu Server 24.04 LTS ARM64. Не выполнять повторно создание базы и импорт SQL на уже работающем сервере. Использовать [официальный генератор команд](https://www.zabbix.com/download) при изменении ОС или версии Zabbix.

## 1. Подключение репозитория на обеих ВМ

```bash
cat /etc/os-release
dpkg --print-architecture
sudo apt update
sudo apt upgrade -y
sudo apt install wget -y
wget https://repo.zabbix.com/zabbix/7.0/ubuntu-arm64/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo apt update
```

## 2. Установка сервера (VM 1)

```bash
apt-cache policy zabbix-server-mysql
sudo apt install -y zabbix-server-mysql zabbix-frontend-php \
  zabbix-apache-conf zabbix-sql-scripts zabbix-agent2 zabbix-get mysql-server
sudo systemctl enable --now mysql
sudo mysql
```

В консоли MySQL создать базу и локального пользователя. `CHANGE_ME` заменить собственным сильным паролем, корректно экранированным для SQL; не использовать опубликованный пример буквально.

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
EXIT;
```

Импорт структуры в пустую базу:

```bash
set -o pipefail
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
echo $?
```

После успешного импорта (код возврата 0):

```bash
sudo mysql -e "SELECT COUNT(*) AS tables_count FROM information_schema.tables WHERE table_schema='zabbix';"
sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"
```

Если импорт завершился ошибкой, проверить её до запуска Zabbix; не выполнять импорт поверх уже заполненной базы. Вернуть параметр MySQL в исходное безопасное состояние после завершения или отмены импорта.

## 3. Настройка Zabbix Server

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Изменить существующие параметры, не дублируя их:

```ini
DBName=zabbix
DBUser=zabbix
DBPassword=CHANGE_ME
```

Указать фактический пароль MySQL. Файл `configs/zabbix_server.conf.example` содержит только выбранные настройки без реального пароля; его следует использовать как справочник, а не безусловную замену системной конфигурации.

```bash
sudo systemctl restart zabbix-server zabbix-agent2 apache2
sudo systemctl enable zabbix-server zabbix-agent2 apache2
systemctl is-active mysql zabbix-server zabbix-agent2 apache2
systemctl status zabbix-server --no-pager
sudo ss -lnt
```

Проверка: четыре службы активны, Zabbix Server работает, порты 80, 10050 и 10051 прослушиваются. При ошибке посмотреть `/var/log/zabbix/zabbix_server.log`.

## 4. Веб-интерфейс

Открыть на Mac `http://192.168.56.10/zabbix`.

Пройти Welcome → Check of pre-requisites → Configure DB connection → Settings → Pre-installation summary → Install.

| Поле | Значение |
|---|---|
| Database type | MySQL |
| Database host | localhost |
| Database port | 0 (стандартный) |
| Database name | zabbix |
| User | zabbix |
| Password | Собственный пароль MySQL |
| Server name | Zabbix Monitoring Lab |
| Time zone | Europe/Moscow |
| Language | English |

Первоначальная учётная запись веб-интерфейса — `Admin` со стандартным паролем `zabbix`. После входа заменить пароль. Проверить локальный узел в Data collection → Hosts и поступление данных в Monitoring → Latest data.

## 5. Удалённый агент (VM 2)

После подключения репозитория из пункта 1:

```bash
sudo apt install -y zabbix-agent2 nginx stress-ng
sudo cp /etc/zabbix/zabbix_agent2.conf /etc/zabbix/zabbix_agent2.conf.bak
sudo nano /etc/zabbix/zabbix_agent2.conf
```

Изменить существующие параметры:

```ini
Server=192.168.56.10
# ServerActive=127.0.0.1
Hostname=monitored-host
```

Параметр ServerActive оставлен закомментированным для пассивного мониторинга. Проверить отсутствие других активных определений ServerActive, включая подключаемые конфигурации.

```bash
sudo systemctl restart zabbix-agent2
sudo systemctl enable zabbix-agent2
sudo systemctl enable --now nginx
systemctl is-active zabbix-agent2 nginx
sudo ss -lnt
```

На VM 1 проверить доступ к удалённому агенту и Nginx:

```bash
zabbix_get -s 192.168.56.20 -k agent.ping
zabbix_get -s 192.168.56.20 -k system.hostname
zabbix_get -s 192.168.56.20 -k system.cpu.util
zabbix_get -s 192.168.56.20 -k 'vm.memory.size[total]'
curl -I http://192.168.56.20/
```

Ожидаются ответ `1` для agent.ping, имя узла и числовые метрики; Nginx возвращает HTTP 200.

В фактическом стенде импорт создал 203 таблицы, а установленная версия Zabbix — 7.0.32. При ручном запросе `system.cpu.util` однажды получен `ZBX_NOTSUPPORTED`; другие запросы в том же сеансе успешны. Позднее CPU собирался в веб-интерфейсе и достиг 100% в тесте. Причина разового отказа не установлена.

**Подтверждения:** [версии сервера](../screenshots/02-installation/server-component-versions.png), [импорт БД](../screenshots/02-installation/database-import.png), [службы](../screenshots/02-installation/server-running-services.png), [порты](../screenshots/02-installation/listening-ports.png), [установка frontend](../screenshots/02-installation/frontend-install-success.png), [версии агента](../screenshots/03-agent-configuration/host-component-versions.png), [проверки через CLI](../screenshots/03-agent-configuration/agent-cli-checks.png).

Следующий этап — [добавление узла и настройка мониторинга](monitoring.md).
