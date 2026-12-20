# Домашнее задание к занятию «Репликация и масштабирование. Часть 2» — Соколов Алексей

---

## Задание 1

### 1. Активный master-сервер и пассивный репликационный slave-сервер

Основные преимущества такого подхода:

- **Высокая доступность (High Availability) и отказоустойчивость:** при выходе из строя активного master-сервера пассивный slave можно быстро перевести в режим master (failover), что минимизирует простой сервиса.
- **Сохранность данных и резервное копирование:** на slave постоянно поддерживается актуальная копия данных. С неё можно делать резервные копии и проводить обслуживание без остановки основного узла.
- **Простота топологии:** односторонняя репликация «master → slave» снижает риск конфликтов данных и упрощает администрирование.
- **Предсказуемая консистентность:** вся запись идёт только через один master, поэтому не возникает конфликтов конкурентной записи между узлами.
- **Возможность планового обновления ПО:** slave можно обновить и протестировать первым, затем выполнить переключение ролей.

*Ограничение:* сам по себе пассивный slave обычно не масштабирует чтение, так как не принимает пользовательскую read-нагрузку; его основная задача — резервирование и отказоустойчивость.

### 2. Master-сервер и несколько slave-серверов

Основные преимущества:

- **Горизонтальное масштабирование чтения (Read Scaling):** читающие запросы распределяются между несколькими slave-серверами (балансировщиком или на уровне приложения), что снижает нагрузку на master.
- **Повышенная отказоустойчивость:** при падении master любой из slave можно повысить до master; наличие нескольких реплик даёт больше вариантов восстановления.
- **Географическое распределение (Geo-replication):** slave-серверы можно разместить в разных регионах рядом с пользователями, снижая задержку чтения (latency).
- **Изоляция аналитической нагрузки:** отдельные slave можно выделить под отчёты, аналитику (OLAP) и тяжёлые SELECT-запросы, не нагружая OLTP-master.
- **Обслуживание без простоя:** реплики можно по очереди выводить из работы для обновлений, бэкапов и миграций.
- **Балансировка нагрузки:** можно гибко масштабировать число read-реплик по мере роста трафика.

*Ограничение:* запись всё равно упирается в один master; возникает асинхронное отставание реплик (replication lag), требующее учёта при чтении строго консистентных данных, а также усложняется администрирование.

---

## Задание 2

### 1. Структура исходных таблиц (столбцы)

**`users` (пользователи):**
- `user_id` (PK)
- `email`
- `password_hash`
- `first_name`, `last_name`
- `country`, `city`
- `avatar_url`, `bio` (крупные поля)
- `created_at`, `last_login`

**`books` (книги):**
- `book_id` (PK)
- `title`, `author`, `isbn`
- `genre`, `price`
- `description` (крупное поле), `cover_url`
- `rating`

**`stores` (магазины):**
- `store_id` (PK)
- `name`
- `country`, `city`, `address`
- `geo_lat`, `geo_lon`
- `working_hours`, `metadata_json` (крупное поле)
- `manager_id`

### 2. Вертикальный шаринг (разделение по столбцам и доменам)

Суть: разделяем часто запрашиваемые компактные «горячие» поля и крупные/редко читаемые поля (TEXT, BLOB, JSON), а также выделяем отдельные БД по функциональным доменам.

1. **БД `users_auth` (аутентификация):**
   - `user_id`, `email`, `password_hash`, `status`, `last_login`
   - Компактные строки → высокая скорость входа и кэширования.

2. **БД `users_profile` (профиль):**
   - `user_id`, `first_name`, `last_name`, `avatar_url`, `bio`, `country`, `city`
   - Крупные поля не раздувают таблицу аутентификации.

3. **БД `books_core` (каталог и поиск):**
   - `book_id`, `title`, `author`, `isbn`, `genre`, `price`, `rating`

4. **БД `books_content` (медиа и описания):**
   - `book_id`, `description`, `cover_url`
   - Подгружается только при открытии карточки книги.

5. **БД `stores_core` (справочник магазинов):**
   - `store_id`, `name`, `country`, `city`, `address`, `working_hours`, `geo_lat`, `geo_lon`

6. **БД `stores_meta` (метаданные):**
   - `store_id`, `metadata_json`, `manager_id`

### 3. Горизонтальный шаринг (разбиение по строкам)

1. **`users` — гео-шаринг по регионам:**
   - `users_eu`, `users_us`, `users_asia`
   - Ключ шардирования (shard key): `country` / `region_id` или `user_id`.
   - Плюсы: локальное хранение (требования GDPR), низкая задержка, изоляция нагрузки.

2. **`stores` — гео-шаринг по регионам:**
   - `stores_eu`, `stores_us`, `stores_asia` (shard key: `store_id` / `country`).
   - Запросы к магазинам локальны к региону.

3. **`books` — шардирование по `book_id` (hash) + глобальные read-реплики:**
   - `books_shard_1`, `books_shard_2` … по хэшу `book_id % N` (или по жанрам).
   - Каталог read-heavy, поэтому в каждом регионе держим read-replica.

4. **Связующая таблица `store_inventory` (`store_id`, `book_id`, `stock_quantity`):**
   - Шардируется по тому же ключу, что и `stores` (регион/`store_id`), чтобы списание остатков шло в локальный шард без кросс-шардовых JOIN.

### 4. Блок-схема расположения данных и компонентов

```mermaid
flowchart TB
    Client[Клиенты / Приложения] --> Router[Sharding Router / API Gateway]

    Router --> AuthCluster
    Router --> ProfileCluster
    Router --> CatalogCluster
    Router --> StoreCluster

    subgraph AuthCluster [Кластер Users Auth - вертикальный шард]
        AuthMaster[(users_auth Master)] --> AuthSlave[(users_auth Slave / Read Replica)]
        AuthMaster -. failover .-> AuthStandby[(Passive Standby)]
    end

    subgraph ProfileCluster [Кластер Users Profile - вертикальный шард, горизонтально по регионам]
        EU_Prof[(users_profile EU Master)] --> EU_Prof_R[(EU Read Replica)]
        US_Prof[(users_profile US Master)] --> US_Prof_R[(US Read Replica)]
        ASIA_Prof[(users_profile Asia Master)] --> ASIA_Prof_R[(Asia Read Replica)]
    end

    subgraph CatalogCluster [Кластер Books - горизонтальный шаринг + глобальные реплики]
        B1[(books_core/content Shard 1 Master)] --> B1R[(Shard 1 Replicas)]
        B2[(books_core/content Shard 2 Master)] --> B2R[(Shard 2 Replicas)]
        B1 -. async replication .-> GlobalRead1[(Global Read Replica EU)]
        B2 -. async replication .-> GlobalRead2[(Global Read Replica US)]
    end

    subgraph StoreCluster [Кластер Stores & Inventory - гео-шаринг]
        EU_St[(stores EU Master + inventory)] --> EU_St_R[(EU Replica)]
        US_St[(stores US Master + inventory)] --> US_St_R[(US Replica)]
        ASIA_St[(stores Asia Master + inventory)] --> ASIA_St_R[(Asia Replica)]
    end

    Metadata[(Metadata / Shard Map DB Master + Slave)] --- Router
```

### 5. Принципы построения и разграничения

- **Маршрутизация:** запросы идут через Sharding Router (ProxySQL / Vitess / собственный слой приложения) по ключу шардирования (`region` / `user_id` / `store_id` / `book_id`).
- **Отказ от кросс-шардовых JOIN:** денормализация на уровне приложения или агрегация через отдельный сервис; связка «магазин — наличие книги» лежит в одном региональном шарде.
- **Метаданные (карта шардов):** хранятся в отдельной БД `metadata`, реплицируемой Master–Slave, чтобы роутер всегда знал актуальную топологию.
- **Аналитика:** через CDC (binlog → Debezium/Kafka) данные попадают в отдельное OLAP-хранилище, чтобы не нагружать OLTP-шарды тяжёлыми запросами.

### 6. Режимы работы серверов

- **Активный Master + пассивный Standby (failover):** для критичных шардов (аутентификация, запись пользователей). Репликация синхронная/полусинхронная, при падении master Standby повышается автоматически (Sentinel / Orchestrator / Patroni-подобный механизм).
- **Master + несколько Slave (Read Replicas):** для чтения профилей, каталога книг, справочников магазинов. Запись идёт только в Master, чтение распределяется между репликами (round-robin). Репликация асинхронная.
- **Active-Passive для каталога книг между регионами:** основной регион пишет в Master, в другие регионы данные реплицируются асинхронно для локального чтения (снижение latency).
- **Региональные Master-ы для Users/Stores:** каждый регион пишет в свой Master (изоляция пользователей/магазинов по регионам), внутри региона — Master + Slave.
- **Router / Metadata:** Router работает в режиме stateless-сервисов за балансировщиком; Metadata DB — Active Master + Passive Slave.