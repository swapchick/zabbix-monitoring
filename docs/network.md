# Настройка сети

## VirtualBox

На каждой ВМ настроены два сетевых адаптера:

1. NAT — доступ к репозиториям и интернету.
2. Host-only Network (`LabNetwork`) — обмен данными между ВМ и доступ с macOS.

Подсеть LabNetwork — `192.168.56.0/24`. Статические адреса ВМ должны быть свободны; при наличии DHCP необходимо исключить конфликт со статическими назначениями.

## Netplan

На обеих машинах NAT использует `enp0s8` и получает адрес по DHCP. Второй интерфейс — `enp0s9`. Для него создан отдельный файл `/etc/netplan/99-labnetwork.yaml`, не заменяющий исходную конфигурацию NAT.

VM 1:

```yaml
network:
  version: 2
  ethernets:
    enp0s9:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
```

VM 2 использует аналогичную конфигурацию с адресом `192.168.56.20/24`.

Примеры сохранены в `configs/netplan-server.yaml` и `configs/netplan-host.yaml`. При другой виртуальной конфигурации сначала проверить имена интерфейсов:

```bash
ip -br a
ip route
ls /etc/netplan/
```

Проверка и применение (из консоли ВМ):

```bash
sudo chmod 600 /etc/netplan/99-labnetwork.yaml
sudo netplan generate
sudo netplan try
ip -br a
ip route
```

Подтвердить конфигурацию при успешной проверке. Для Host-only не добавляется второй маршрут по умолчанию.

## Проверка соединения

На VM 1:

```bash
ping -c 4 192.168.56.20
```

На VM 2:

```bash
ping -c 4 192.168.56.10
```

В процессе работы получено 0% потерь при проверке связи между ВМ. Внешний ICMP не отвечал, но доступ к пакетным репозиториям и HTTPS на VM 1 был подтверждён:

```bash
sudo apt update
curl -I --connect-timeout 10 https://repo.zabbix.com
```

## SSH

На обеих ВМ:

```bash
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
systemctl is-active ssh
```

С macOS:

```bash
ssh zabbix-server@192.168.56.10
ssh monitored-host@192.168.56.20
```

Подключения выполняются в отдельных вкладках терминала. Вход осуществляется под соответствующими пользователями Ubuntu.

## Материалы

Скриншоты IP-адресов, сетевой связности и SSH находятся в `screenshots/`. См. также [устранение ошибок](troubleshooting.md).

- [LabNetwork](../screenshots/01-infrastructure/labnetwork-settings.png)
- [Настройка второго интерфейса](../screenshots/01-infrastructure/host-netplan-applied.png)
- [Ping в прямом направлении](../screenshots/01-infrastructure/ping-server-to-host.png) и [обратном](../screenshots/01-infrastructure/ping-host-to-server.png)
- [Доступ к репозиториям](../screenshots/01-infrastructure/internet-connectivity.png)
- [SSH-подключения](../screenshots/01-infrastructure/ssh-connections.png)
