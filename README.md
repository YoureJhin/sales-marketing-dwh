# Sales & Marketing Data Warehouse

**Дисциплина:** «Аналитические базы данных и хранилища»  
**Студент:** Владимиров Даниил Сергеевич  
**Группа:** М25-555  
**Дата подготовки:** 28.11.2026

Учебная адаптация [исходного проекта sales-marketing-dwh](https://github.com/glebovboris2003-collab/sales-marketing-dwh/tree/cf7b2b3c43e1636857b40ea75f5af7fcc637ef76). Сохранены структура файлов, модель данных и основные расчёты.

## 1. Описание проекта

Проект посвящён созданию распределённого аналитического хранилища на базе Greenplum 7. Оно объединяет сведения о продажах, клиентах и маркетинговых кампаниях для оценки результатов рекламных каналов.

Архитектура хранилища — **STG → DDS → CDM**:

- **STG** — исходные данные о клиентах, кампаниях и заказах.
- **DDS** — измерения и таблицы фактов с детализированными данными.
- **CDM** — витрина с показателями для бизнес-отчётности.

## 2. Используемые технологии

- Greenplum 7.
- PostgreSQL-совместимый SQL с расширениями Greenplum.
- Docker.
- Visual Studio Code.

## 3. Структура проекта

Корневая папка проекта — `sales-marketing-dwh`.

| Файл | Назначение |
| --- | --- |
| `sql/00_create_database.sql` | Создание базы данных |
| `sql/01_create_schemas.sql` | Создание схем STG, DDS и CDM |
| `sql/02_create_stg.sql` | Создание исходных таблиц |
| `sql/03_generate_data.sql` | Генерация тестовых данных |
| `sql/04_create_dds.sql` | Создание измерений и фактов |
| `sql/05_load_dds.sql` | Загрузка DDS из STG |
| `sql/06_create_cdm.sql` | Создание витрины |
| `sql/07_load_cdm.sql` | Расчёт и загрузка показателей |
| `sql/08_business_reports.sql` | Четыре бизнес-отчёта |
| `sql/09_optimization.sql` | Статистика, планы запросов и распределение строк |
| `sql/10_validation.sql` | Контрольные проверки данных |
| `README.md` | Описание проекта и запуск |
| `architecture_report.md` | Обоснование архитектуры и бизнес-правил |

## 4. Модель данных

### STG

Исходный слой содержит пять таблиц:

- `stg.customers` — клиенты.
- `stg.channels` — рекламные каналы.
- `stg.campaigns` — маркетинговые кампании.
- `stg.orders` — заказы.
- `stg.order_items` — товарные позиции заказов.

Данные создаются средствами `INSERT`, `generate_series()`, `random()` и `CASE`. Для клиентов используются разные регионы и сегменты, для заказов — статусы `completed`, `cancelled` и `returned`.

### DDS

Измерения: `dds.dim_customers`, `dds.dim_channels`, `dds.dim_campaigns`.

Факты: `dds.fact_orders`, `dds.fact_order_items`.

Данные переносятся из STG через `INSERT … SELECT`. Служебные поля `load_dt` и `load_src` фиксируют время загрузки и источник.

### CDM

Витрина `cdm.dm_sales_performance` содержит одну строку на день и маркетинговую кампанию. Канал определяется по кампании.

Основные показатели: количество завершённых заказов и уникальных покупателей, сумма и средний чек заказа, новые клиенты, бюджет, расчётные расходы, выручка и ROI. Витрина включает дни активных кампаний без продаж, чтобы расходы за эти дни также участвовали в отчётах.

## 5. Запуск проекта

Команды приведены для Windows PowerShell. SQL выполняется внутри Docker-контейнера Greenplum.

### 5.1. Подготовка Greenplum

Скачать образ:

```powershell
docker pull andruche/greenplum:7
```

Создать контейнер, если он ещё не существует:

```powershell
docker run --name greenplum-container -p 127.0.0.1:5432:5432 -d andruche/greenplum:7
```

Если контейнер уже создан и остановлен:

```powershell
docker start greenplum-container
```

Проверить состояние:

```powershell
docker ps
```

Проверить подключение и наличие базы проекта:

```powershell
docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d postgres -v ON_ERROR_STOP=1 -c "SELECT version();" -c "SELECT datname FROM pg_database WHERE datname = 'sales_marketing';"
```

В образе `andruche/greenplum:7` клиент установлен в `/usr/local/gpdb/bin/psql`. Используются полный путь и `LD_LIBRARY_PATH`, поскольку короткая команда `psql` при `docker exec` может отсутствовать в `PATH`. Расположение установки подтверждается [Dockerfile автора образа](https://github.com/andruche/docker-greenplum/blob/master/7/DockerFile).

30 ноября 2026 года подключение с этими параметрами подтверждено на Greenplum Database 7.0.0 build dev (PostgreSQL 12.12). Базы `sales_marketing` на момент проверки ещё не было. Это проверка подключения; результаты полного выполнения SQL будут зафиксированы отдельно.

Если второй запрос вернул `sales_marketing`, база уже существует: сначала проверьте её состояние, поскольку первичная загрузка рассчитана на чистую базу.

### 5.2. Копирование SQL-файлов

ZIP-архив проекта нужно предварительно распаковать. Откройте PowerShell в обычной папке, где расположены `sql`, `README.md` и `architecture_report.md`.

Для корректного отображения и сохранения русского текста в Windows PowerShell настройте кодировку перед запуском команд:

```powershell
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
```

Открыть PowerShell в корневой папке проекта. Если она расположена в домашнем каталоге:

```powershell
cd "$HOME\sales-marketing-dwh"
```

Для первого копирования:

```powershell
docker cp .\sql greenplum-container:/tmp/sales-marketing-sql
```

### 5.3. Создание базы данных

Для чистого развёртывания, когда базы `sales_marketing` ещё нет:

```powershell
docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d postgres -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/00_create_database.sql
```

### 5.4. Создание и загрузка хранилища

Выполнять скрипты строго последовательно. Если команда завершилась с ошибкой, сначала устранить её причину.

```powershell
docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/01_create_schemas.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/02_create_stg.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/03_generate_data.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/04_create_dds.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/05_load_dds.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/06_create_cdm.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/07_load_cdm.sql
```

Этот порядок рассчитан на пустую базу. Повторное выполнение загрузки поверх заполненных таблиц может создать дубликаты.

### 5.5. Отчёты и оптимизация

После загрузки запустить:

```powershell
docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/08_business_reports.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/09_optimization.sql

docker exec -u gpadmin -e LD_LIBRARY_PATH=/usr/local/gpdb/lib -e PGCLIENTENCODING=UTF8 greenplum-container /usr/local/gpdb/bin/psql -X -P pager=off -d sales_marketing -v ON_ERROR_STOP=1 -f /tmp/sales-marketing-sql/10_validation.sql
```

После изменения локальных файлов обновить содержимое уже существующей папки в контейнере:

```powershell
docker cp .\sql\. greenplum-container:/tmp/sales-marketing-sql/
```

Затем выполнить необходимые скрипты с учётом состояния базы. Для окончательной проверки воспроизводимости требуется чистое развёртывание всей последовательности `00`–`10`.

## 6. Контрольные показатели

Генератор рассчитан на следующий объём STG:

| Таблица | Количество записей |
| --- | ---: |
| `customers` | 100 |
| `channels` | 4 |
| `campaigns` | 10 |
| `orders` | 600 |
| `order_items` | 2000 |

Всего — 2714 строк. В соответствующих таблицах DDS ожидаются те же количества.

При сохранённых датах кампаний и границе отчёта **19 ноября 2026 года** из формул генератора и витрины следуют:

- 4146 строк CDM.
- 420 завершённых заказов: по 42 на каждую из десяти кампаний.
- 100 новых клиентов.
- 1 039 376,84 условных денежных единиц расчётных расходов.

Это ожидаемые значения, проверенные расчётом по исходному коду. Запуск данной версии в Greenplum пока не выполнен. Выручка и связанные с ней показатели меняются между запусками из-за случайной генерации количества и цены товаров.

## 7. Бизнес-отчёты

Файл `08_business_reports.sql` содержит четыре отчёта:

1. Рейтинг маркетинговых кампаний по ROI.
2. Сравнение расчётных расходов с бюджетами.
3. Анализ новых клиентов и стоимости привлечения.
4. Анализ эффективности рекламных каналов.

Все запросы используют `cdm.dm_sales_performance`. Итоговый ROI пересчитывается по суммам выручки и расходов. Бюджет каждой кампании берётся один раз через `MAX(campaign_budget)`.

## 8. Бизнес-правила

- В продажи и выручку входят только заказы со статусом `completed`.
- Новый клиент определяется по первой завершённой покупке. При совпадении дат порядок уточняется по `order_id`.
- Сумма заказа равна сумме `quantity * price` всех его позиций.
- Расходы равномерно распределяются по календарным дням кампании. Остаток округления учитывается в последний день, чтобы полный расход совпадал с бюджетом.
- До отчётной даты учитываются только прошедшие активные дни кампании.
- В дни без продаж показатели заказов, выручка и средний чек записываются как `0`. Ноль для среднего чека является условным значением для пустой группы.
- `ROI = (revenue - spend) / spend * 100%`. При нулевых расходах результат — `NULL`.

Дневное число уникальных покупателей нельзя складывать как число уникальных клиентов за весь период. Средний чек периода следует пересчитывать через сумму продаж и количество заказов.

Расходы являются модельными: отдельного источника фактических рекламных затрат в проекте нет. Данные синтетические. Дата подготовки документации не изменяет границу отчётного периода.

## 9. Оптимизация

Таблицы клиентов распределены по `customer_id`, заказы и товарные позиции — по `order_id`, витрина — по `campaign_id`. Небольшие таблицы каналов и кампаний реплицированы через `DISTRIBUTED REPLICATED`.

Заказы STG и DDS, а также CDM разделены на годовые партиции за 2025 и 2026 годы. В `09_optimization.sql` предусмотрены `ANALYZE`, `EXPLAIN`, `EXPLAIN ANALYZE` и проверка количества строк на сегментах.

Распределение CDM по десяти кампаниям может создавать перекос. Его величину, выбор партиций, перемещение данных и время запросов необходимо проверить в используемом контейнере. Собственные измерения производительности пока не получены.

## 10. Проверка качества данных

`10_validation.sql` проверяет:

- количества строк STG и DDS и дубли идентификаторов;
- связи заказов, позиций, клиентов, кампаний и каналов;
- даты заказов относительно регистрации клиента и сроков кампании;
- согласованность сумм заказов и товарных позиций;
- отсутствие повторяющихся групп CDM;
- соответствие общих и дневных агрегатов DDS и CDM;
- допустимость показателей витрины, выручку, средний чек и формулу ROI.

Ожидаемые результаты — `OK` в сверках и нулевые счётчики нарушений. При этом `ERROR` в выводе контрольного запроса является значением результата: он сам по себе не завершает `psql` с ошибкой. Вывод необходимо просмотреть.

Автопроверка учебной платформы запускается отдельно по её инструкции. В репозитории нет предоставленного платформой проверочного скрипта; прохождение такой автопроверки для данной версии пока не подтверждено.

## 11. Ограничения

Проект рассчитан на учебный набор. Для оценки работы на больших объёмах необходимы отдельные измерения. Дополнительные индексы и усложнение модели в эту адаптацию не включены.

Скрипты создания и загрузки рассчитаны на чистую базу. Для восстановления после удаления контейнера требуется сохранение его данных или резервная копия; повторная генерация может дать другие денежные значения.

Комплект подготовлен и проверен по коду. Docker и Greenplum в среде подготовки недоступны, поэтому окончательная проверка состоит из запуска `00`–`10` в чистом учебном окружении, просмотра контрольных результатов, сохранения планов запросов и прохождения автопроверки платформы.
