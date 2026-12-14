# Эксперимент 1. Отказ Nginx

**Цель:** проверить обнаружение недоступности HTTP-сервиса и автоматическое закрытие проблемы при восстановлении.

## Условия

- Узел: `monitored-host`, 192.168.56.20.
- Веб-сценарий: Nginx availability; интервал 30 секунд, тайм-аут шага 5 секунд.
- Триггер: `Nginx web server is unavailable`, уровень High.

## Ход испытания

На VM 2 убедиться, что служба работает:

```bash
systemctl is-active nginx
```

Для воспроизведения остановить службу и зафиксировать время (в исходном испытании `date -Is` не сохранён):

```bash
sudo systemctl stop nginx
date -Is
systemctl is-active nginx
```

В Zabbix открыть Monitoring → Problems, выбрать второй узел. Проверить появление проблемы. В Monitoring → Hosts → Web можно уточнить ошибку сценария.

Восстановить службу:

```bash
sudo systemctl start nginx
date -Is
systemctl is-active nginx
```

Проверить переход проблемы в Resolved в разделе Monitoring → Problems (фильтр Recent problems или History с нужным интервалом).

## Результат

По итогам выполненного испытания обнаружение отказа и восстановление подтверждены. В журнале Zabbix событие зарегистрировано в 15:32:01 и закрыто в 15:35:01 (время интерфейса), длительность — 3 минуты. Время выполнения команд отдельно не зафиксировано, поэтому задержки обнаружения и восстановления не определены.

## Скриншоты

- [Остановка службы](../screenshots/05-failure-testing/nginx-service-stopped.png)
- [Обнаружение отказа](../screenshots/05-failure-testing/nginx-problem-detected.png)
- [Восстановление](../screenshots/05-failure-testing/nginx-problem-resolved.png)

- [Ошибка HTTP-проверки](../screenshots/05-failure-testing/nginx-http-error.png)
- [Запуск службы](../screenshots/05-failure-testing/nginx-service-started.png)
