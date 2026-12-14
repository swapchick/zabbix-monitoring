# Эксперимент 2. Высокая загрузка CPU

**Цель:** проверить сбор динамических метрик и собственный пороговый триггер.

## Условия

- Узел: monitored-host.
- Триггер: `Lab: CPU utilization exceeds 80%`, Warning.
- Условие: `avg(/monitored-host/system.cpu.util,2m)>80`.
- Плановая длительность нагрузки: 240 секунд.

## Ход испытания

На VM 2 проверить число виртуальных процессоров:

```bash
nproc
```

Для стенда с двумя vCPU запустить:

```bash
stress-ng --cpu 2 --cpu-load 100 --timeout 240s --metrics-brief
```

Нагрузка ограничена по времени и создаётся только на контролируемой ВМ. При необходимости остановить команду Ctrl+C. В другой вкладке SSH можно наблюдать `top`.

В Zabbix открыть Monitoring → Latest data, выбрать Monitored Ubuntu Server, открыть Graph для CPU utilization. В Monitoring → Problems проверить срабатывание правила. После завершения stress-ng наблюдать снижение нагрузки и восстановление состояния. Закрытие события зависит от интервала опроса и среднего значения в двухминутном окне.

## Результат

Выполнено нагрузочное испытание и проверена реакция триггера. На графике максимум CPU — 100%. В журнале событие Warning открыто в 15:41:30, закрыто в 15:43:30 (время интерфейса), длительность — 2 минуты. По выводу stress-ng тест успешно завершился за 4 минуты 0,04 секунды. Задержки обнаружения и восстановления не измерены.

## Скриншоты

- [Нагрузочный тест](../screenshots/05-failure-testing/cpu-stress-test.png)
- [График CPU](../screenshots/05-failure-testing/cpu-load-graph.png)
- [Срабатывание триггера](../screenshots/05-failure-testing/cpu-problem-detected.png)
- [Восстановление](../screenshots/05-failure-testing/cpu-problem-resolved.png)

- [Итог stress-ng и восстановление агента](../screenshots/05-failure-testing/agent-recovered.png)
