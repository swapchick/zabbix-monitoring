# Панель мониторинга

Пользовательский Dashboard `Infrastructure Monitoring` объединяет основные показатели учебного стенда.

## Создание

Dashboards → All dashboards → Create dashboard. Владелец — Admin, название — Infrastructure Monitoring. После создания добавить пять виджетов.

| Тип виджета | Название | Источники |
|---|---|---|
| Host availability | Host availability | Доступность узлов, пассивные проверки агента |
| Web monitoring | Nginx availability | Linux servers / сценарий второй ВМ |
| Graph | CPU utilization | CPU utilization обоих узлов |
| Graph | Memory utilization | Memory utilization обоих узлов |
| Problems | Recent problems | Активные и недавно устранённые проблемы |

Для графиков выбрать нужные узлы и метрики, линейный тип отображения, без накопления (Stacked). Для списка проблем выбрать оба узла. Интервал обновления виджетов по плану — 30 секунд. Настроить расположение и сохранить изменения (Save changes).

## Результат

![Панель мониторинга](../screenshots/06-dashboard/custom-dashboard.png)

Панель позволяет видеть состояние обоих узлов, веб-сценария и текущую нагрузку. При остановке Nginx проблема появляется после обнаружения ошибки веб-сценария. После запуска Nginx успешная проверка приводит к восстановлению состояния.

Скриншоты отказа и восстановления: [отказ](../screenshots/06-dashboard/dashboard-problem.png), [восстановление](../screenshots/06-dashboard/dashboard-recovery.png).

Пользовательский Dashboard воспроизводится по инструкции и скриншотам. Отдельный API-экспорт панели не выполнялся.
