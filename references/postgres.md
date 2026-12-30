# PostgreSQL для дашборда: установка, защита, копии, переезд

База дашборда – PostgreSQL, с первого шага и для всех установок. Здесь всё, что относится к самой базе на сервере: как поставить, закрыть от интернета, завести роль и базу, смотреть таблицы, делать копии и восстанавливать их. Код приложения лежит в `starter.md`, таблицы и запросы описаны в `database.md`.

Если дашборд уже работает на SQLite (собран по старой версии этого скилла), сразу идите в раздел 7.

## 1. Что ставим и почему

Обычный PostgreSQL 17 из пакетов, на тот же сервер, где стоит дашборд. Без Docker и без Supabase: дашборду нужна только база, а Supabase тянет за собой ещё десяток служб (подробнее – раздел 8).

Как это устроено в коде:

- Адрес базы – в настройке `DATABASE_URL`. Она обязательна: без неё приложение не стартует и пишет `missing settings: DATABASE_URL`. Сам адрес и пароль в ошибки не попадают.
- Драйвер – `psycopg` версии 3. На каждый запрос открывается своё короткое соединение, поэтому перезапуск PostgreSQL дашборд переживает сам.
- Соединение работает в режиме autocommit. Несколько команд, которые должны пройти вместе, стоят внутри `with conn.transaction():`. Писать `with conn:` нельзя: в `psycopg` это закрывает соединение.
- Строка результата – словарь: `row["key"]`, а не `row[0]`.
- Дни и время хранятся текстом (`2026-01-15`, `2026-01-15 09:30:00` в UTC). Такой текст сравнивается и сортируется как дата, а у старых установок формат тот же.

## 2. Поставить PostgreSQL 17 (Ubuntu, Debian)

Это новая служба на сервере: сначала скажите владельцу, что ставите, и получите «да».

```bash
sudo apt update
sudo apt install -y postgresql-common ca-certificates
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh     # adds the official PostgreSQL repository (PGDG)
sudo apt install -y postgresql-17
```

Эти команды записаны по памяти и на сервере **не запускались**. Перед запуском сверьте их с официальной страницей https://www.postgresql.org/download/linux/ubuntu/ (для Debian – `/linux/debian/`).

Пакет сам создаёт сервер базы и запускает его. Оставьте его только на локальном адресе:

```bash
cd /
sudo -u postgres psql -c "ALTER SYSTEM SET listen_addresses = '127.0.0.1'"
sudo systemctl restart postgresql
sudo -u postgres psql -Atc "SELECT version()"      # PostgreSQL 17...
sudo ss -ltnp | grep postgres                      # only 127.0.0.1:5432
```

Если PostgreSQL на сервере уже стоит для другого проекта, `listen_addresses` не трогайте, пока не узнаете, кто им пользуется. Второй сервер базы пакет ставит на следующий свободный порт (обычно 5433), первый он не меняет.

Правила:
- порт базы не открывают в firewall, не пробрасывают наружу и не вносят в DNS;
- если база на другой машине, нужен закрытый канал (VPN или SSH-туннель), а не открытый порт.

## 3. Роль, база и пароль

Всё делает `deploy/create_db.sh` (код – в `starter.md`, раздел 10). Файлы настроек к этому моменту уже созданы.

```bash
sudo bash /opt/dashboard/deploy/create_db.sh
```

Что он делает:

1. Создаёт роль `dashboard`: может входить, но не суперпользователь, не создаёт базы и роли.
2. Создаёт отдельную базу `dashboard`, владелец – эта роль. Чужие роли к ней не подключаются. Кодировка задана явно (UTF-8), чтобы русские буквы работали и на сервере без настроенного языка.
3. Генерирует пароль, проверяет вход с ним и записывает строку `DATABASE_URL` в `/etc/dashboard/backend.env` (права 600, владелец `dashboard`). На экран, в командную строку и в журнал PostgreSQL пароль не попадает.
4. Если `DATABASE_URL` уже есть в файле, ничего не меняет. Повторный запуск безопасен.

Проверка:

```bash
sudo -u postgres psql -Atc "SELECT rolsuper, rolcreatedb, rolcreaterole FROM pg_roles WHERE rolname = 'dashboard'"   # f|f|f
sudo stat -c '%a %U' /etc/dashboard/backend.env                                                                      # 600 dashboard
```

Пароль лежит в одном месте. Резервная копия, сводка и ручные запросы ходят через локальный сокет: PostgreSQL видит, что команду запустил системный пользователь `dashboard`, и пускает его в роль `dashboard` без пароля (правило `peer`, в пакетах Ubuntu и Debian оно включено сразу). Поэтому под пользователем `dashboard` не запускайте ничего постороннего: ему доступны все данные дашборда.

Сменить пароль: удалите строку `DATABASE_URL` из `backend.env`, запустите `create_db.sh` ещё раз (роль и данные останутся, пароль станет новым) и перезапустите `dashboard`.

## 4. Посмотреть таблицы

**Командой** (агенту этого хватает):

```bash
cd / && sudo -u dashboard psql dashboard -c "SELECT key, day, value, source FROM metric_values WHERE dim = '' ORDER BY day DESC LIMIT 20"
```

**В окне браузера** (по желанию владельца) – Adminer, один PHP-файл. Он слушает только `127.0.0.1`, открывается через SSH-туннель и работает, пока открыт терминал. Отдельная роль видит таблицы, но ничего не может изменить.

```bash
sudo apt install -y php-cli php-pgsql
sudo mkdir -p /opt/adminer      # put the file from https://www.adminer.org/ here under the name index.php
cd / && sudo -u postgres psql -d dashboard <<'SQL'
CREATE ROLE dashboard_view LOGIN;
GRANT CONNECT ON DATABASE dashboard TO dashboard_view;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dashboard_view;
ALTER DEFAULT PRIVILEGES FOR ROLE dashboard IN SCHEMA public GRANT SELECT ON TABLES TO dashboard_view;
SQL
sudo -u postgres psql -c '\password dashboard_view'      # asks for a password, does not show it
```

На своём компьютере:

```bash
ssh -t -L 8081:127.0.0.1:8081 <сервер> "sudo -u nobody php -S 127.0.0.1:8081 -t /opt/adminer"
```

Откройте `http://127.0.0.1:8081`: система PostgreSQL, сервер `127.0.0.1`, пользователь `dashboard_view`, база `dashboard`. `Ctrl+C` в терминале всё закрывает. В Caddy Adminer не добавляйте: это вход к данным мимо проверки Telegram-id.

## 5. Резервные копии

**На сервере.** Служба `dashboard-backup` из `starter.md` раз в сутки, в 03:10, снимает копию программой `pg_dump`. Дашборд при этом работает. Файл – `/var/lib/dashboard/backup/dashboard.dump`. Первый раз запустите руками:

```bash
sudo systemctl start dashboard-backup && sudo ls -l /var/lib/dashboard/backup/
```

**Увезти с сервера.** Копия рядом с базой не спасает от поломки сервера. На другой машине, раз в сутки (хранит семь последних, по дням недели):

```bash
f="dashboard-$(date +%u).dump"
ssh <сервер> 'sudo cat /var/lib/dashboard/backup/dashboard.dump' > "$f.tmp" && test -s "$f.tmp" && mv "$f.tmp" "$f"
```

Куда увозить, решает владелец. В копии лежат цифры бизнеса и Telegram-id: храните её как закрытый документ.

**Проверить восстановление.** Копия, которую ни разу не восстанавливали, – не копия. Восстановите её в пустую базу, сравните и удалите проверочную базу:

```bash
cd /
sudo -u postgres createdb --template=template0 --encoding=UTF8 --locale=C restore_check
sudo cat /var/lib/dashboard/backup/dashboard.dump \
  | sudo -u postgres pg_restore --no-owner --no-privileges --exit-on-error --dbname=restore_check
for db in dashboard restore_check; do
  sudo -u postgres psql -d "$db" -Atc "SELECT count(*), sum(value::numeric) FROM metric_values"
done
sudo -u postgres dropdb restore_check
```

Две строки должны совпасть. Если между копией и проверкой сработал сборщик, снимите копию заново и повторите.

**Восстановить по-настоящему** (новый сервер): поставьте PostgreSQL (раздел 2), создайте файлы настроек и базу (раздел 3) и, **до первого запуска дашборда**, выполните:

```bash
cd / && sudo cat <файл копии> | sudo -u dashboard pg_restore --no-owner --no-privileges --exit-on-error --dbname=dashboard
```

## 6. Маленький сервер и обслуживание

- **Настройки памяти не меняйте.** Стандартные (`shared_buffers` 128 МБ, до 100 соединений) рассчитаны на небольшую машину. База дашборда маленькая: год по 50 метрикам и 10 разрезам (182 500 строк) занял при проверке 33 МБ. Выигрыша от настройки на таком объёме нет, а ошибиться легко.
- **Обновления.** Исправления внутри версии 17 приходят с обычным `apt upgrade`; база при этом коротко перезапускается, дашборд переживает это сам. Переход на следующую большую версию – отдельная работа, со свежей копией и «да» владельца.
- **Журнал:** `sudo journalctl -u postgresql@17-main -n 50` и `/var/log/postgresql/`.

## 7. У вас уже стоит дашборд на SQLite

Для тех, кто собрал дашборд по прошлой версии этого скилла: база – файл `dashboard.db`, в `backend.env` стоит `DB_PATH`. Проверить: `sudo grep '^DB_PATH=' /etc/dashboard/backend.env`. Ниже – переезд с возможностью вернуться назад. Файл SQLite при этом не меняется и не удаляется.

Порядок важен: сначала всё готовим при работающем дашборде (шаги 1–4), потом короткая остановка (шаги 5–9). Пути ниже – из `starter.md`; если у вас другие, подставьте свои. Команды установки, остановки и запуска служб – только после «да» владельца.

### Шаг 1. Запомнить, как было

Откройте дашборд и снимите экраны «Сводка» и всех отделов за 7, 30 и 90 дней: с ними сравните результат. Переезд закончите в тот же день: периоды считаются до вчерашнего дня, завтра цифры сдвинутся сами.

Сохраните код, настройки и службы:

```bash
sudo cp -a /opt/dashboard /opt/dashboard-sqlite
sudo cp -a /etc/dashboard /etc/dashboard-sqlite
sudo mkdir -p /root/dashboard-units-sqlite && sudo cp -a /etc/systemd/system/dashboard* /root/dashboard-units-sqlite/
```

### Шаг 2. Перевести код (на рабочей копии, не на сервере)

Обновите скилл (`git pull`) и работайте в отдельной ветке проекта.

| Файл | Что сделать |
|---|---|
| `app/db.py`, `app/auth.py`, `app/keys.py`, `tools/dev_server.py`, `tests/test_dashboard.py` | заменить целиком на новые из `starter.md` |
| `app/settings.py`, `app/main.py` | заменить целиком; свои правки перенести поверх (см. ниже) |
| `tools/with_pg.sh`, `tests/conftest.py`, `deploy/create_db.sh` | добавить, это новые файлы из `starter.md` |
| `requirements.txt` | добавить строку `psycopg[binary]` |
| `.env.example` | `DB_PATH` заменить на `DATABASE_URL`, как в `starter.md`, раздел 3 |
| `.gitignore` | добавить `*.dump`; строки `*.db*` оставить |
| `deploy/dashboard.service`, `deploy/dashboard-backup.service` | заменить на новые из `starter.md`, раздел 10 |
| `tools/sqlite_to_postgres.py`, `tests/test_sqlite_to_postgres.py` | добавить, код в конце этого раздела |
| `app/metrics.py`, `static/`, `bot/`, `collectors/`, таймеры, Caddyfile | **не трогать**: там ваши метрики, экраны и источники, от базы они не зависят |
| Если подключён вход из браузера: `app/weblogin.py`, `tests/test_web_login.py` | заменить на новые из `web-login.md`; правки `settings.py` и `main.py` из того же файла применить заново; `static/` и `bot/` не трогать |
| Если подключены алерты: `alerts/store.py`, `alerts/morning.py`, `dashboard-alerts.service` | заменить на новые из `alerts.md`; добавить `tests/test_alerts.py` |

Что именно меняли вы сами, покажет сравнение со старым каркасом. Он остался в истории скилла: `git show 1315401:references/starter.md` в папке скилла.

Свой код, который ходит в базу, переписывается так:

| Было (SQLite) | Стало (PostgreSQL) |
|---|---|
| `?` в запросе | `%s`; знак процента в запросе с параметрами пишется `%%` |
| `with conn:` | `with conn.transaction():`. Старая запись закроет соединение |
| `row[0]`, `COUNT(*)` | `row["name"]`, `COUNT(*) AS n` и `row["n"]` |
| `datetime('now')` | `{UTC_NOW}` из `app.db`, строка запроса с `f` |
| `INSERT OR IGNORE`, `INSERT OR REPLACE` | `INSERT ... ON CONFLICT (...) DO NOTHING`, `... DO UPDATE SET ...` |
| `attempts = attempts + 1` внутри `DO UPDATE` | `attempts = таблица.attempts + 1` |
| `conn.executescript(...)` | `conn.execute(...)` без параметров |
| `cursor.lastrowid` | `INSERT ... RETURNING id` |
| `sqlite3.Connection`, `sqlite3.Row` | `Conn` из `app.db`, обычный словарь |
| `date(...)`, `strftime(...)`, `PRAGMA ...` | `substr(day, 1, 7)` для месяца, `to_char(...)`; `PRAGMA` удалить |
| `LIKE` без учёта регистра | `ILIKE` |
| `INTEGER PRIMARY KEY` | `BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY` |
| Telegram-id `INTEGER`, дробные `REAL` | `BIGINT`, `DOUBLE PRECISION`: в PostgreSQL `INTEGER` и `REAL` занимают 4 байта, большие id не поместятся, дробные потеряют точность |

Если у вас есть **свои таблицы** (или `events` из `database.md`), их создание в PostgreSQL добавьте в `SCHEMA` в `app/db.py`, с типами из этой таблицы. Скрипт переноса скопирует и их. Таблицу с данными, которой нет в PostgreSQL, он не пропустит молча: откажется и назовёт её.

Готово, когда тесты зелёные, без «skipped» (PostgreSQL 17 нужен и здесь, см. `starter.md`, раздел 2):

```bash
venv/bin/pip install -r requirements-dev.txt
bash tools/with_pg.sh venv/bin/python -m pytest
```

### Шаг 3. Поставить PostgreSQL на сервер

Раздел 2 этого файла. Старый дашборд продолжает работать.

### Шаг 4. Создать роль и базу

Скопируйте на сервер один файл `deploy/create_db.sh` (в `/root/`) и запустите `sudo bash /root/create_db.sh`. Он допишет `DATABASE_URL` в `/etc/dashboard/backend.env`. Старая версия эту строку не читает. Команду создания пустых файлов настроек из `starter.md` **не запускайте**: она очистит ваши.

### Шаг 5. Остановить сборщики и службы

```bash
systemctl list-timers --all | grep dashboard      # every timer of yours must be in the next command
sudo systemctl stop dashboard-collector.timer dashboard-collector.service dashboard-backup.timer dashboard-bot dashboard
sudo systemctl stop dashboard-alerts.timer dashboard-alerts.service      # only if the digest is installed
```

С этого момента дашборд не открывается. Пропуск сборщика не страшен: он каждый раз присылает последние дни заново.

### Шаг 6. Копия файла SQLite

```bash
sudo -u dashboard sqlite3 /var/lib/dashboard/dashboard.db ".backup '/var/lib/dashboard/before-postgres.db'"
sudo -u dashboard sqlite3 /var/lib/dashboard/before-postgres.db "PRAGMA integrity_check"      # ok
```

### Шаг 7. Выложить новый код

Из папки проекта, как при обычном обновлении:

```bash
sudo rsync -a --exclude venv --exclude '*.db' --exclude '*.dump' --exclude __pycache__ ./ /opt/dashboard/
cd /opt/dashboard && sudo venv/bin/pip install -r requirements.txt
sudo cp deploy/dashboard.service deploy/dashboard-backup.service /etc/systemd/system/
sudo systemctl daemon-reload
```

Если подключена сводка: в `/etc/dashboard/alerts.env` замените строку `DB_PATH=...` на `DATABASE_URL=...` из `alerts.md`, раздел 4, и скопируйте новый `dashboard-alerts.service`. То же в `bot.env`, если бот отвечает на `/alerts`.

### Шаг 8. Перенести данные и сверить

```bash
sudo -u dashboard bash -c 'set -a; . /etc/dashboard/backend.env; set +a; cd /opt/dashboard && venv/bin/python tools/sqlite_to_postgres.py /var/lib/dashboard/dashboard.db'
```

Скрипт печатает по строке на таблицу: сколько строк в SQLite и в PostgreSQL и суммы чисел с обеих сторон. Он сравнивает не только количество, но и сами строки. Нужны `ok` в каждой строке, `all tables match` в конце и код выхода 0. Запустите его второй раз: вывод должен быть тем же.

Если что-то не сошлось, скрипт не записывает **ничего** и говорит, в какой таблице дело. Дашборд в это время ещё стоит, старые данные целы: исправьте причину и повторите или вернитесь назад (ниже).

### Шаг 9. Включить и проверить на экране

```bash
sudo systemctl start dashboard dashboard-bot
curl -s http://127.0.0.1:8000/healthz      # {"ok":true}
```

1. Откройте дашборд с телефона и сравните с экранами из шага 1: «Сводка» и отделы, 7, 30 и 90 дней. Цифры те же.
2. Запустите сборщик руками: `sudo systemctl start dashboard-collector`, затем `cd / && sudo -u dashboard psql dashboard -c "SELECT * FROM ingest_log ORDER BY id DESC LIMIT 3"`. Прежний ключ сборщика работает, менять его не нужно.
3. Включите таймеры: `sudo systemctl start dashboard-collector.timer dashboard-backup.timer` (и `dashboard-alerts.timer`, если сводка подключена).
4. Снимите первую копию и проверьте восстановление: раздел 5.

Отозванные люди остаются отозванными, вход из браузера и настройки сводки переезжают вместе с базой.

### Вернуться на SQLite

```bash
sudo systemctl stop dashboard-collector.timer dashboard-backup.timer dashboard-bot dashboard      # and dashboard-alerts.timer
sudo mv /opt/dashboard /opt/dashboard-postgres && sudo cp -a /opt/dashboard-sqlite /opt/dashboard
sudo mv /etc/dashboard /etc/dashboard-postgres && sudo cp -a /etc/dashboard-sqlite /etc/dashboard
sudo cp -a /root/dashboard-units-sqlite/. /etc/systemd/system/ && sudo systemctl daemon-reload
sudo systemctl start dashboard dashboard-bot dashboard-collector.timer dashboard-backup.timer
```

Файл `dashboard.db` остался таким, каким был при остановке. То, что пришло уже в PostgreSQL, в нём не появится: последние дни сборщик пришлёт сам, более ранние запросите у источника. Если после переезда вы кому-то закрыли доступ, закройте его ещё раз.

Перед новой попыткой переезда удалите базу `dashboard` в PostgreSQL (`cd / && sudo -u postgres dropdb dashboard`, после «да» владельца) и начните с шага 4.

### Когда всё хорошо

Через неделю без замечаний, после «да» владельца: уберите `DB_PATH` из `backend.env`, удалите `/opt/dashboard-sqlite`, `/etc/dashboard-sqlite` (там секреты) и `/root/dashboard-units-sqlite`. Копию `before-postgres.db` увезите с сервера и храните вместе с остальными.

### Если вы уже переходили на Postgres по старой версии этого файла

Данные переносить не нужно: таблицы те же. Выполните шаги 1, 2, 5, 7 и 9; `DATABASE_URL` остаётся прежним. Если база живёт в Supabase, прочитайте ещё раздел 8.

### Скрипт переноса и его тест

`tools/sqlite_to_postgres.py`:

```python
"""Copy the database of an old dashboard (one SQLite file) into PostgreSQL, then compare both sides.

Run from the project folder with the target address in the environment:
    DATABASE_URL=postgresql://... python tools/sqlite_to_postgres.py /var/lib/dashboard/dashboard.db
The SQLite file is opened read-only and is never changed. Stop the dashboard and the collectors first.
Everything happens in one transaction: either every table matches and the copy is kept, or nothing is written.
A repeated run finds the same rows and changes nothing. If PostgreSQL already holds other numbers (the new dashboard has
been working), the script refuses. Exit code: 0 = every table matches, 1 = nothing was written, 2 = wrong arguments.
"""

from __future__ import annotations

import logging
import math
import os
import sqlite3
import sys
from collections import Counter
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any

import psycopg
from psycopg import sql
from psycopg.rows import tuple_row

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from app.db import Conn, connect, migrate  # noqa: E402

logger = logging.getLogger("sqlite_to_postgres")

# Parents first: metric_values refers to metric_defs, alert_recipients to allowed_users. Unlisted tables go last.
ORDER = ["metric_defs", "allowed_users", "metric_values", "ingest_keys", "ingest_log", "events", "alert_settings",
         "alert_recipients", "alert_log", "alert_spend", "login_attempts", "web_sessions"]
SUMS = {"metric_values": "value", "ingest_log": "rows", "events": "amount", "alert_spend": "cost_usd"}
# PostgreSQL may know more here (new metrics in the code, people from ALLOWED_TG_IDS): extra rows are fine.
MAY_HAVE_MORE = {"metric_defs", "allowed_users"}
KEEP = sql.SQL("ON CONFLICT DO NOTHING")
# A revoke made on either side wins: this script never gives access back.
MERGE_USERS = sql.SQL(
    "ON CONFLICT(tg_id) DO UPDATE SET added_at = LEAST(allowed_users.added_at, excluded.added_at), "
    "name = CASE WHEN allowed_users.name = '' THEN excluded.name ELSE allowed_users.name END, "
    "revoked_at = COALESCE(allowed_users.revoked_at, excluded.revoked_at)")


@dataclass
class Source:
    """One SQLite table, read into memory."""

    columns: list[str]
    rows: list[tuple[Any, ...]]


@dataclass
class Report:
    """Printed lines (one per table) and the reasons why the copy cannot be kept."""

    lines: list[str] = field(default_factory=list)
    problems: list[str] = field(default_factory=list)


class CopyRefused(RuntimeError):
    """The two sides do not match; the transaction is rolled back."""


def read_sqlite(path: Path) -> dict[str, Source]:
    """All tables of the SQLite file, as one consistent snapshot, through a read-only connection."""
    src = sqlite3.connect(path.resolve().as_uri() + "?mode=ro", uri=True)
    try:
        src.execute("BEGIN")
        names = [r[0] for r in src.execute("SELECT name FROM sqlite_master WHERE type = 'table' AND name NOT LIKE 'sqlite~_%' ESCAPE '~'")]
        names.sort(key=lambda n: (ORDER.index(n) if n in ORDER else len(ORDER), n))
        out: dict[str, Source] = {}
        for name in names:
            quoted = '"' + name.replace('"', '""') + '"'
            columns = [r[1] for r in src.execute(f"PRAGMA table_info({quoted})")]
            out[name] = Source(columns, src.execute(f"SELECT * FROM {quoted}").fetchall())
        return out
    finally:
        src.close()


def create_tables(conn: Conn) -> None:
    """Tables of the skeleton and of the installed extensions, made by the project's own code."""
    migrate(conn, [])
    try:
        from alerts.store import ensure_tables
    except ModuleNotFoundError:
        pass
    else:
        ensure_tables(conn, None)
    try:
        from app.weblogin import create_tables as web_login_tables
    except ModuleNotFoundError:
        pass
    else:
        web_login_tables(conn)


def total(table: str, columns: list[str], rows: list[tuple[Any, ...]]) -> float | None:
    """The control sum of a table's number column (exact, independent of the row order), None when it has none."""
    if table not in SUMS or SUMS[table] not in columns:
        return None
    i = columns.index(SUMS[table])
    return math.fsum(r[i] for r in rows if r[i] is not None)


def copy_table(conn: Conn, table: str, src: Source, report: Report) -> None:
    """Copy one table and compare it with the source."""
    target = {r["column_name"] for r in conn.execute(
        "SELECT column_name FROM information_schema.columns WHERE table_schema = current_schema() AND table_name = %s", (table,))}
    if not target:
        if src.rows:
            report.problems.append(f"{table}: {len(src.rows)} rows, but no such table in PostgreSQL. Create it there first")
        else:
            report.lines.append(f"{table:17} empty, no such table in PostgreSQL, skipped")
        return
    missing = [c for c in src.columns if c not in target]
    if missing:
        report.problems.append(f"{table}: PostgreSQL has no column {', '.join(missing)}. Add it there first")
        return
    names = sql.SQL(", ").join(map(sql.Identifier, src.columns))
    with conn.cursor(row_factory=tuple_row) as cur:
        cur.executemany(sql.SQL("INSERT INTO {} ({}) VALUES ({}) {}").format(
            sql.Identifier(table), names, sql.SQL(", ").join([sql.Placeholder()] * len(src.columns)),
            MERGE_USERS if table == "allowed_users" else KEEP), src.rows)
        copied = cur.execute(sql.SQL("SELECT {} FROM {}").format(names, sql.Identifier(table))).fetchall()
    if table in MAY_HAVE_MORE:  # compare the keys; for people also that every revoke is still there
        ids = {r[0] for r in copied}
        same = all(r[0] in ids for r in src.rows)
        if table == "allowed_users":
            i = src.columns.index("revoked_at")
            active = {r[0] for r in copied if r[i] is None}
            same = same and not any(r[0] in active for r in src.rows if r[i] is not None)
    else:
        same = Counter(copied) == Counter(src.rows)
    a, b = total(table, src.columns, src.rows), total(table, src.columns, copied)
    sums = "" if a is None else f"  sum({SUMS[table]}): sqlite={a!r} postgres={b!r}"
    extra = f" (+{len(copied) - len(src.rows)} only in PostgreSQL)" if same and len(copied) != len(src.rows) else ""
    report.lines.append(f"{table:17} sqlite={len(src.rows):<7} postgres={len(copied):<7} {'ok' + extra if same else 'DIFFERENT'}{sums}")
    if not same:
        report.problems.append(f"{table}: PostgreSQL already holds other rows")


def move_id_counters(conn: Conn, tables: list[str]) -> None:
    """Rows came with their old ids: the next generated id must be larger than all of them."""
    for table in tables:
        found = conn.execute("SELECT 1 FROM information_schema.columns WHERE table_schema = current_schema() "
                             "AND table_name = %s AND column_name = 'id' AND is_identity = 'YES'", (table,)).fetchone()
        if found:
            conn.execute(sql.SQL("SELECT setval(pg_get_serial_sequence({}, 'id'), MAX(id)) FROM {} HAVING MAX(id) IS NOT NULL")
                         .format(sql.Literal(table), sql.Identifier(table)))


def copy(sqlite_path: Path, url: str) -> Report:
    """Copy everything in one transaction.

    Raises:
        CopyRefused: something does not match; nothing was written. ``args[0]`` is the report.
    """
    source = read_sqlite(sqlite_path)
    report = Report()
    conn = connect(url)
    try:
        with conn.transaction():
            create_tables(conn)
            for table, src in source.items():
                copy_table(conn, table, src, report)
            if report.problems:
                raise CopyRefused(report)
            move_id_counters(conn, list(source))
        return report
    finally:
        conn.close()


def main(argv: list[str]) -> int:
    """Entry point; returns a process exit code."""
    logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
    url = os.environ.get("DATABASE_URL", "").strip()
    if len(argv) != 1 or not url:
        print(__doc__)
        return 2
    if not Path(argv[0]).is_file():
        logger.error("no such SQLite file: %s", argv[0])
        return 2
    try:
        report = copy(Path(argv[0]), url)
    except CopyRefused as exc:
        report = exc.args[0]
    except (sqlite3.Error, psycopg.Error) as exc:
        logger.error("%s: %s", type(exc).__name__, str(exc).splitlines()[0] if str(exc) else "")
        logger.error("nothing was written to PostgreSQL")
        return 1
    print("\n".join(report.lines))
    for problem in report.problems:
        logger.error(problem)
    if report.problems:
        logger.error("nothing was written to PostgreSQL")
        return 1
    print("all tables match")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

`tests/test_sqlite_to_postgres.py`:

```python
"""The one-time SQLite -> PostgreSQL copy: every row arrives, a repeat changes nothing, newer numbers are never touched."""

from __future__ import annotations

import hashlib
import sqlite3
from pathlib import Path

import pytest

from app import auth
from app.db import connect, migrate
from tools.sqlite_to_postgres import CopyRefused, copy

BIG_ID, GONE = 5_000_000_000, 111
KEY = "collector-key-for-the-test"
OLD_SCHEMA = """
CREATE TABLE allowed_users (tg_id INTEGER PRIMARY KEY, name TEXT NOT NULL DEFAULT '',
  added_at TEXT NOT NULL DEFAULT (datetime('now')), revoked_at TEXT);
CREATE TABLE metric_defs (key TEXT PRIMARY KEY, department TEXT NOT NULL, title TEXT NOT NULL, unit TEXT NOT NULL,
  kind TEXT NOT NULL);
CREATE TABLE metric_values (key TEXT NOT NULL REFERENCES metric_defs(key), day TEXT NOT NULL, dim TEXT NOT NULL DEFAULT '',
  value REAL NOT NULL, source TEXT NOT NULL, updated_at TEXT NOT NULL DEFAULT (datetime('now')), PRIMARY KEY (key, day, dim));
CREATE TABLE ingest_keys (id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE, key_hash TEXT NOT NULL UNIQUE,
  created_at TEXT NOT NULL DEFAULT (datetime('now')), revoked_at TEXT, last_used_at TEXT);
CREATE TABLE ingest_log (id INTEGER PRIMARY KEY, at TEXT NOT NULL DEFAULT (datetime('now')), key_name TEXT NOT NULL,
  source TEXT NOT NULL, rows INTEGER NOT NULL);
"""


@pytest.fixture()
def old(tmp_path: Path) -> Path:
    """A small database of the previous version: decimals, Cyrillic, NULLs, a 10-digit Telegram id, a revoked person."""
    path = tmp_path / "old base.db"
    db = sqlite3.connect(path)
    db.execute("PRAGMA journal_mode=WAL")
    db.executescript(OLD_SCHEMA)
    db.execute("INSERT INTO allowed_users VALUES (?, 'Владелец', '2026-01-01 00:00:00', NULL)", (BIG_ID,))
    db.execute("INSERT INTO allowed_users VALUES (?, '', '2026-01-01 00:00:00', '2026-02-01 00:00:00')", (GONE,))
    db.executemany("INSERT INTO metric_defs VALUES (?, 'sales', 'Старая', 'money', 'sum')", [("sales.revenue",), ("sales.retired",)])
    db.executemany("INSERT INTO metric_values(key, day, dim, value, source) VALUES (?, ?, ?, ?, 'crm')", [
        ("sales.revenue", "2026-03-01", "", 1234567.891), ("sales.revenue", "2026-03-02", "", 0.1),
        ("sales.revenue", "2026-03-02", "сайт", 0.2), ("sales.retired", "2025-01-01", "", 7)])
    db.execute("INSERT INTO ingest_keys(id, name, key_hash) VALUES (4, 'collector', ?)", (auth.sha256_hex(KEY),))
    db.execute("INSERT INTO ingest_log(id, key_name, source, rows) VALUES (90, 'collector', 'crm', 4)")
    db.commit()
    db.close()
    return path


def test_copy_keeps_everything_and_can_be_repeated(old: Path, pg_url: str) -> None:
    before = hashlib.sha256(old.read_bytes()).hexdigest()
    first = copy(old, pg_url)
    assert copy(old, pg_url).lines == first.lines and len(first.lines) == 5
    assert hashlib.sha256(old.read_bytes()).hexdigest() == before  # the source file is untouched
    conn = connect(pg_url)
    values = conn.execute("SELECT day, dim, value FROM metric_values WHERE key='sales.revenue' ORDER BY day, dim").fetchall()
    assert [tuple(r.values()) for r in values] == [("2026-03-01", "", 1234567.891), ("2026-03-02", "", 0.1), ("2026-03-02", "сайт", 0.2)]
    assert auth.is_allowed(conn, BIG_ID) and not auth.is_allowed(conn, GONE)
    assert conn.execute("SELECT name FROM allowed_users WHERE tg_id=%s", (BIG_ID,)).fetchone() == {"name": "Владелец"}
    assert auth.ingest_key_name(conn, KEY, "2026-03-03 00:00:00") == "collector"  # the collector's key still works
    conn.execute("INSERT INTO ingest_log(key_name, source, rows) VALUES ('collector', 'crm', 1)")
    assert conn.execute("SELECT MAX(id) AS n FROM ingest_log").fetchone() == {"n": 91}  # the counter went on
    conn.close()


def test_copy_refuses_when_postgres_has_newer_data(old: Path, pg_url: str) -> None:
    copy(old, pg_url)
    conn = connect(pg_url)
    migrate(conn, [BIG_ID, 333])  # the new dashboard was started: the code's titles and a new person
    conn.execute("UPDATE allowed_users SET revoked_at='2026-03-05 00:00:00' WHERE tg_id=%s", (BIG_ID,))
    copy(old, pg_url)
    assert not auth.is_allowed(conn, BIG_ID) and auth.is_allowed(conn, 333)  # access is never given back
    conn.execute("UPDATE metric_values SET value=999 WHERE day='2026-03-01'")
    with pytest.raises(CopyRefused) as refused:
        copy(old, pg_url)
    assert "metric_values" in refused.value.args[0].problems[0]
    assert conn.execute("SELECT value FROM metric_values WHERE day='2026-03-01'").fetchone() == {"value": 999}
    conn.close()


def test_copy_refuses_an_unknown_table_with_rows(old: Path, pg_url: str) -> None:
    db = sqlite3.connect(old)
    db.execute("CREATE TABLE my_notes (id INTEGER PRIMARY KEY, note TEXT)")
    db.execute("INSERT INTO my_notes(note) VALUES ('важно')")
    db.commit()
    db.close()
    conn = connect(pg_url)
    with pytest.raises(CopyRefused):
        copy(old, pg_url)
    assert conn.execute("SELECT to_regclass('metric_values') AS t").fetchone() == {"t": None}  # nothing at all was written
    conn.execute("CREATE TABLE my_notes (id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY, note TEXT)")
    assert any(line.startswith("my_notes") and " ok" in line for line in copy(old, pg_url).lines)
    conn.close()
```

После переезда оба файла можно удалить из проекта.

## 8. Когда нужен Supabase

Почти никогда. Supabase – это PostgreSQL и набор служб вокруг него: вход пользователей, файлы, API, окно с таблицами. Дашборду из этого нужна только база, а места набор занимает много: официальная инструкция просит минимум 4 ГБ памяти и 40 ГБ диска (рекомендует 8 ГБ и 80 ГБ; проверено 11.11.2026, https://supabase.com/docs/guides/self-hosting/docker).

Смысл есть в одном случае: Supabase на этом сервере уже работает для другого проекта, и второй сервер базы ставить не хочется. Тогда:
- дайте дашборду свою роль без прав суперпользователя и свою схему (`CREATE SCHEMA dashboard AUTHORIZATION dashboard; ALTER ROLE dashboard SET search_path = dashboard;`), а не пароль роли `postgres`;
- порт базы откройте только на `127.0.0.1` и подключайтесь прямо к базе, не через пулер в режиме «транзакция»;
- схему `dashboard` не добавляйте в `PGRST_DB_SCHEMAS`, иначе она откроется через REST API;
- `create_db.sh` и вход без пароля через сокет здесь не подойдут: `DATABASE_URL` впишите в `backend.env` и `alerts.env` сами, а для копии задайте `pg_dump` переменные `PGHOST`, `PGPORT`, `PGUSER`, `PGDATABASE`, `PGPASSWORD` в отдельном файле с правами 600 и параметр `--schema=dashboard`.

## 9. Если не работает

| Что видно | Причина и что делать |
|---|---|
| `missing settings: DATABASE_URL` | в `backend.env` нет адреса базы: запустите `create_db.sh` |
| `DATABASE_URL must start with postgresql://` или `is not a valid PostgreSQL address` | адрес набран с ошибкой. Не правьте руками: удалите строку и запустите `create_db.sh` |
| `connection refused` | PostgreSQL не запущен или порт другой: `systemctl status postgresql`, `sudo -u postgres psql -Atc 'SHOW port'` |
| `password authentication failed` | пароль в файле не тот, что у роли. Новый пароль – раздел 3 |
| `Peer authentication failed` | команда запущена не от пользователя `dashboard`: нужна `sudo -u dashboard ...` |
| `the connection is closed` | в своём коде осталось `with conn:`, нужно `with conn.transaction():` |
| `syntax error at or near "?"` или `the query has 0 placeholders` | в своём запросе остался `?`, нужен `%s` |
| `column reference "..." is ambiguous` | внутри `ON CONFLICT ... DO UPDATE` перед колонкой нужно имя таблицы |
| `too many clients already` | свой код открывает соединения и не закрывает их (`conn.close()`) |
| `could not change directory to "/root"` | безвредно: сделайте `cd /` перед `sudo -u postgres ...` |

## 10. Готово, когда

- [ ] Все тесты проходят на PostgreSQL, «skipped» нет.
- [ ] `sudo ss -ltnp | grep postgres` показывает только `127.0.0.1`; с другого компьютера `nc -vz <адрес сервера> 5432` не соединяется.
- [ ] Роль `dashboard` – не суперпользователь (`f|f|f`), база `dashboard` принадлежит ей.
- [ ] `DATABASE_URL` с паролем – только в `/etc/dashboard/backend.env`, права 600. `git grep postgresql://` в проекте находит только примеры без пароля.
- [ ] Повторный запуск приложения ничего не ломает.
- [ ] Сборщик отправил данные, сумма за 7 дней в `psql` совпала с экраном.
- [ ] Копия `pg_dump` снимается по таймеру, увозится с сервера, восстановление в пустую базу проверено.
- [ ] Если был переезд: `all tables match` дважды, экраны совпали со снятыми до переезда.
- [ ] Владельцу сказано: где лежат копии, как посмотреть таблицы, как вернуться назад.

## 11. Готовые просьбы агенту

**Новый дашборд** – отдельной просьбы не нужно: PostgreSQL ставится по ходу сборки.

**Переезд с SQLite:**

> Обнови скилл telegram-dashboard-miniapp и переведи мой дашборд с SQLite на PostgreSQL по `references/postgres.md`, раздел 7, по шагам. Supabase не ставь. Сначала покажи план, зелёные тесты и скажи, на сколько остановится дашборд, и дождись моего «да». Мои метрики, экраны и сборщики не меняй. После переноса покажи вывод сверки по таблицам и сравни экраны «до» и «после». Старую базу не удаляй. Пароли в чат не выводи.

**Проверить копии:**

> Проверь резервную копию дашборда по `references/postgres.md`, раздел 5: восстанови её в пустую базу, сравни число строк и сумму с рабочей, покажи результат и удали проверочную базу.

## 12. Что проверено, что нет

Проверено запуском на настоящем PostgreSQL 17 (Mac, временный сервер на `127.0.0.1`, правила входа как в пакетах Ubuntu и Debian):
- все тесты из `starter.md`, `web-login.md`, `alerts.md` и тест переноса: пропущенных нет;
- `create_db.sh` (пути и запуск от `postgres` заменены под Mac): роль без лишних прав, вход по паролю, файл с правами 600, пароля нет ни на экране, ни в журнале сервера при полном журналировании, повторный запуск ничего не меняет;
- переезд: старая версия из истории репозитория (со входом из браузера и сводкой) с годом чисел, копейками, русским текстом, пустыми значениями и 10-значным Telegram-id. Перенос запущен дважды, строки и суммы равны, файл SQLite не изменился, 12 ответов API за 7, 30 и 90 дней у старой и новой версии совпали, прежние вход и ключ сборщика работают;
- `pg_dump` без пароля через сокет, восстановление в пустую базу обоими способами из раздела 5, роль `dashboard_view` читает и не может удалить;
- код ломали на пробу (типы, транзакции, порядок строк, сверка, отзыв доступа): каждый раз падал хотя бы один тест.

Не проверено:
- установка пакетов через `apt` и репозиторий PGDG: команды записаны по памяти, официальная страница в этой работе не открывалась;
- службы и таймеры systemd, команды `systemctl`, `runuser`, `rsync` и шаги возврата на живом сервере;
- Adminer, `php` и SSH-туннель; копирование на другую машину;
- подключение к Supabase.
