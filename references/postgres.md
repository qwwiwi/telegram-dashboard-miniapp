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

Это новая служба на сервере: сначала скажите владельцу, что ставите, и получите «да». Сначала посмотрите, что уже стоит:

```bash
pg_lsclusters 2>/dev/null || echo "no PostgreSQL on this server yet"
```

PostgreSQL на одном сервере может быть несколько, каждый называется «кластер» и слушает свой порт. Дашборд живёт в кластере `17/main`.

| Что показала команда | Что делать |
|---|---|
| ничего нет | ставьте по командам ниже |
| другая версия, например `16 main 5432` | ставьте по командам ниже: рядом появится `17/main` на следующем порту (обычно 5433). Чужой кластер не трогайте: не меняйте настройки, не перезапускайте. Скажите владельцу, что обновления этой версии после подключения репозитория тоже будут приходить из PGDG |
| `17 main` уже есть | ставить нечего. Его настройки не меняйте и не перезапускайте: у дашборда будут там свои роль и база |

Команды сверены 30.12.2026 с https://www.postgresql.org/download/linux/ubuntu/ (поддерживаются Ubuntu 26.04, 24.04 и 22.04; для Debian страница `/linux/debian/`, с ней не сверялись):

```bash
sudo apt update
sudo apt install -y postgresql-common ca-certificates
echo | sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh     # adds the official repository (PGDG); it waits for Enter
sudo apt install -y postgresql-17
```

Обычно пакет сам создаёт и запускает кластер `17/main`. Но если на сервере уже работает другой кластер, он может этого не сделать. Эта команда создаёт `17/main`, только когда его нет:

```bash
pg_lsclusters | grep '^17 *main ' || { sudo pg_createcluster --start --locale=C.UTF-8 17 main && sudo systemctl daemon-reload; }
pg_lsclusters          # there must be a line «17 main ... online»
```

Проверка:

```bash
cd /
sudo -u postgres psql --cluster 17/main -Atc "SELECT version()"          # PostgreSQL 17...
sudo -u postgres psql --cluster 17/main -Atc "SHOW port"                 # 5432, or 5433 when another PostgreSQL was here first
sudo -u postgres psql --cluster 17/main -Atc "SHOW listen_addresses"     # localhost
sudo ss -ltnp | grep postgres                                            # only 127.0.0.1 and [::1]
```

`localhost` стоит в пакете сразу, менять ничего не нужно. Если там другое значение, а кластер `17/main` только что поставили вы, верните его и перезапустите **только этот** кластер:

```bash
sudo -u postgres psql --cluster 17/main -c "ALTER SYSTEM SET listen_addresses = 'localhost'"
sudo systemctl restart postgresql@17-main
```

Если кластер стоял до вас, остановитесь и спросите владельца.

Правила:
- в каждой команде `psql`, `createdb`, `dropdb`, `pg_dump`, `pg_restore` пишите `--cluster 17/main` первым параметром (в скриптах и службах это делает переменная `PGCLUSTER=17/main`). Без него команда может попасть в чужой кластер;
- `systemctl restart postgresql` перезапускает **все** кластеры. Нужный называется `postgresql@17-main`;
- порт базы не открывают в firewall, не пробрасывают наружу и не вносят в DNS;
- если база на другой машине, нужен закрытый канал (VPN или SSH-туннель), а не открытый порт.

## 3. Роль, база и пароль

Всё делает `deploy/create_db.sh` (код – в `starter.md`, раздел 10). Файлы настроек к этому моменту уже созданы.

```bash
sudo bash /opt/dashboard/deploy/create_db.sh
```

Что он делает:

1. Смотрит, нет ли в кластере `17/main` роли или базы `dashboard`. Если есть, печатает `STOP` и ничего не меняет.
2. Создаёт роль `dashboard`: может входить, но не суперпользователь, не создаёт базы и роли.
3. Создаёт отдельную базу `dashboard`, владелец – эта роль. Чужие роли к ней не подключаются. Кодировка задана явно (UTF-8), чтобы русские буквы работали и на сервере без настроенного языка. В комментарии к базе остаётся пометка `dashboard: made by create_db.sh`: по ней скрипт переезда узнаёт свою базу.
4. Пароль создаёт сам. В PostgreSQL уходит не пароль, а его проверочный код (SCRAM), поэтому пароля нет ни в журнале PostgreSQL, ни в командной строке, ни на экране. Проверяет вход и записывает строку `DATABASE_URL` в `/etc/dashboard/backend.env` (права 600, владелец `dashboard`).
5. При ошибке удаляет только то, что успел создать в этом же запуске. Если `DATABASE_URL` уже есть в файле, ничего не меняет.

Проверка:

```bash
cd /
sudo -u postgres psql --cluster 17/main -Atc "SELECT rolsuper, rolcreatedb, rolcreaterole FROM pg_roles WHERE rolname = 'dashboard'"   # f|f|f
sudo stat -c '%a %U' /etc/dashboard/backend.env                                                                                      # 600 dashboard
```

**Скрипт остановился: имя занято.** Узнайте, чьё оно: `sudo -u postgres psql --cluster 17/main -c '\l+ dashboard' -c '\du+ dashboard'` и `sudo -u postgres psql --cluster 17/main -d dashboard -c '\dt'`. Ничего не удаляйте и не меняйте, решение за владельцем: свою незаконченную работу скрипт убирает сам, поэтому занятое имя почти всегда значит чужие данные.

**Сменить пароль** (отдельное действие, данные не меняются):

```bash
sudo bash /opt/dashboard/deploy/create_db.sh --new-password && sudo systemctl restart dashboard
```

До смены скрипт проверяет, что роль и база принадлежат этому дашборду, что вход через сокет работает и что новый файл настроек записан. Если что-то сорвалось после смены, он возвращает прежний пароль: дашборд продолжает работать со старым. Исправьте причину и повторите.

Пароль лежит в одном месте. Резервная копия, сводка и ручные запросы ходят через локальный сокет: PostgreSQL видит, что команду запустил системный пользователь `dashboard`, и пускает его в роль `dashboard` без пароля (правило `peer`, в пакетах Ubuntu и Debian оно включено сразу). Поэтому под пользователем `dashboard` не запускайте ничего постороннего: ему доступны все данные дашборда.

## 4. Посмотреть таблицы

**Командой** (агенту этого хватает):

```bash
cd / && sudo -u dashboard psql --cluster 17/main dashboard -c "SELECT key, day, value, source FROM metric_values WHERE dim = '' ORDER BY day DESC LIMIT 20"
```

**В окне браузера** (по желанию владельца) – Adminer, один PHP-файл. Он слушает только `127.0.0.1`, открывается через SSH-туннель и работает, пока открыт терминал. Отдельная роль видит таблицы, но ничего не может изменить.

```bash
sudo apt install -y php-cli php-pgsql
sudo mkdir -p /opt/adminer      # put the file from https://www.adminer.org/ here under the name index.php
cd / && sudo -u postgres psql --cluster 17/main -v ON_ERROR_STOP=1 --single-transaction -d dashboard <<'SQL'
CREATE ROLE dashboard_view LOGIN;
GRANT CONNECT ON DATABASE dashboard TO dashboard_view;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dashboard_view;
ALTER DEFAULT PRIVILEGES FOR ROLE dashboard IN SCHEMA public GRANT SELECT ON TABLES TO dashboard_view;
SQL
sudo -u postgres psql --cluster 17/main -c '\password dashboard_view'      # asks for a password, does not show it
```

На своём компьютере:

```bash
ssh -t -L 8081:127.0.0.1:8081 <сервер> "sudo -u nobody php -S 127.0.0.1:8081 -t /opt/adminer"
```

Откройте `http://127.0.0.1:8081`: система PostgreSQL, сервер `127.0.0.1:<порт>` (порт – из раздела 2), пользователь `dashboard_view`, база `dashboard`. `Ctrl+C` в терминале всё закрывает. В Caddy Adminer не добавляйте: это вход к данным мимо проверки Telegram-id.

## 5. Резервные копии

**На сервере.** Служба `dashboard-backup` из `starter.md` раз в сутки, в 03:10, снимает копию программой `pg_dump`. Дашборд при этом работает. Файл – `/var/lib/dashboard/backup/dashboard.dump`. Первый раз запустите руками:

```bash
sudo systemctl start dashboard-backup && sudo ls -l /var/lib/dashboard/backup/
```

**Увезти с сервера.** Копия рядом с базой не спасает от поломки сервера. В ней цифры бизнеса и Telegram-id, поэтому папка закрыта от других пользователей. Скрипт для другой машины, раз в сутки (хранит семь последних, по дням недели):

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077                                   # new files are readable by this user only
dir="$HOME/dashboard-copies"
mkdir -p "$dir" && chmod 700 "$dir"
f="$dir/dashboard-$(date +%u).dump"
ssh <сервер> 'sudo cat /var/lib/dashboard/backup/dashboard.dump' >"$f.tmp"
test -s "$f.tmp"
mv "$f.tmp" "$f"
```

**Что ещё нужно, чтобы пережить потерю сервера.** В дампе есть цифры, люди и настройки сводки, но от ключей сборщиков там только хеши, а токена бота и паролей нет совсем. Кроме дампа храните:

| Что | Где лежит | Если копии нет |
|---|---|---|
| код проекта | git | собирать заново |
| файлы настроек: токен бота, ключи, доступы сборщиков к источникам | `/etc/dashboard/` | новые значения для всего (ниже) |
| службы и адрес сайта | `/etc/systemd/system/`: все службы дашборда и ваших сборщиков; `/etc/caddy/Caddyfile` | взять из `deploy/` проекта |

Файлы настроек – секреты. Копируйте их после каждого изменения, в ту же закрытую папку или туда, где владелец хранит пароли, и никогда – в git и чат (скрипт с теми же `set` и `umask`, что выше). Службы команда находит сама, тем же поиском, что `move_sqlite.sh check`: в копию попадают и свои сборщики с другими именами, например `ads.service` и `ads.timer`:

```bash
f="$HOME/dashboard-copies/settings.tar.gz"
ssh <сервер> 'sudo bash -s' >"$f.tmp" <<'SH'
set -euo pipefail
cd /
units="$(grep -lsE '/(opt|etc|var/lib)/dashboard(/|"|[[:space:]]|$)' etc/systemd/system/*.service || true)"
[ -n "$units" ]   # a dead link among the units is no reason to stop, an empty list is
for unit in $units; do
  timer="${unit%.service}.timer"
  if [ -f "$timer" ]; then units="$units $timer"; fi
done
tar -cz etc/dashboard etc/caddy/Caddyfile $units
SH
gzip -t "$f.tmp"          # a broken transfer never replaces the good copy
mv "$f.tmp" "$f"
```

**Проверить восстановление.** Копия, которую ни разу не восстанавливали, – не копия:

```bash
sudo bash /opt/dashboard/deploy/restore_check.sh
```

Скрипт создаёт проверочную базу с новым именем, загружает в неё копию, сравнивает число строк и суммы с рабочей базой, удаляет только эту проверочную базу и печатает `restore ok`. Если между копией и проверкой сработал сборщик, числа разойдутся: снимите копию заново и повторите. Файл с другой машины проверяется так же: путь – первым параметром.

**Восстановить по-настоящему** (новый сервер):

1. Выполните `starter.md`, раздел 10, до «Файлы настроек» включительно, и раздел 2 этого файла. Настройки возьмите из копии; из `backend.env` удалите строку `DATABASE_URL` (пароль старого сервера).
2. Создайте базу: раздел 3. Сборщики и дашборд пока не запускайте.
3. Загрузите копию. Всё идёт одной транзакцией: при ошибке база остаётся пустой, исправьте причину и повторите.

```bash
cd / && sudo cat <файл копии> | sudo -u dashboard pg_restore --cluster 17/main --no-owner --no-privileges --single-transaction --dbname=dashboard
```

4. Проверьте порт в `DATABASE_URL` файлов `alerts.env` и `bot.env` (если они есть): он мог измениться.
5. Если копии настроек нет, выпустите новые значения. Токен бота – в BotFather, `SESSION_SECRET` и ключи входа из браузера – новые случайные. Ключ сборщика восстановить нельзя, а его имя в базе занято: `... -m app.keys revoke collector`, затем `... -m app.keys create collector-2`, новый ключ – в `collector.env`.
6. **Закройте доступ заново.** Копии до суток: тот, кого отозвали после неё, снова числится допущенным. До запуска служб покажите владельцу, кто сейчас допущен, и отзовите лишних. Сессии браузера закройте все (если такой вход подключён):

```bash
cd /
sudo -u dashboard psql --cluster 17/main dashboard -c "SELECT tg_id, name FROM allowed_users WHERE revoked_at IS NULL" -c "SELECT name FROM ingest_keys WHERE revoked_at IS NULL"
sudo -u dashboard psql --cluster 17/main dashboard -c "UPDATE allowed_users SET revoked_at = to_char(now() AT TIME ZONE 'UTC', 'YYYY-MM-DD HH24:MI:SS') WHERE tg_id = <id>"
sudo -u dashboard psql --cluster 17/main dashboard -c "DELETE FROM web_sessions" -c "DELETE FROM login_attempts"
```

7. Запустите службы, затем проверьте, что сборщика пускают: `sudo systemctl start dashboard-collector`, и в `ingest_log` появилась свежая строка.
8. Если была роль `dashboard_view`, выполните SQL из раздела 4 ещё раз: права в копию не входят.

## 6. Маленький сервер и обслуживание

- **Настройки памяти не меняйте.** Стандартные (`shared_buffers` 128 МБ, до 100 соединений) рассчитаны на небольшую машину. База дашборда маленькая: год по 50 метрикам и 10 разрезам (182 500 строк) занял при проверке 33 МБ. Выигрыша от настройки на таком объёме нет, а ошибиться легко.
- **Обновления.** Исправления внутри версии 17 приходят с обычным `apt upgrade`; база при этом коротко перезапускается, дашборд переживает это сам. Переход на следующую большую версию – отдельная работа, со свежей копией и «да» владельца.
- **Журнал:** `sudo journalctl -u postgresql@17-main -n 50` и `/var/log/postgresql/`.

## 7. У вас уже стоит дашборд на SQLite

Для тех, кто собрал дашборд по прошлой версии этого скилла: база – один файл, в `backend.env` стоит `DB_PATH`. Проверить: `sudo grep '^DB_PATH=' /etc/dashboard/backend.env`.

Как это устроено. Новый код кладём рядом со старым, в `/opt/dashboard-new`, и готовим всё при работающем дашборде (шаги 1–6). Потом короткая остановка: скрипт `deploy/move_sqlite.sh` переносит данные и включает только экран (шаг 7). Вы сравниваете цифры, и лишь после этого включаются сборщики и бот (шаги 8–9). До шага 9 никто, кроме экрана, не запустится сам, даже после перезагрузки сервера. **До шага 9 возврат ничего не стоит**: новых данных ещё нет.

Правила:
- выполняйте шаги по порядку и не заменяйте команды скрипта своими. Напечатано `STOP` – остановитесь, прочитайте причину, данные при этом целы;
- установка, создание базы, шаги 7 и 9 – только после «да» владельца;
- пути рассчитаны на `starter.md`: код в `/opt/dashboard`, настройки в `/etc/dashboard`, backend на `127.0.0.1:8000`. Если у вас другие, исправьте строки в начале `move_sqlite.sh` и `create_db.sh` до запуска;
- файл SQLite не удаляется. Пишет в него только возврат: отмечает тех, кому закрыли доступ.

### Шаг 1. Запомнить, как было

Откройте дашборд и снимите экраны «Сводка» и всех отделов за 7, 30 и 90 дней: с ними сравните результат. Переезд закончите в тот же день: периоды считаются до вчерашнего дня, завтра цифры сдвинутся сами.

### Шаг 2. Перевести код (на рабочей копии, не на сервере)

Обновите скилл (`git pull`) и работайте в отдельной ветке проекта.

| Файл | Что сделать |
|---|---|
| `app/db.py`, `app/auth.py`, `app/keys.py`, `tools/dev_server.py`, `tests/test_dashboard.py` | заменить целиком на новые из `starter.md` |
| `app/settings.py`, `app/main.py` | заменить целиком; свои правки перенести поверх (см. ниже) |
| `tools/with_pg.sh`, `tests/conftest.py`, `tests/test_deploy.py`, `deploy/create_db.sh`, `deploy/restore_check.sh` | добавить, это новые файлы из `starter.md` |
| `requirements.txt` | добавить строку `psycopg[binary]` |
| `.env.example` | `DB_PATH` заменить на `DATABASE_URL`, как в `starter.md`, раздел 3 |
| `.gitignore` | добавить `*.dump`; строки `*.db*` оставить |
| `deploy/dashboard.service`, `deploy/dashboard-bot.service`, `deploy/dashboard-backup.service` | заменить на новые из `starter.md`, раздел 10; свои правки служб перенести поверх |
| `deploy/move_sqlite.sh`, `tools/sqlite_to_postgres.py` и их тесты | добавить, код в конце этого раздела |
| `app/metrics.py`, `static/`, `collectors/`, таймеры, Caddyfile | **не трогать**: там ваши метрики, экраны и источники, от базы они не зависят |
| `bot/bot.py` | не трогать, если бот не отвечает на `/alerts` |
| Если бот отвечает на `/alerts` | старый ответ читает файл SQLite: замените его двумя правками из `alerts.md`, раздел 12 |
| Если подключён вход из браузера: `app/weblogin.py`, `tests/test_web_login.py` | заменить на новые из `web-login.md`; правки `settings.py` и `main.py` из того же файла применить заново; `static/` и правки `bot/bot.py` не трогать |
| Если подключены алерты: `alerts/store.py`, `alerts/morning.py`, `deploy/dashboard-alerts.service` | заменить на новые из `alerts.md`; файл службы положить в `deploy/`; добавить `tests/test_alerts.py`. Файл `tests/test_alerts_command.py` (раздел 12) – только если бот отвечает на `/alerts` |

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

Если у вас есть **свои таблицы** (или `events` из `database.md`), их создание в PostgreSQL добавьте в `SCHEMA` в `app/db.py`, с типами из этой таблицы. Скрипт переноса скопирует и их, порядок таблиц и связи между ними он учитывает сам. Таблицу с данными, которой нет в PostgreSQL, он не пропустит молча: откажется и назовёт её.

Готово, когда тесты зелёные, без «skipped» (PostgreSQL 17 нужен и здесь, см. `starter.md`, раздел 2):

```bash
venv/bin/pip install -r requirements-dev.txt
bash tools/with_pg.sh venv/bin/python -m pytest
```

### Шаг 3. Поставить PostgreSQL на сервер

Раздел 2 этого файла, вместе с проверкой, какие кластеры уже стоят. Ещё нужны пакеты из `starter.md`, раздел 10, «Что должно быть на сервере». Старый дашборд продолжает работать.

### Шаг 4. Положить новый код рядом со старым

Если проект лежит на другом компьютере, сначала доставьте на сервер проверенную версию. Закоммитьте её и выполните в папке проекта; уходит ровно последний коммит, без `.env` и всего, чего нет в git:

```bash
git archive --format=tar HEAD | ssh <сервер> 'mkdir -m 700 dashboard-checked && tar -x -C dashboard-checked'
```

Дальше всё на сервере, из папки проекта (после доставки это `cd ~/dashboard-checked`; когда переезд закончен, её можно удалить). Скрытые файлы, настройки, базы и дампы команда не переносит:

```bash
sudo mkdir -p /opt/dashboard-new
sudo rsync -a --chown=root:root --chmod=D755,F644 --exclude='.*' --exclude='*.env' --exclude='*.key' --exclude='*.pem' \
  --exclude='*.db*' --exclude='*.sqlite*' --exclude='*.dump*' --exclude=venv --exclude=__pycache__ ./ /opt/dashboard-new/
```

Окружение Python запоминает путь, по которому его создали, а новый код переедет в `/opt/dashboard`. Поэтому `venv` создаётся сразу под этим именем. Команда показывает новую папку на месте старой только самой себе; работающий дашборд этого не видит, его файлы не меняются:

```bash
cd / && sudo unshare --mount bash -ec '
  mount --bind /opt/dashboard-new /opt/dashboard
  cd /opt/dashboard
  "$0" -m venv --clear venv
  venv/bin/python -m pip install -r requirements.txt' python3
```

Последнее слово команды – каким Python создать окружение, нужен 3.12 или новее. Если `python3 --version` показывает более старый, напишите вместо него `python3.12` (с пакетом `python3.12-venv`) или тот, на котором работает старый дашборд: `"$(readlink -f /opt/dashboard/venv/bin/python)"`.

### Шаг 5. Создать роль и базу

```bash
sudo bash /opt/dashboard-new/deploy/create_db.sh
```

Скрипт допишет `DATABASE_URL` в `/etc/dashboard/backend.env`. Старая версия эту строку не читает. Если скрипт ответил `DATABASE_URL is already set`, строка осталась от чего-то другого: спросите владельца, чья она. Шаг 6 примет только базу, которую создал `create_db.sh`. Команду создания пустых файлов настроек из `starter.md` **не запускайте**: она очистит ваши.

### Шаг 6. Проверка и репетиция

```bash
sudo bash /opt/dashboard-new/deploy/move_sqlite.sh check
```

Дашборд работает, ничего не меняется. Скрипт:
- берёт путь к базе у **работающей** службы, а не из инструкции;
- находит службы, которые используют папки дашборда, и их таймеры, и запоминает, какие включены. Просмотрите список. Вашего сборщика в нём нет – остановитесь: он не остановится при переезде. Есть чужая служба – тоже остановитесь;
- проверяет базу, в которую пойдёт перенос, – именно ту, что стоит в `DATABASE_URL`: она на этом сервере, в кластере `17/main`, создана `create_db.sh` и пустая. Адреса в `bot.env` и `alerts.env`, если они там уже есть, должны вести в неё же;
- показывает файлы, которые есть только в старой папке (`LOOK`). Нужные положите в `/opt/dashboard-new`;
- показывает задания cron, которые используют дашборд. До шага 7 закомментируйте их строки, иначе `switch` откажется; верните после шага 9;
- переносит копию данных во временную базу и сверяет её. Здесь всплывают все отказы переноса, пока ничего не остановлено: повреждённый файл, лишняя таблица, текст, который PostgreSQL не принимает.

Нужны `ok` в каждой строке, `all tables match` и `ready` в конце. Покажите вывод владельцу и получите «да» на остановку.

### Шаг 7. Переключить

```bash
sudo bash /root/dashboard-move/move_sqlite.sh switch
```

Сначала, пока дашборд работает, скрипт повторяет проверку базы, сохраняет копии файлов всех служб и сверяет, что путь к SQLite и список служб те же, что на шаге 6. Что-то изменилось – `STOP`, ничего не остановлено: запустите `check` снова.

Затем он останавливает все найденные службы и таймеры, запрещает им запускаться до шага 9 (и после перезагрузки сервера тоже), снимает копию файла SQLite рядом с ним (`before-postgres-<время>.db`), проверяет её на повреждения и переносит **именно её**. Старый код остаётся в `/opt/dashboard-sqlite`. Перенос идёт одной транзакцией, затем второй запуск только сверяет: `all tables match` печатается дважды. В `alerts.env` и `bot.env` дописывается адрес базы. В конце включается один backend.

Если что-то не сошлось, в PostgreSQL не записано ничего, а скрипт печатает команду возврата.

### Шаг 8. Сравнить экраны

Откройте дашборд кнопкой меню бота (сам бот пока молчит) и сравните с экранами из шага 1: «Сводка» и отделы, 7, 30 и 90 дней. Цифры те же. Сборщики стоят, пропуск не страшен: они каждый раз присылают последние дни заново.

Что-то не так – возвращайтесь (ниже), это бесплатно. Всё верно – получите «да» владельца на шаг 9.

### Шаг 9. Впустить новые данные

```bash
sudo bash /root/dashboard-move/move_sqlite.sh open
```

Запрет на запуск снимается, включается всё, что работало до переезда. Если какая-то служба не запустилась, скрипт назовёт её: исправьте и повторите ту же команду. С этого момента новые данные есть только в PostgreSQL. Проверьте:

1. Сборщик: `sudo systemctl start dashboard-collector`, затем `cd / && sudo -u dashboard psql --cluster 17/main dashboard -c "SELECT * FROM ingest_log ORDER BY id DESC LIMIT 3"`. Прежний ключ работает, менять его не нужно.
2. Если бот отвечает на `/alerts`: владелец отправляет `/alerts` и видит свои настройки. Без Telegram – команда в конце раздела 12 `alerts.md`.
3. Если подключена сводка: `--dry-run` из `alerts.md`, раздел 11.
4. Первая копия: `sudo systemctl start dashboard-backup && sudo bash /opt/dashboard/deploy/restore_check.sh`, ответ `restore ok`.
5. Таймеры: `systemctl list-timers --all | grep dashboard`.

Отозванные люди остаются отозванными, вход из браузера и настройки сводки переезжают вместе с базой. Старые отметки `last_used_at` у ключей сборщиков переносятся как есть: старая версия могла писать их в поясе бизнеса, а не в UTC, поэтому до первого обращения с этим ключом время может отличаться на несколько часов.

### Вернуться на SQLite

```bash
sudo bash /root/dashboard-move/move_sqlite.sh back
```

Команда работает с любого места после начала шага 7, в том числе если он оборвался. Она останавливает всё, возвращает старый код и файлы служб и включает те службы и таймеры, которые работали до переезда. Новый код возвращается в `/opt/dashboard-new`.

- **До шага 9** ничего не теряется. Скрипт сам сверяет цифры, людей, ключи и настройки с тем, что было сразу после переноса, до и после остановки. Если что-то изменилось, он откажется, как после шага 9.
- **После шага 9** (или если новые данные всё же пришли) скрипт остановится и перечислит, чего в файле SQLite нет: цифры, присланные после переезда (последние дни сборщики пришлют сами, более ранние правки пропадут), новые люди и ключи, настройки `/alerts`, журнал сводки (сегодняшняя может прийти второй раз). Если владелец согласен, сначала снимите копию, затем повторите с `--lose-new-data`:

```bash
cd / && sudo -u dashboard sh -c 'umask 077; pg_dump --cluster 17/main -Fc -f "/var/lib/dashboard/before-back.dump" dashboard'
```

- **Закрытый доступ остаётся закрытым.** Всех людей и ключи, отозванные в PostgreSQL, скрипт отзывает и в файле SQLite, а сессии браузера закрывает: войти нужно заново.
- **PostgreSQL не отвечает или перенесённых таблиц в нём больше нет.** Узнать, кого отозвали, негде, и скрипт остановится. Сначала почините базу. Крайний случай – `back --without-revokes`: сразу после него закройте доступ этим людям руками.

**Новая попытка.** Исправьте причину в `/opt/dashboard-new`. Запустите `check` (шаг 6). Если прошлый перенос не успел ничего записать, он пройдёт, удалять ничего не нужно. Если он ответил `holds the previous attempt`, после «да» владельца удалите прошлый перенос этой командой и начните с шага 5. Команда удаляет базу, только если на ней стоит пометка, которую оставил `back`:

```bash
cd /
mark="$(sudo -u postgres psql --cluster 17/main -Atc "SELECT shobj_description(oid, 'pg_database') FROM pg_database WHERE datname = 'dashboard'")"
if [ "$mark" = "dashboard: left by move_sqlite.sh back" ]; then
  sudo -u postgres dropdb --cluster 17/main dashboard && sudo -u postgres dropuser --cluster 17/main dashboard \
    && sudo sed -i '/^DATABASE_URL=/d' /etc/dashboard/backend.env
else
  echo "STOP: this database was not left by the move, do not delete it"
fi
```

Любой другой ответ про базу – не повод её удалять: остановитесь и спросите владельца. После `back --without-revokes` пометки нет, это тоже решает он.

### Когда всё хорошо

Через неделю без замечаний, после «да» владельца: удалите строку `DB_PATH` из `backend.env`, `alerts.env` и `bot.env`, папки `/opt/dashboard-sqlite` (старая команда выкладки могла занести туда `.env` и `.git`) и `/root/dashboard-move`. Копию `before-postgres-<время>.db` увезите с сервера и храните вместе с остальными, затем удалите её, старый файл базы и старую копию `/var/lib/dashboard/backup/dashboard.db`.

### Если вы уже переходили на Postgres по старой версии этого файла

Данные переносить не нужно: таблицы те же, `move_sqlite.sh` не нужен. Снимите копию базы, выполните шаг 2, выложите код и файлы служб как обычное обновление (`starter.md`, конец раздела 10), `DATABASE_URL` остаётся прежним. Если база живёт в Supabase, прочитайте ещё раздел 8.

### Скрипты переезда и их тесты

`deploy/move_sqlite.sh`:

```bash
#!/usr/bin/env bash
# Move a running dashboard from SQLite to PostgreSQL on the server, step by step (references/postgres.md, section 7).
#   sudo bash /opt/dashboard-new/deploy/move_sqlite.sh check
#       find the real database and services, rehearse the move on a throwaway PostgreSQL. Stops and changes nothing.
#   sudo bash /root/dashboard-move/move_sqlite.sh switch
#       stop everything, take a checked snapshot, change the code, move the data, start the backend ONLY.
#   sudo bash /root/dashboard-move/move_sqlite.sh open
#       start the rest (bot, collectors, timers): from here new data exists only in PostgreSQL.
#   sudo bash /root/dashboard-move/move_sqlite.sh back
#       return to SQLite. Free before «open»; after it the script says what is lost and asks for --lose-new-data.
# The SQLite file is never deleted. Only «back» writes to it: people revoked in the meantime stay revoked.
set -euo pipefail

state=/root/dashboard-move      # what was found and saved, for the next commands
code=/opt/dashboard             # the running code
new=/opt/dashboard-new          # the prepared new code with its own venv
old=/opt/dashboard-sqlite       # the old code during and after the move
conf=/etc/dashboard
units=/etc/systemd/system
backend=http://127.0.0.1:8000
export PGCLUSTER=17/main LC_ALL=C.UTF-8
unset PGHOST PGHOSTADDR PGPORT PGUSER PGDATABASE PGSERVICE PGPASSWORD PGOPTIONS

stop() { echo "STOP: $1" >&2; exit 1; }
say() { echo "== $1"; }
stage() { cat "$state/stage" 2>/dev/null || echo none; }
as_dashboard() { runuser -u dashboard -- "$@"; }
ask() { as_dashboard psql -X -At -w -v ON_ERROR_STOP=1 -d dashboard -c "$1"; }
cron_files() { grep -rlsE "^[^#]*$code(/|[[:space:]]|\$)" /etc/cron* /var/spool/cron || true; }
tables="SELECT count(*) FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
        WHERE n.nspname !~ '^pg_' AND n.nspname <> 'information_schema'"

# The database file of the RUNNING backend goes into db.
running_db() {
  local pid
  systemctl is-active --quiet dashboard || stop "the old dashboard must be running: the path of its database is taken from it"
  pid="$(systemctl show -p MainPID --value dashboard)"
  db="$(tr '\0' '\n' <"/proc/$pid/environ" | sed -n 's/^DB_PATH=//p')"
  if [[ -z "$db" ]]; then stop "the running service has no DB_PATH: this is not the SQLite version"; fi
  if [[ "$db" != /* ]]; then db="$(readlink "/proc/$pid/cwd")/$db"; fi
  if [[ ! -f "$db" ]]; then stop "the running service points to $db, but there is no such file"; fi
  db="$(readlink -f "$db")"
}

# One database for everything below: «dashboard» in 17/main, made by create_db.sh and still empty. DATABASE_URL of the
# backend (goes into url) and the addresses of the bot and the digest must lead to it. Runs before anything stops.
verify_target() {
  local port name here there mark
  local same="SELECT extract(epoch FROM pg_postmaster_start_time())::text || ' ' || oid FROM pg_database WHERE datname = current_database()"
  if [[ "$(grep -c '^[[:space:]]*DATABASE_URL' "$conf/backend.env")" != 1 ]]; then
    stop "$conf/backend.env must have exactly one line DATABASE_URL. No line at all: run create_db.sh first"
  fi
  port="$(ask 'SHOW port')" || stop "the database «dashboard» in the cluster $PGCLUSTER does not answer (postgres.md, section 7, step 5)"
  url="$(sed -n 's/^DATABASE_URL=//p' "$conf/backend.env")"
  url="${url//\"/}"
  if ! [[ "$url" =~ ^postgresql://dashboard:[0-9A-Za-z]+@127\.0\.0\.1:$port/dashboard$ ]]; then
    stop "DATABASE_URL in $conf/backend.env is not the address that create_db.sh writes (cluster $PGCLUSTER, database «dashboard»).
  Ask the owner whose address it is. Do not touch the database behind it"
  fi
  socket_url="postgresql:///dashboard?host=/var/run/postgresql&port=$port"
  for name in alerts bot; do
    if grep -s '^[[:space:]]*DATABASE_URL' "$conf/$name.env" | grep -qvxF "DATABASE_URL=\"$socket_url\""; then
      stop "$conf/$name.env leads to another database. The line must be: DATABASE_URL=\"$socket_url\""
    fi
  done
  if grep -rqs DATABASE_URL "$new/deploy/dashboard.service" "$units/dashboard.service.d"; then
    stop "DATABASE_URL is set in dashboard.service itself. It must be in $conf/backend.env only"
  fi
  here="$(ask "$same")" || stop "the database «dashboard» does not answer over the local socket"
  # The driver may quote the address with the password in an error, so its text is never shown.
  there="$(DATABASE_URL="$url" as_dashboard "$new/venv/bin/python" -c '
import os, sys, psycopg
with psycopg.connect(os.environ["DATABASE_URL"], connect_timeout=5) as conn:
    print(conn.execute(sys.argv[1]).fetchone()[0])' "$same" 2>/dev/null)" \
    || stop "DATABASE_URL in $conf/backend.env does not log in. A new password: create_db.sh --new-password"
  if [[ "$here" != "$there" ]]; then stop "DATABASE_URL and the cluster $PGCLUSTER are two different databases"; fi
  mark="$(ask "SELECT shobj_description(oid, 'pg_database') FROM pg_database WHERE datname = 'dashboard'")"
  if [[ "$mark" == "dashboard: left by move_sqlite.sh back" ]]; then
    stop "the PostgreSQL database holds the previous attempt: postgres.md, section 7, «Новая попытка»"
  fi
  if [[ "$mark" != "dashboard: made by create_db.sh" || "$(ask "$tables")" != 0 ]]; then
    stop "the PostgreSQL database «dashboard» already has tables or was not made by create_db.sh. Do not delete it, ask the owner"
  fi
}

# «unit state» for every service that uses the dashboard's folders, with its timer. Timers first: the order of stopping.
find_units() {
  local found unit name
  found="$(cd "$units" && grep -lsE '/(opt|etc|var/lib)/dashboard(/|"|[[:space:]]|$)' ./*.service | sed 's|^\./||')" || true
  if [[ "$found" == *@* ]]; then stop "a template unit is among the dashboard's services, this script cannot stop its instances: $found"; fi
  while read -r unit; do
    name="${unit%.service}.timer"
    if [[ -f "$units/$name" ]]; then echo "$name"; fi
    echo "$unit"
  done <<<"$found" | sort -u | sort -t. -k2,2r -s | while read -r unit; do
    echo "$unit $(systemctl is-active "$unit" || true)"
  done
}

# Until «open» nothing but the backend starts: not by a timer, not after a reboot, not by hand.
hold() {
  local unit
  while read -r unit _; do
    if [[ "$unit" == dashboard.service ]]; then continue; fi
    mkdir -p "$units/$unit.d"
    printf '[Unit]\nConditionPathExists=!%s\n' "$state/stage" >"$units/$unit.d/zz-dashboard-move.conf"
  done <"$state/units"
  systemctl daemon-reload
}

release() {
  local unit
  while read -r unit _; do
    rm -f "$units/$unit.d/zz-dashboard-move.conf"
    rmdir "$units/$unit.d" 2>/dev/null || true  # stays when it has other files
  done <"$state/units"
  systemctl daemon-reload
}

# What PostgreSQL holds: a line per person, key and table. Left out: titles of metrics (the code writes them at every
# start) and browser logins (everybody logs in again anyway).
facts() {
  as_dashboard psql -X -At -F ' ' -w -v ON_ERROR_STOP=1 -d dashboard <<'SQL'
SELECT CASE WHEN revoked_at IS NULL THEN 'open' ELSE 'closed' END, 'person:' || tg_id, md5(name) FROM allowed_users ORDER BY tg_id;
SELECT CASE WHEN revoked_at IS NULL THEN 'open' ELSE 'closed' END, 'key:' || md5(key_hash), md5(name) FROM ingest_keys ORDER BY 2;
SELECT format('SELECT %L, %L, count(*), coalesce(sum(hashtextextended(whole_row::text, 0)), 0) FROM %I.%I whole_row',
              'table', c.relname, n.nspname, c.relname)
  FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
  WHERE c.relkind = 'r' AND n.nspname !~ '^pg_' AND n.nspname <> 'information_schema'
    AND c.relname NOT IN ('allowed_users', 'ingest_keys', 'metric_defs', 'login_attempts', 'web_sessions', 'sqlite_import')
  ORDER BY c.relname \gexec
SQL
}

# Is everything as «switch» left it? People and keys closed since then do not count: «back» closes them in SQLite too.
unchanged() {
  # shellcheck disable=SC2016  # awk, not shell
  local rest='NR == FNR { if ($1 == "closed") gone[$2]; next } !($2 in gone)'
  facts >"$state/facts.now" && [[ -s "$state/facts" ]] \
    && cmp -s <(awk "$rest" "$state/facts.now" "$state/facts") <(awk "$rest" "$state/facts.now" "$state/facts.now")
}

# A consistent copy of the SQLite file $1 into the new file $2, checked for damage.
snapshot() {
  as_dashboard python3 - "$1" "$2" <<'PY'
import os
import sqlite3
import sys
from pathlib import Path

os.umask(0o077)
source = sqlite3.connect(Path(sys.argv[1]).as_uri() + "?mode=ro", uri=True)
target = sqlite3.connect(sys.argv[2])
source.backup(target)
source.close()
target.execute("PRAGMA journal_mode=DELETE")
answer = target.execute("PRAGMA integrity_check").fetchall()
target.close()
if answer != [("ok",)]:
    sys.exit("STOP: integrity_check: the SQLite file is damaged, do not move it")
PY
}

# Run the copy script of the project folder $1 on the snapshot $2. The address comes from the environment, not argv.
import_into() {
  (cd "$1" && as_dashboard venv/bin/python tools/sqlite_to_postgres.py "$2")
}

stop_units() {
  local unit
  while read -r unit _; do systemctl stop "$unit" || true; done <"$state/units"  # the next loop decides
  while read -r unit _; do
    if systemctl is-active --quiet "$unit"; then stop "$unit does not stop"; fi
  done <"$state/units"
}

start_units() {  # one broken unit does not keep the others from starting
  local unit was broken=""
  while read -r unit was; do
    if [[ "$was" == active ]] && ! systemctl start "$unit"; then broken="$broken $unit"; fi
  done < <(tac "$state/units")
  for _ in 1 2 3; do  # systemd reports a start before the program has read its settings: look whether it stays
    sleep 2
    while read -r unit was; do
      if [[ "$was" == active && "$broken " != *" $unit "* ]] && ! systemctl is-active --quiet "$unit"; then broken="$broken $unit"; fi
    done <"$state/units"
  done
  if [[ -n "$broken" ]]; then stop "did not start:$broken. Repair (journalctl -u <unit>) and repeat this command"; fi
}

check() {
  local db name work extra url socket_url
  if [[ "$(stage)" != none && "$(stage)" != checked ]]; then stop "the move has already begun (stage: $(stage))"; fi
  if [[ ! -x "$new/venv/bin/python" ]]; then stop "no prepared code in $new"; fi
  if [[ -e "$old" ]]; then stop "$old already exists: look what it is and move it away first"; fi
  rm -f "$state/stage"  # an earlier rehearsal does not count any more
  if [[ -n "$(grep -lsIF "$new/" "$new"/venv/bin/* || true)" ]]; then
    stop "$new/venv was built for a path that will change, its commands would break. Build it as in postgres.md, section 7, step 4"
  fi
  running_db
  if [[ "$db" == "$code/"* ]]; then stop "the database lies inside $code, and this folder will be replaced. Move the file out first"; fi

  verify_target

  install -d -m 700 "$state"
  find_units >"$state/units.new"
  mv "$state/units.new" "$state/units"
  for name in dashboard dashboard-bot dashboard-backup dashboard-alerts; do
    if [[ -f "$units/$name.service" && ! -f "$new/deploy/$name.service" ]]; then
      stop "$name.service is installed on the server, but there is no new version in $new/deploy"
    fi
  done
  echo "$db" >"$state/db_path"
  say "database of the running service: $db"
  say "these units will be stopped and later started as they are now:"
  cat "$state/units"
  extra="$(cron_files)"
  if [[ -n "$extra" ]]; then
    say "LOOK: cron also uses $code. «switch» refuses until these lines are commented out; return them after «open»:"
    echo "$extra"
  fi
  extra="$(diff -rq --exclude=venv --exclude=__pycache__ --exclude=tests "$code" "$new" | grep "^Only in ${code}[/:]")" || true
  if [[ -n "$extra" ]]; then
    say "LOOK: these files exist only in the old folder. If the dashboard or a collector needs one, put it into $new:"
    echo "$extra"
  fi

  say "rehearsal on a throwaway PostgreSQL, the dashboard keeps working"
  work="$(as_dashboard mktemp -d /var/tmp/dashmove.XXXXXX)"
  # shellcheck disable=SC2064  # the path is fixed now on purpose
  trap "rm -rf '$work'" EXIT
  snapshot "$db" "$work/snapshot.db"
  # shellcheck disable=SC2016  # expanded by the inner shell
  (cd "$new" && TMPDIR="$work" as_dashboard bash tools/with_pg.sh bash -c \
    'DATABASE_URL="$TEST_DATABASE_URL" exec venv/bin/python tools/sqlite_to_postgres.py "$1"' _ "$work/snapshot.db")
  if ! [[ "$0" -ef "$state/move_sqlite.sh" ]]; then install -m 700 "$0" "$state/move_sqlite.sh"; fi
  echo checked >"$state/stage"
  say "ready. Next, after the owner's «yes»: sudo bash $state/move_sqlite.sh switch"
}

switch() {
  local db copy busy name extra url socket_url
  if [[ "$(stage)" != checked ]]; then stop "run «check» first (stage: $(stage))"; fi
  # Everything that can refuse in advance does it here, while the dashboard still works.
  if [[ ! -d "$new" || -e "$old" ]]; then stop "$new is gone or $old has appeared. Nothing is stopped, run «check» again"; fi
  verify_target
  extra="$(cron_files)"
  if [[ -n "$extra" ]]; then stop "cron still uses $code, comment these lines out first. Nothing is stopped: $extra"; fi
  find_units >"$state/units.new"
  if ! cmp -s <(cut -d' ' -f1 "$state/units") <(cut -d' ' -f1 "$state/units.new"); then
    stop "the services are not the ones that «check» found. Nothing is stopped, run «check» again"
  fi
  mv "$state/units.new" "$state/units"
  rm -rf "$state/unit-files"
  mkdir "$state/unit-files"
  while read -r name _; do
    if ! cp -a "$units/$name" "$state/unit-files/" || ! cmp -s "$units/$name" "$state/unit-files/$name"; then
      stop "$name could not be copied. Nothing is stopped"
    fi
  done <"$state/units"
  running_db
  if [[ "$db" != "$(cat "$state/db_path")" ]]; then
    stop "the running service now uses $db, the rehearsal was with $(cat "$state/db_path"). Nothing is stopped, run «check» again"
  fi

  trap 'echo "STOP: the move is not finished, the SQLite file is untouched. Return: sudo bash $state/move_sqlite.sh back" >&2' EXIT
  echo switching >"$state/stage"
  say "stopping these units; until «open» only the backend can start, also after a reboot:"
  cat "$state/units"
  hold
  stop_units
  busy="$(find /proc/[0-9]*/fd -lname "$db*" 2>/dev/null | head -n 1)" || true
  if [[ -n "$busy" ]]; then stop "another process still has $db open: $busy"; fi

  copy="$(dirname "$db")/before-postgres-$(date -u +%Y%m%dT%H%M%SZ).db"
  snapshot "$db" "$copy"
  echo "$copy" >"$state/snapshot"
  say "checked snapshot: $copy"

  mv "$code" "$old"
  mv "$new" "$code"
  for name in dashboard dashboard-bot dashboard-backup dashboard-alerts; do
    if [[ -f "$units/$name.service" ]]; then install -m 644 "$code/deploy/$name.service" "$units/$name.service"; fi
  done
  systemctl daemon-reload

  # The digest and a bot that answers /alerts read the database too: over the local socket, without a password.
  for name in alerts bot; do
    if grep -qs '^DB_PATH=' "$conf/$name.env" && ! grep -q '^DATABASE_URL=' "$conf/$name.env"; then
      printf '\nDATABASE_URL="%s"\n' "$socket_url" >>"$conf/$name.env"
      say "DATABASE_URL added to $conf/$name.env"
    fi
  done

  say "moving the data"
  DATABASE_URL="$url" import_into "$code" "$copy"
  say "second run: only compares"
  DATABASE_URL="$url" import_into "$code" "$copy"
  facts >"$state/facts"  # «back» compares with it

  systemctl start dashboard
  python3 - "$backend/healthz" <<'PY'
import sys
import time
import urllib.request

for _ in range(30):
    try:
        with urllib.request.urlopen(sys.argv[1], timeout=2) as answer:
            sys.exit(0 if answer.status == 200 else 1)
    except OSError:
        time.sleep(1)
sys.exit("the backend does not answer, look at: journalctl -u dashboard -n 50")
PY
  facts >"$state/facts.now"  # the start may add people from ALLOWED_TG_IDS, as the old version did, but never numbers
  if ! cmp -s <(grep '^table ' "$state/facts") <(grep '^table ' "$state/facts.now"); then
    stop "something else already writes to PostgreSQL, find it"
  fi
  mv "$state/facts.now" "$state/facts"
  echo switched >"$state/stage"
  trap - EXIT
  say "the backend works on PostgreSQL; collectors, bot and timers still stand. Compare the screens now."
  say "everything is right: sudo bash $state/move_sqlite.sh open      something is wrong: ... back"
}

open_all() {
  case "$(stage)" in switched | opened) ;; *) stop "run «switch» first (stage: $(stage))" ;; esac
  echo opened >"$state/stage"
  release
  start_units
  say "started as before the move:"
  systemctl list-timers --all 'dashboard*' --no-pager
}

# People and keys revoked in PostgreSQL become revoked in the SQLite file too, web sessions are closed.
carry_revokes() {
  local revoked
  revoked="$(ask "SELECT json_build_object(
    'people', (SELECT coalesce(json_agg(json_build_array(tg_id, revoked_at)), '[]') FROM allowed_users WHERE revoked_at IS NOT NULL),
    'keys', (SELECT coalesce(json_agg(json_build_array(revoked_at, key_hash)), '[]') FROM ingest_keys WHERE revoked_at IS NOT NULL))")"
  # shellcheck disable=SC2016  # Python, not shell
  as_dashboard python3 -c '
import json
import sqlite3
import sys

revoked = json.load(sys.stdin)
db = sqlite3.connect(sys.argv[1])
with db:
    db.executemany("INSERT INTO allowed_users(tg_id, revoked_at) VALUES (?, ?) ON CONFLICT(tg_id) DO UPDATE SET "
                   "revoked_at = COALESCE(allowed_users.revoked_at, excluded.revoked_at)", revoked["people"])
    db.executemany("UPDATE ingest_keys SET revoked_at = ? WHERE key_hash = ? AND revoked_at IS NULL", revoked["keys"])
    for table in ("login_attempts", "web_sessions"):
        if db.execute("SELECT 1 FROM sqlite_master WHERE name = ?", (table,)).fetchone():
            db.execute(f"DELETE FROM {table}")
db.close()
' "$1" <<<"$revoked"
}

back() {
  local db moved name lost
  lost="new data has already arrived in PostgreSQL. The SQLite file does not have it: numbers sent since the move
  (collectors send the last days again, older corrections are lost), people added, new collector keys, settings of
  /alerts, the log of the digest (today's digest may come twice). Revoked people and keys stay revoked.
  Everybody has to log in to the browser version again. If the owner agrees: sudo bash $0 back --lose-new-data"
  case "$(stage)" in none | checked) stop "nothing to return from (stage: $(stage))" ;; esac
  db="$(cat "$state/db_path")"
  while read -r name _; do
    if [[ ! -f "$state/unit-files/$name" ]]; then stop "the saved copy of $name is gone from $state/unit-files. Nothing is stopped"; fi
  done <"$state/units"
  moved="$(ask "SELECT to_regclass('sqlite_import') IS NOT NULL")" || moved=unknown
  # After a finished «switch» the moved tables must be there. Without them nobody can say what is lost: the same case.
  if [[ "$moved" == f && "$(stage)" != switching ]]; then moved=unknown; fi
  if [[ "$moved" == unknown && "${1:-}" != --without-revokes ]]; then
    stop "PostgreSQL does not answer or the moved tables are gone, so nobody knows who was revoked since the move and what new data there is. Repair it.
  Last resort: «back --without-revokes». Everything that arrived after «open» is lost, and you must close the access
  of the people revoked since the move by hand at once"
  elif [[ "$moved" != unknown && "${1:-}" == --without-revokes ]]; then
    stop "PostgreSQL answers, --without-revokes is not needed: run «back»"
  fi
  if [[ "$moved" == t && "${1:-}" != --lose-new-data ]]; then
    if [[ "$(stage)" == opened ]] || ! unchanged; then stop "$lost"; fi
  fi
  say "stopping"
  stop_units
  if [[ "$moved" == t && "${1:-}" != --lose-new-data ]] && ! unchanged; then  # it came between the look and the stop
    systemctl start dashboard || true
    stop "$lost"
  fi
  if [[ "$moved" == t ]]; then
    carry_revokes "$db"
    say "revoked people and keys are revoked in the SQLite file too"
  fi
  if [[ "$moved" != unknown && "$(ask "$tables")" != 0 ]]; then  # «switch» began with an empty database, so all of it is this move
    ask "COMMENT ON DATABASE dashboard IS 'dashboard: left by move_sqlite.sh back'" >/dev/null
  fi
  if [[ -d "$old" ]]; then
    if [[ -d "$code" ]]; then  # no such folder: a break between two renames, the new code is in $new already
      if [[ -e "$new" ]]; then mv "$new" "$new-$(date -u +%Y%m%dT%H%M%SZ)"; fi
      mv "$code" "$new"
    fi
    mv "$old" "$code"
  fi
  while read -r name _; do cp -a "$state/unit-files/$name" "$units/"; done <"$state/units"
  release
  start_units
  mv "$state" "$state-$(date -u +%Y%m%dT%H%M%SZ)"
  say "the dashboard works on SQLite again: $db. The new code waits in $new"
}

if [[ "$(id -u)" -ne 0 ]]; then stop "run as root (sudo)"; fi
case "${1:-}" in
  check) check ;;
  switch) switch ;;
  open) open_all ;;
  back) back "${2:-}" ;;
  *) stop "usage: move_sqlite.sh check | switch | open | back" ;;
esac
```

`tests/test_move_sqlite.py`:

```python
"""deploy/move_sqlite.sh from the first check to the way back, in the sandbox of tests/test_deploy.py."""

from __future__ import annotations

import sqlite3
import subprocess
import sys
import threading
from collections.abc import Iterator
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path

import pytest

from tests.test_deploy import ROOT, Server, server  # noqa: F401 - the fixture
from tests.test_sqlite_to_postgres import OLD_SCHEMA

ACTIVE = {"dashboard.service", "dashboard-bot.service", "dashboard-collector.timer", "ads.timer"}
FOREIGN = "dashboards-other.service"  # a neighbour with a similar name


def old_unit(server: Server) -> str:  # noqa: F811
    return f"EnvironmentFile={server.root}/etc/dashboard/x.env\n"


class Health(BaseHTTPRequestHandler):
    """Plays the backend that systemd would have started."""

    def do_GET(self) -> None:  # noqa: N802
        self.send_response(200)
        self.end_headers()

    def log_message(self, *args: object) -> None:
        pass


def old_database(path: Path, value: float) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    db = sqlite3.connect(path)
    db.executescript(OLD_SCHEMA + f"""
        INSERT INTO allowed_users(tg_id) VALUES (1), (2);
        INSERT INTO metric_defs VALUES ('sales.revenue', 'sales', 'Выручка', 'money', 'sum');
        INSERT INTO metric_values(key, day, value, source) VALUES ('sales.revenue', '2026-03-01', {value}, 'crm');
        INSERT INTO ingest_keys(name, key_hash) VALUES ('collector', 'h1');
        INSERT INTO ingest_log(key_name, source, rows) VALUES ('collector', 'crm', 1);
        CREATE TABLE web_sessions (tg_id INTEGER)""")
    db.close()


@pytest.fixture()
def moved(server: Server, monkeypatch: pytest.MonkeyPatch) -> Iterator[Server]:  # noqa: F811
    """A server with the old version: DB_PATH points to an unusual place, a stale file lies in the usual one."""
    root = server.root
    old_database(root / "var/lib/dashboard/dashboard.db", 1.0)
    old_database(root / "var/lib/dashboard/real/live.db", 777.5)
    units = root / "etc/systemd/system"
    units.mkdir(parents=True)
    for name in ("dashboard.service", "dashboard-bot.service", "dashboard-collector.service", "dashboard-collector.timer", "ads.timer"):
        (units / name).write_text(old_unit(server), encoding="utf-8")
    (units / "ads.service").write_text(f"ExecStart={root}/opt/dashboard/venv/bin/python ads.py\n", encoding="utf-8")
    (units / "dashboards-other.service").write_text("ExecStart=/opt/dashboards-other/run\n", encoding="utf-8")
    for name in ACTIVE | {FOREIGN}:
        (root / "active" / name).touch()
    process = root / "proc/77"
    process.mkdir(parents=True)
    (process / "environ").write_text(f"BOT_TOKEN=1:x\0DB_PATH={root}/var/lib/dashboard/real/live.db\0", encoding="utf-8")
    (root / "opt/dashboard").mkdir()
    (root / "opt/dashboard/old_code").touch()
    new = root / "opt/dashboard-new"
    new.mkdir()
    for name in ("app", "alerts", "tools", "deploy"):
        if (ROOT / name).exists():
            (new / name).symlink_to(ROOT / name)
    (new / "venv/bin").mkdir(parents=True)
    # The throwaway server has no network port: the address of create_db.sh is turned into its socket. Others stay as they are.
    server.script(new / "venv/bin/python", f'''
if [[ "${{DATABASE_URL:-}}" =~ ^postgresql://dashboard:[0-9a-f]{{48}}@127.0.0.1:[0-9]+/(.*)$ ]]; then
  export DATABASE_URL="postgresql:///${{BASH_REMATCH[1]}}?host={server.address["host"]}&user=dashboard"
fi
exec "{sys.executable}" "$@"''')
    (root / "etc/dashboard/backend.env").write_text("BOT_TOKEN=1:x\n", encoding="utf-8")
    (root / "etc/dashboard/bot.env").write_text("DB_PATH=/x", encoding="utf-8")
    assert server.run("create_db.sh").returncode == 0
    health = HTTPServer(("127.0.0.1", 0), Health)
    threading.Thread(target=health.serve_forever, daemon=True).start()
    read = Path.read_text
    monkeypatch.setattr(Path, "read_text", lambda self, *a, **k: read(self, *a, **k).replace(
        "http://127.0.0.1:8000", f"http://127.0.0.1:{health.server_port}"))
    yield server
    health.shutdown()
    health.server_close()


def active(server: Server) -> set[str]:  # noqa: F811
    return {p.name for p in (server.root / "active").iterdir()} - {FOREIGN}


def step(server: Server, *args: str) -> str:  # noqa: F811
    done = server.run("move_sqlite.sh", *args)
    assert done.returncode == 0, done.stdout + done.stderr
    return done.stdout


def test_the_real_database_moves_and_the_way_back_is_free(moved: Server) -> None:
    root = moved.root
    said = step(moved, "check")
    assert "old_code" in said and "dashboard-new: app" not in said  # a file the new code does not have
    assert "real/live.db" in said and "sqlite=777.5 postgres=777.5" in said  # not the stale file in the usual place
    assert active(moved) == ACTIVE and moved.sql("SELECT to_regclass('metric_values')", "dashboard") == [(None,)]  # untouched
    live = (root / "var/lib/dashboard/real/live.db").read_bytes()
    said = step(moved, "switch")
    assert said.count("all tables match") == 2 and active(moved) == {"dashboard.service"}  # only the backend works
    assert moved.sql("SELECT value FROM metric_values", "dashboard") == [(777.5,)]
    assert "port=" in (root / "etc/dashboard/bot.env").read_text(encoding="utf-8")
    assert (root / "etc/systemd/system/dashboard.service").read_text(encoding="utf-8") != old_unit(moved)
    assert (root / "active" / FOREIGN).exists()
    assert (root / "var/lib/dashboard/real/live.db").read_bytes() == live
    moved.sql("UPDATE allowed_users SET revoked_at='2026-03-05 00:00:00' WHERE tg_id=2;"
              "INSERT INTO allowed_users(tg_id, revoked_at) VALUES (3, '2026-03-05 00:00:00')", "dashboard")
    db = sqlite3.connect(root / "var/lib/dashboard/real/live.db")
    db.executescript("INSERT INTO web_sessions VALUES (1)")
    db.close()
    step(moved, "back")  # nothing new has arrived: no questions
    assert active(moved) == ACTIVE and (root / "opt/dashboard/old_code").exists() and (root / "opt/dashboard-new/app").exists()
    assert (root / "etc/systemd/system/dashboard.service").read_text(encoding="utf-8") == old_unit(moved)
    assert "previous attempt" in moved.run("move_sqlite.sh", "check").stderr  # only such a database may be dropped
    db = sqlite3.connect(root / "var/lib/dashboard/real/live.db")
    assert db.execute("SELECT tg_id FROM allowed_users WHERE revoked_at IS NULL").fetchall() == [(1,)]  # stay revoked
    assert db.execute("SELECT count(*) FROM web_sessions").fetchone() == (0,)
    db.close()


@pytest.mark.parametrize("opened", [True, False])
def test_the_way_back_after_new_data_needs_a_decision(moved: Server, opened: bool) -> None:
    for command in ("check", "switch", *(["open"] if opened else [])):
        step(moved, command)
    if opened:
        assert active(moved) == ACTIVE  # everything that worked before works again, nothing else
    else:  # a collector got through before «open», e.g. after a reboot
        moved.sql("INSERT INTO ingest_log(key_name, source, rows) VALUES ('collector', 'crm', 1)", "dashboard")
    refused = moved.run("move_sqlite.sh", "back")
    assert refused.returncode != 0 and "does not have it" in refused.stderr
    assert (moved.root / "opt/dashboard-sqlite").exists() and "dashboard.service" in active(moved)  # nothing stopped
    step(moved, "back", "--lose-new-data")
    assert active(moved) == ACTIVE


def test_a_failed_move_leaves_everything_to_return(moved: Server) -> None:
    step(moved, "check")
    db = sqlite3.connect(moved.root / "var/lib/dashboard/real/live.db")
    db.executescript("CREATE TABLE mine (x INTEGER); INSERT INTO mine VALUES (1)")  # appeared after the rehearsal
    db.close()
    failed = moved.run("move_sqlite.sh", "switch")
    assert failed.returncode != 0 and "mine: 1 rows" in failed.stderr and "back" in failed.stderr and active(moved) == set()
    step(moved, "back")
    assert active(moved) == ACTIVE and (moved.root / "opt/dashboard/old_code").exists()


@pytest.mark.parametrize("code", [1, 0])  # 0: systemd has started it, but the program died at once
def test_open_and_back_survive_a_unit_that_does_not_start(moved: Server, code: int) -> None:
    step(moved, "check")
    step(moved, "switch")
    fake = moved.root / "bin/systemctl"
    works = fake.read_text(encoding="utf-8")
    fake.write_text(works.replace("  start) ", f'  start) case "$last" in dashboard-bot*) exit {code} ;; esac; '), encoding="utf-8")
    failed = moved.run("move_sqlite.sh", "open")
    assert failed.returncode != 0 and "did not start: dashboard-bot.service" in failed.stderr
    assert active(moved) == ACTIVE - {"dashboard-bot.service"}  # the others work
    assert "is not needed" in moved.run("move_sqlite.sh", "back", "--without-revokes").stderr  # PostgreSQL answers
    fake.write_text(works, encoding="utf-8")
    step(moved, "open")
    assert active(moved) == ACTIVE


def test_without_postgres_the_way_back_names_the_risk(moved: Server) -> None:
    step(moved, "check")
    step(moved, "switch")
    moved.script(moved.root / "bin/psql", "exit 2")
    assert "who was revoked" in moved.run("move_sqlite.sh", "back").stderr and active(moved) == {"dashboard.service"}
    step(moved, "back", "--without-revokes")
    assert active(moved) == ACTIVE


def test_check_needs_the_running_old_version(moved: Server) -> None:
    template = moved.root / "etc/systemd/system/ads@.service"
    template.write_text(old_unit(moved), encoding="utf-8")
    assert "template unit" in moved.run("move_sqlite.sh", "check").stderr
    template.unlink()
    (moved.root / "proc/77/environ").write_text("DATABASE_URL=x\0", encoding="utf-8")
    assert "no DB_PATH" in moved.run("move_sqlite.sh", "check").stderr
    (moved.root / "active/dashboard.service").unlink()
    assert "must be running" in moved.run("move_sqlite.sh", "check").stderr


def refused(server: Server, command: str, reason: str) -> str:  # noqa: F811
    """The command stops with this reason and nothing at all has changed: services, code, units, PostgreSQL."""
    done = server.run("move_sqlite.sh", command)
    assert done.returncode != 0 and reason in done.stderr, done.stdout + done.stderr
    assert active(server) == ACTIVE and (server.root / "opt/dashboard/old_code").exists()
    assert not list((server.root / "etc/systemd/system").glob("*.d"))
    assert "dropdb" not in done.stderr and "Новая попытка" not in done.stderr
    return done.stdout + done.stderr


@pytest.mark.parametrize("command", ["check", "switch"])
def test_only_the_empty_database_of_create_db_is_a_target(moved: Server, command: str) -> None:
    if command == "switch":
        step(moved, "check")
    env_file = moved.root / "etc/dashboard/backend.env"
    good = env_file.read_text(encoding="utf-8")
    moved.sql("CREATE DATABASE dashboard_theirs OWNER dashboard")
    for bad in (good.replace("/dashboard\n", "/dashboard_theirs\n"), good.replace("@127.0.0.1:", "@db.example.com:"),
                good + "  DATABASE_URL=postgresql://dashboard:0@127.0.0.1:5432/dashboard_theirs\n"):
        env_file.write_text(bad, encoding="utf-8")
        refused(moved, command, "DATABASE_URL")
    env_file.write_text(good, encoding="utf-8")
    (moved.root / "etc/dashboard/bot.env").write_text("DB_PATH=/x\nDATABASE_URL=postgresql:///dashboard_theirs\n", encoding="utf-8")
    refused(moved, command, "bot.env leads to another database")
    (moved.root / "etc/dashboard/bot.env").write_text("DB_PATH=/x\n", encoding="utf-8")
    moved.sql("CREATE TABLE theirs (x int)", "dashboard")
    refused(moved, command, "Do not delete it")
    moved.sql("DROP TABLE theirs", "dashboard")
    moved.sql("COMMENT ON DATABASE dashboard IS NULL")  # empty, but not made by create_db.sh
    refused(moved, command, "Do not delete it")


def test_a_broken_address_is_never_printed(moved: Server) -> None:
    env_file = moved.root / "etc/dashboard/backend.env"
    env_file.write_text("DATABASE_URL=postgresql://dashboard:VERY%SECRET@127.0.0.1:5432/dashboard\n", encoding="utf-8")
    assert "SECRET" not in refused(moved, "check", "is not the address")
    moved.script(moved.root / "opt/dashboard-new/venv/bin/python", 'echo "driver: $DATABASE_URL" >&2; exit 1')
    env_file.write_text("DATABASE_URL=postgresql://dashboard:SECRET@127.0.0.1:5432/dashboard\n", encoding="utf-8")
    assert "SECRET" not in refused(moved, "check", "does not log in")


def test_switch_refuses_what_check_has_not_seen(moved: Server) -> None:
    root = moved.root
    step(moved, "check")
    process = root / "proc/77/environ"
    seen = process.read_text(encoding="utf-8")
    process.write_text(seen.replace("real/live.db", "dashboard.db"), encoding="utf-8")  # restarted with another DB_PATH
    refused(moved, "switch", "the rehearsal was with")
    process.write_text(seen, encoding="utf-8")
    unit = root / "etc/systemd/system/ads.service"
    text = unit.read_text(encoding="utf-8")
    unit.unlink()
    refused(moved, "switch", "not the ones")
    unit.write_text(text, encoding="utf-8")
    moved.script(root / "bin/cp", "exit 1")
    refused(moved, "switch", "could not be copied")
    (root / "bin/cp").unlink()
    (root / "etc/cron.d").mkdir()
    (root / "etc/cron.d/push").write_text(f"5 * * * * x {root}/opt/dashboard/venv/bin/python push.py\n", encoding="utf-8")
    refused(moved, "switch", "cron still uses")
    (root / "etc/cron.d/push").write_text(f"# 5 * * * * x {root}/opt/dashboard/venv/bin/python push.py\n", encoding="utf-8")
    step(moved, "switch")


def test_nothing_starts_by_itself_before_open(moved: Server) -> None:
    step(moved, "check")
    step(moved, "switch")
    for unit in ACTIVE:  # a reboot: systemd starts everything that is enabled
        subprocess.run([str(moved.root / "bin/systemctl"), "start", unit], env=moved.env, check=True)
    assert active(moved) == {"dashboard.service"}
    step(moved, "open")
    assert active(moved) == ACTIVE and not list((moved.root / "etc/systemd/system").glob("*.d"))


@pytest.mark.parametrize("change", [
    "INSERT INTO allowed_users(tg_id) VALUES (3)", "DELETE FROM allowed_users WHERE tg_id = 2",
    "UPDATE metric_values SET value = 5", "INSERT INTO ingest_keys(name, key_hash) VALUES ('new', 'h2')"])
def test_back_notices_every_change(moved: Server, change: str) -> None:
    step(moved, "check")
    step(moved, "switch")
    moved.sql(change, "dashboard")
    asked = moved.run("move_sqlite.sh", "back")
    assert asked.returncode != 0 and "does not have it" in asked.stderr and active(moved) == {"dashboard.service"}


def test_back_notices_a_change_that_comes_while_it_stops(moved: Server) -> None:
    step(moved, "check")
    step(moved, "switch")
    fake = moved.root / "bin/systemctl"
    works = fake.read_text(encoding="utf-8")
    fake.write_text(works.replace("  stop) ", '  stop) PGUSER=postgres psql -d dashboard -c "UPDATE metric_values SET value = value + 1" >&2; '),
                    encoding="utf-8")
    asked = moved.run("move_sqlite.sh", "back")
    assert asked.returncode != 0 and "does not have it" in asked.stderr and active(moved) == {"dashboard.service"}
    fake.write_text(works, encoding="utf-8")
    step(moved, "back", "--lose-new-data")
    assert active(moved) == ACTIVE and not list((moved.root / "etc/systemd/system").glob("*.d"))


def test_back_after_the_loss_of_the_database_names_the_risk(moved: Server) -> None:
    for command in ("check", "switch", "open"):
        step(moved, command)
    moved.sql("DROP SCHEMA public CASCADE; CREATE SCHEMA public AUTHORIZATION dashboard", "dashboard")
    lost = moved.run("move_sqlite.sh", "back")  # PostgreSQL answers, but nobody knows any more who was revoked since the move
    assert lost.returncode != 0 and "who was revoked" in lost.stderr and active(moved) == ACTIVE


def test_back_after_a_break_between_the_two_renames(moved: Server) -> None:
    step(moved, "check")
    moved.script(moved.root / "bin/mv", 'case "$1" in */opt/dashboard-new) exit 1 ;; esac; exec /bin/mv "$@"')
    assert moved.run("move_sqlite.sh", "switch").returncode != 0 and not (moved.root / "opt/dashboard").exists()
    (moved.root / "bin/mv").unlink()
    step(moved, "back")
    assert active(moved) == ACTIVE and (moved.root / "opt/dashboard/old_code").exists() and (moved.root / "opt/dashboard-new/app").exists()


def test_a_venv_built_for_another_path_is_refused(moved: Server) -> None:
    new = moved.root / "opt/dashboard-new"
    (new / "venv/bin/push").write_text(f"#!{new}/venv/bin/python\n", encoding="utf-8")  # pip writes such commands
    refused(moved, "check", "its commands would break")
```

`tools/sqlite_to_postgres.py`:

```python
"""Copy the database of an old dashboard (one SQLite file) into PostgreSQL, then compare both sides.

Run from the project folder with the target address in the environment:
    DATABASE_URL=postgresql://... python tools/sqlite_to_postgres.py <snapshot.db>
Give it a finished snapshot, not the working file: deploy/move_sqlite.sh makes one. The file is opened read-only.
Everything happens in one transaction: either every table matches and the copy is kept, or nothing is written.
The first successful run leaves a mark in the table sqlite_import. A repeated run sees the mark, writes nothing and only
compares. Rows that did not come from this file are never touched: the script refuses.
Exit code: 0 = every table matches, 1 = refused, nothing was written, 2 = wrong arguments.
"""

from __future__ import annotations

import hashlib
import logging
import math
import os
import sqlite3
import sys
from collections import Counter
from dataclasses import dataclass, field
from decimal import Decimal
from pathlib import Path
from typing import Any

import psycopg
from psycopg import sql
from psycopg.rows import tuple_row

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from app.db import UTC_NOW, Conn, connect, migrate  # noqa: E402

logger = logging.getLogger("sqlite_to_postgres")

SUMS = {"metric_values": "value", "ingest_log": "rows", "events": "amount", "alert_spend": "cost_usd"}
# PostgreSQL may know more here (new metrics in the code, people from ALLOWED_TG_IDS): extra rows are fine.
MERGE = {
    "metric_defs": sql.SQL("ON CONFLICT DO NOTHING"),
    # A revoke made on either side wins: this script never gives access back.
    "allowed_users": sql.SQL(
        "ON CONFLICT(tg_id) DO UPDATE SET added_at = LEAST(allowed_users.added_at, excluded.added_at), "
        "name = CASE WHEN allowed_users.name = '' THEN excluded.name ELSE allowed_users.name END, "
        "revoked_at = COALESCE(allowed_users.revoked_at, excluded.revoked_at)"),
}
BAD_TEXT = object()  # stands for a text value that PostgreSQL cannot store: a NUL character or broken UTF-8


@dataclass
class Source:
    """One SQLite table, read into memory. ``last_id`` is its AUTOINCREMENT counter (0 without one)."""

    columns: list[str]
    rows: list[tuple[Any, ...]]
    last_id: int = 0


@dataclass
class Report:
    """Printed lines (one per table) and the reasons why the copy cannot be kept."""

    lines: list[str] = field(default_factory=list)
    problems: list[str] = field(default_factory=list)


class CopyRefused(RuntimeError):
    """The copy cannot be kept; the transaction is rolled back. ``args[0]`` is the report."""


def refuse(problem: str) -> CopyRefused:
    """A refusal with a single reason."""
    return CopyRefused(Report(problems=[problem]))


def to_text(raw: bytes) -> object:
    """Text of the SQLite file, or BAD_TEXT."""
    try:
        text = raw.decode("utf-8")
    except UnicodeDecodeError:
        return BAD_TEXT
    return BAD_TEXT if "\x00" in text else text


def read_sqlite(path: Path) -> dict[str, Source]:
    """All tables of the SQLite file, through a read-only connection.

    Raises:
        CopyRefused: the file is damaged or holds text that PostgreSQL cannot store.
    """
    src = sqlite3.connect(path.resolve().as_uri() + "?mode=ro", uri=True)
    src.text_factory = to_text
    try:
        src.execute("BEGIN")
        if src.execute("PRAGMA integrity_check").fetchall() != [("ok",)]:
            raise refuse("the SQLite file is damaged (PRAGMA integrity_check)")
        names = sorted(r[0] for r in src.execute("SELECT name FROM sqlite_master WHERE type = 'table'"))
        counters = dict(src.execute("SELECT name, seq FROM sqlite_sequence")) if "sqlite_sequence" in names else {}
        out: dict[str, Source] = {}
        report = Report()
        for name in (n for n in names if not n.startswith("sqlite_")):
            quoted = '"' + name.replace('"', '""') + '"'
            columns = [r[1] for r in src.execute(f"PRAGMA table_info({quoted})")]
            out[name] = Source(columns, src.execute(f"SELECT * FROM {quoted}").fetchall(), counters.get(name) or 0)
            for i, column in enumerate(columns):
                if bad := sum(r[i] is BAD_TEXT for r in out[name].rows):
                    report.problems.append(f"{name}.{column}: {bad} values with a NUL character or broken UTF-8, PostgreSQL "
                                           "cannot store them. Clean them in the old dashboard first")
        if report.problems:
            raise CopyRefused(report)
        return out
    finally:
        src.close()


def fingerprint(source: dict[str, Source]) -> str:
    """One hash of everything that was read: tells a repeated run from a move of another file."""
    digest = hashlib.sha256()
    for name, src in source.items():
        digest.update(repr((name, src.columns, src.last_id)).encode())
        for row in sorted(map(repr, src.rows)):
            digest.update(row.encode())
    return digest.hexdigest()


def create_tables(conn: Conn) -> None:
    """Tables of the skeleton and of the installed extensions, made by the project's own code, and the mark."""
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
    conn.execute(f"CREATE TABLE sqlite_import (fingerprint TEXT NOT NULL, at TEXT NOT NULL DEFAULT ({UTC_NOW}))")


def target_columns(conn: Conn, table: str) -> set[str]:
    """Column names of a PostgreSQL table, empty when there is no such table."""
    return {r["column_name"] for r in conn.execute(
        "SELECT column_name FROM information_schema.columns WHERE table_schema = current_schema() AND table_name = %s", (table,))}


def check_target(conn: Conn, source: dict[str, Source], report: Report) -> None:
    """Every table and column must exist in PostgreSQL, and the tables must still be empty."""
    for table, src in source.items():
        target = target_columns(conn, table)
        if not target:
            if src.rows:
                report.problems.append(f"{table}: {len(src.rows)} rows, but no such table in PostgreSQL. Create it there first")
        elif missing := [c for c in src.columns if c not in target]:
            report.problems.append(f"{table}: PostgreSQL has no column {', '.join(missing)}. Add it there first")
        elif table not in MERGE and conn.execute(sql.SQL("SELECT 1 FROM {} LIMIT 1").format(sql.Identifier(table))).fetchone():
            report.problems.append(f"{table}: PostgreSQL already holds rows that did not come from this file")


def insert_all(conn: Conn, source: dict[str, Source]) -> None:
    """Insert every table. Foreign keys are checked once, after the last table: the order of the tables does not matter."""
    keys = conn.execute(
        "SELECT conrelid::regclass::text AS tbl, conname, condeferrable, condeferred FROM pg_constraint "
        "WHERE contype = 'f' AND connamespace = current_schema()::regnamespace").fetchall()
    alter = sql.SQL("ALTER TABLE {} ALTER CONSTRAINT {} {}")
    for k in keys:
        conn.execute(alter.format(sql.SQL(k["tbl"]), sql.Identifier(k["conname"]), sql.SQL("DEFERRABLE INITIALLY DEFERRED")))
    for table, src in source.items():
        if not src.rows:
            continue
        query = sql.SQL("INSERT INTO {} ({}) VALUES ({}) {}").format(
            sql.Identifier(table), sql.SQL(", ").join(map(sql.Identifier, src.columns)),
            sql.SQL(", ").join([sql.Placeholder()] * len(src.columns)), MERGE.get(table, sql.SQL("")))
        try:
            with conn.cursor() as cur:
                cur.executemany(query, src.rows)
        except psycopg.Error as exc:
            raise refuse(f"{table}: PostgreSQL did not accept the rows ({describe(exc)})") from None
    conn.execute("SET CONSTRAINTS ALL IMMEDIATE")
    for k in keys:  # as they were
        mode = "NOT DEFERRABLE" if not k["condeferrable"] else f"DEFERRABLE INITIALLY {'DEFERRED' if k['condeferred'] else 'IMMEDIATE'}"
        conn.execute(alter.format(sql.SQL(k["tbl"]), sql.Identifier(k["conname"]), sql.SQL(mode)))


def move_id_counters(conn: Conn, source: dict[str, Source]) -> None:
    """The next generated id must be above every id ever used on either side. A counter never goes back; ALTER SEQUENCE,
    unlike setval(), is undone together with the transaction."""
    for table, src in source.items():
        for r in conn.execute(
                "SELECT column_name, pg_get_serial_sequence(quote_ident(table_name), column_name) AS seq "
                "FROM information_schema.columns WHERE table_schema = current_schema() AND table_name = %s "
                "AND (is_identity = 'YES' OR column_default LIKE 'nextval(%%')", (table,)).fetchall():
            if r["seq"] is None:
                continue
            seq = sql.SQL(r["seq"])
            now = conn.execute(sql.SQL("SELECT last_value + is_called::int AS next FROM {}").format(seq)).fetchone()["next"]
            top = conn.execute(sql.SQL("SELECT COALESCE(MAX({}), 0) AS top FROM {}").format(
                sql.Identifier(r["column_name"]), sql.Identifier(table))).fetchone()["top"]
            if (following := max(top, src.last_id) + 1) > now:
                conn.execute(sql.SQL("ALTER SEQUENCE {} RESTART WITH {}").format(seq, sql.Literal(following)))


def total(table: str, columns: list[str], rows: list[tuple[Any, ...]]) -> float | None:
    """The control sum of a table's number column (exact, independent of the row order), None when it has none."""
    if table not in SUMS or SUMS[table] not in columns:
        return None
    i = columns.index(SUMS[table])
    return math.fsum(r[i] for r in rows if r[i] is not None)


def compare(conn: Conn, table: str, src: Source, report: Report) -> None:
    """Compare the rows themselves, not only their number."""
    if not target_columns(conn, table):
        report.lines.append(f"{table:17} empty, no such table in PostgreSQL, skipped")
        return
    names = sql.SQL(", ").join(map(sql.Identifier, src.columns))
    with conn.cursor(row_factory=tuple_row) as cur:
        copied = [tuple(float(v) if isinstance(v, Decimal) else v for v in r)
                  for r in cur.execute(sql.SQL("SELECT {} FROM {}").format(names, sql.Identifier(table)))]
    if table in MERGE:  # compare the keys; for people also that every revoke is still there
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
        report.problems.append(f"{table}: the rows in PostgreSQL are not the rows of the SQLite file")


def copy(sqlite_path: Path, url: str) -> Report:
    """Move everything in one transaction, or, when this file has been moved already, only compare.

    Raises:
        CopyRefused: something does not match; nothing was written. ``args[0]`` is the report.
    """
    source = read_sqlite(sqlite_path)
    mark = fingerprint(source)
    report = Report()
    conn = connect(url)
    try:
        with conn.transaction():
            conn.execute("SELECT pg_advisory_xact_lock(7203393)")  # two runs at once: the second one waits, then compares
            if target_columns(conn, "sqlite_import"):
                if conn.execute("SELECT 1 FROM sqlite_import WHERE fingerprint = %s", (mark,)).fetchone() is None:
                    raise refuse("another SQLite file was moved into this database before")
            else:
                create_tables(conn)
                check_target(conn, source, report)
                if report.problems:
                    raise CopyRefused(report)
                insert_all(conn, source)
                move_id_counters(conn, source)
                conn.execute("INSERT INTO sqlite_import(fingerprint) VALUES (%s)", (mark,))
            for table, src in source.items():
                compare(conn, table, src, report)
            if report.problems:
                raise CopyRefused(report)
        return report
    finally:
        conn.close()


def describe(exc: sqlite3.Error | psycopg.Error) -> str:
    """An error without its message: the driver quotes row values there."""
    if isinstance(exc, psycopg.Error):
        parts = [type(exc).__name__, exc.sqlstate, exc.diag.table_name, exc.diag.column_name, exc.diag.constraint_name]
        return " ".join(p for p in parts if p)
    return f"{type(exc).__name__} {getattr(exc, 'sqlite_errorname', '')}".strip()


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
        report = Report(problems=[describe(exc)])
    print("\n".join(report.lines))
    if report.problems:
        for problem in report.problems:
            logger.error(problem)
        logger.error("refused, nothing was written to PostgreSQL")
        return 1
    print("all tables match")
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

`tests/test_sqlite_to_postgres.py`:

```python
"""The one-time SQLite -> PostgreSQL copy: every row arrives, a repeat only compares, newer numbers are never touched."""

from __future__ import annotations

import hashlib
import sqlite3
from pathlib import Path

import pytest

from app import auth
from app.db import connect, migrate
from tools import sqlite_to_postgres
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


def add_to(path: Path, script: str) -> None:
    db = sqlite3.connect(path)
    db.executescript(script)
    db.close()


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


def test_repeat_never_writes(old: Path, pg_url: str) -> None:
    copy(old, pg_url)
    conn = connect(pg_url)
    migrate(conn, [BIG_ID, 333])  # the new dashboard was started: the code's titles and a new person
    conn.execute("UPDATE allowed_users SET revoked_at='2026-03-05 00:00:00' WHERE tg_id=%s", (BIG_ID,))
    copy(old, pg_url)
    assert not auth.is_allowed(conn, BIG_ID) and auth.is_allowed(conn, 333)  # access is never given back
    conn.execute("DELETE FROM metric_values WHERE day='2026-03-01'")
    with pytest.raises(CopyRefused) as refused:
        copy(old, pg_url)
    assert "metric_values" in refused.value.args[0].problems[0]
    assert conn.execute("SELECT COUNT(*) AS n FROM metric_values WHERE day='2026-03-01'").fetchone() == {"n": 0}  # not put back
    add_to(old, "INSERT INTO metric_values(key, day, value, source) VALUES ('sales.revenue', '2026-03-03', 5, 'crm')")
    with pytest.raises(CopyRefused, match="another SQLite file"):
        copy(old, pg_url)
    conn.close()


def test_first_copy_refuses_a_database_with_numbers(old: Path, pg_url: str) -> None:
    conn = connect(pg_url)
    migrate(conn, [])
    conn.execute("INSERT INTO metric_values(key, day, value, source) VALUES ('sales.revenue', '2026-04-01', 1, 'crm')")
    with pytest.raises(CopyRefused, match="already holds rows"):
        copy(old, pg_url)
    assert conn.execute("SELECT COUNT(*) AS n FROM metric_values").fetchone() == {"n": 1}
    conn.close()


def test_copy_refuses_an_unknown_table_with_rows(old: Path, pg_url: str) -> None:
    add_to(old, "CREATE TABLE my_notes (id INTEGER PRIMARY KEY, note TEXT); INSERT INTO my_notes(note) VALUES ('важно')")
    conn = connect(pg_url)
    with pytest.raises(CopyRefused):
        copy(old, pg_url)
    assert conn.execute("SELECT to_regclass('metric_values') AS t").fetchone() == {"t": None}  # nothing at all was written
    conn.execute("CREATE TABLE my_notes (id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY, note TEXT)")
    assert any(line.startswith("my_notes") and " ok" in line for line in copy(old, pg_url).lines)
    conn.close()


def test_own_tables_with_foreign_keys_and_without_a_unique_key(old: Path, pg_url: str) -> None:
    add_to(old, """
        CREATE TABLE z_parents (id INTEGER PRIMARY KEY, boss INTEGER REFERENCES z_parents(id));
        CREATE TABLE a_children (parent INTEGER REFERENCES z_parents(id), note TEXT);
        INSERT INTO z_parents VALUES (1, 2), (2, NULL);
        INSERT INTO a_children VALUES (1, 'дважды'), (1, 'дважды'), (2, NULL)""")
    conn = connect(pg_url)
    conn.execute("CREATE TABLE z_parents (id BIGINT PRIMARY KEY, boss BIGINT REFERENCES z_parents(id));"
                 "CREATE TABLE a_children (parent BIGINT REFERENCES z_parents(id), note TEXT)")
    first = copy(old, pg_url)  # «a_children» sorts before its parent, a parent row refers to a later one
    assert copy(old, pg_url).lines == first.lines  # no unique key: a second import would have doubled the rows
    assert conn.execute("SELECT COUNT(*) AS n FROM a_children").fetchone() == {"n": 3}
    kinds = conn.execute("SELECT DISTINCT condeferrable AS d FROM pg_constraint WHERE contype='f' "
                         "AND connamespace=current_schema()::regnamespace").fetchall()
    assert kinds == [{"d": False}]  # the constraints are as strict as before
    conn.close()


def test_a_row_without_its_parent_is_refused(old: Path, pg_url: str) -> None:
    add_to(old, "INSERT INTO metric_values(key, day, value, source) VALUES ('no.such', '2026-03-01', 1, 'crm')")
    with pytest.raises(sqlite_to_postgres.psycopg.errors.ForeignKeyViolation):
        copy(old, pg_url)
    conn = connect(pg_url)
    assert conn.execute("SELECT to_regclass('metric_values') AS t").fetchone() == {"t": None}
    conn.close()


COUNTED = """
CREATE TABLE counted (id INTEGER PRIMARY KEY AUTOINCREMENT, note TEXT);
INSERT INTO counted VALUES (700, 'удалена'); DELETE FROM counted; INSERT INTO counted VALUES (5, 'осталась');
CREATE TABLE zero (id INTEGER PRIMARY KEY, note TEXT); INSERT INTO zero VALUES (0, 'ноль');
CREATE TABLE ahead (id INTEGER PRIMARY KEY, note TEXT); INSERT INTO ahead VALUES (3, 'три')
"""


@pytest.fixture()
def counted(old: Path, pg_url: str) -> Path:
    """Own tables whose id counters are easy to spoil: a deleted last row, the id 0, a counter that is already ahead."""
    add_to(old, COUNTED)
    conn = connect(pg_url)
    for name in ("counted", "zero", "ahead"):
        conn.execute(f"CREATE TABLE {name} (id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY, note TEXT)")
    conn.execute("ALTER TABLE ahead ALTER COLUMN id RESTART WITH 50")
    conn.close()
    return old


def test_id_counters_never_go_back(counted: Path, pg_url: str) -> None:
    copy(counted, pg_url)
    conn = connect(pg_url)
    fresh = [conn.execute(f"INSERT INTO {name}(note) VALUES ('x') RETURNING id").fetchone()["id"] for name in ("counted", "zero", "ahead")]
    assert fresh == [701, 1, 50]
    conn.close()


def test_a_refused_copy_leaves_the_id_counters_alone(counted: Path, pg_url: str, monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setattr(sqlite_to_postgres, "compare", lambda conn, table, src, report: report.problems.append("broken"))
    with pytest.raises(CopyRefused):
        copy(counted, pg_url)
    conn = connect(pg_url)
    assert conn.execute("SELECT last_value, is_called FROM counted_id_seq").fetchone() == {"last_value": 1, "is_called": False}
    conn.close()


def test_text_that_postgres_cannot_hold_is_named_and_never_printed(
        old: Path, pg_url: str, monkeypatch: pytest.MonkeyPatch, capsys: pytest.CaptureFixture[str],
        caplog: pytest.LogCaptureFixture) -> None:
    add_to(old, "UPDATE metric_values SET dim = 'СЕКРЕТ' || char(0) WHERE dim = 'сайт'")
    monkeypatch.setenv("DATABASE_URL", pg_url)
    assert sqlite_to_postgres.main([str(old)]) == 1
    assert "metric_values.dim: 1 values" in caplog.text
    add_to(old, "UPDATE metric_values SET dim = 'СЕКРЕТ' WHERE dim LIKE 'СЕКРЕТ%'; UPDATE metric_defs SET unit = 'СЕКРЕТ'")
    assert sqlite_to_postgres.main([str(old)]) == 1  # the CHECK of PostgreSQL refuses; the driver would quote the row
    assert "metric_defs: PostgreSQL did not accept the rows (CheckViolation 23514" in caplog.text
    assert "СЕКРЕТ" not in caplog.text + capsys.readouterr().out


def test_a_damaged_file_is_refused(old: Path, pg_url: str, monkeypatch: pytest.MonkeyPatch, caplog: pytest.LogCaptureFixture) -> None:
    add_to(old, "PRAGMA journal_mode=DELETE; CREATE INDEX by_source ON metric_values(source); PRAGMA writable_schema=ON; "
                "UPDATE sqlite_master SET sql = 'CREATE INDEX by_source ON metric_values(day)' WHERE name = 'by_source'")
    monkeypatch.setenv("DATABASE_URL", pg_url)  # the file opens and reads, only integrity_check sees the broken index
    assert sqlite_to_postgres.main([str(old)]) == 1 and "damaged" in caplog.text
```

После переезда эти четыре файла можно удалить из проекта.

## 8. Когда нужен Supabase

Почти никогда. Supabase – это PostgreSQL и набор служб вокруг него: вход пользователей, файлы, API, окно с таблицами. Дашборду из этого нужна только база, а места набор занимает много: официальная инструкция просит минимум 4 ГБ памяти и 40 ГБ диска (рекомендует 8 ГБ и 80 ГБ; проверено 11.11.2026, https://supabase.com/docs/guides/self-hosting/docker).

Смысл есть в одном случае: Supabase на этом сервере уже работает для другого проекта, и второй сервер базы ставить не хочется. Тогда:
- дайте дашборду свою роль без прав суперпользователя и свою схему (`CREATE SCHEMA dashboard AUTHORIZATION dashboard; ALTER ROLE dashboard SET search_path = dashboard;`), а не пароль роли `postgres`;
- порт базы откройте только на `127.0.0.1` и подключайтесь прямо к базе, не через пулер в режиме «транзакция»;
- схему `dashboard` не добавляйте в `PGRST_DB_SCHEMAS`, иначе она откроется через REST API;
- `create_db.sh`, `restore_check.sh` и вход без пароля через сокет здесь не подойдут: `DATABASE_URL` впишите в `backend.env` и `alerts.env` сами, из `dashboard-backup.service` уберите строку `PGCLUSTER`, а для копии задайте `pg_dump` переменные `PGHOST`, `PGPORT`, `PGUSER`, `PGDATABASE`, `PGPASSWORD` в отдельном файле с правами 600 и параметр `--schema=dashboard`.

## 9. Если не работает

| Что видно | Причина и что делать |
|---|---|
| `missing settings: DATABASE_URL` | в `backend.env` нет адреса базы: запустите `create_db.sh` |
| `DATABASE_URL must start with postgresql://` или `is not a valid PostgreSQL address` | адрес набран с ошибкой. Верните его вид: `postgresql://dashboard:<пароль>@127.0.0.1:<порт>/dashboard`; если пароль потерян, впишите любой и запустите `create_db.sh --new-password`. Ответ `nothing proves` значит, что базу создавал не `create_db.sh`: спросите владельца |
| `connection refused` | PostgreSQL не запущен или порт другой: `pg_lsclusters`, `systemctl status postgresql@17-main` |
| `STOP: «dashboard» already exists` | имя занято, скрипт ничего не изменил: раздел 3 |
| `STOP: ... was not made by create_db.sh` или `is not the address that create_db.sh writes` | в `backend.env` стоит чужая или уже занятая база. Ничего не удаляйте, спросите владельца |
| до шага 9 `systemctl start` молчит, а служба не работает | так и задумано: до `open` запуск запрещён |
| `PostgreSQL already holds rows that did not come from this file` | в базе уже есть чужие данные, скрипт ничего не записал. Не удаляйте их, спросите владельца |
| `password authentication failed` | пароль в файле не тот, что у роли. Новый пароль – раздел 3 |
| `Peer authentication failed` | команда запущена не от пользователя `dashboard`: нужна `sudo -u dashboard ...` |
| `the connection is closed` | в своём коде осталось `with conn:`, нужно `with conn.transaction():` |
| `syntax error at or near "?"` или `the query has 0 placeholders` | в своём запросе остался `?`, нужен `%s` |
| `column reference "..." is ambiguous` | внутри `ON CONFLICT ... DO UPDATE` перед колонкой нужно имя таблицы |
| `too many clients already` | свой код открывает соединения и не закрывает их (`conn.close()`) |
| `could not change directory to "/root"` | безвредно: сделайте `cd /` перед `sudo -u postgres ...` |

## 10. Готово, когда

- [ ] Все тесты проходят на PostgreSQL, «skipped» нет.
- [ ] `sudo ss -ltnp | grep postgres` показывает только `127.0.0.1` и `[::1]`; с другого компьютера `nc -vz <адрес сервера> 5432` не соединяется. Если на сервере есть другой PostgreSQL, он не перезапускался и не менялся.
- [ ] Роль `dashboard` – не суперпользователь (`f|f|f`), база `dashboard` принадлежит ей.
- [ ] `DATABASE_URL` с паролем – только в `/etc/dashboard/backend.env`, права 600. `git grep postgresql://` в проекте находит только примеры без пароля.
- [ ] Повторный запуск приложения ничего не ломает.
- [ ] Сборщик отправил данные, сумма за 7 дней в `psql` совпала с экраном.
- [ ] Копия `pg_dump` снимается по таймеру и увозится с сервера в закрытую папку, `restore_check.sh` ответил `restore ok`. Копия файлов настроек лежит там, где владелец хранит пароли.
- [ ] Если был переезд: `all tables match` дважды, экраны совпали со снятыми до переезда.
- [ ] Владельцу сказано: где лежат копии, как посмотреть таблицы, как вернуться назад.

## 11. Готовые просьбы агенту

**Новый дашборд** – отдельной просьбы не нужно: PostgreSQL ставится по ходу сборки.

**Переезд с SQLite:**

> Обнови скилл telegram-dashboard-miniapp и переведи мой дашборд с SQLite на PostgreSQL по `references/postgres.md`, раздел 7, по шагам. Supabase не ставь. Сначала покажи план, зелёные тесты и вывод репетиции (`move_sqlite.sh check`), скажи, на сколько остановится дашборд, и дождись моего «да». Второе «да» спроси перед включением сборщиков, когда сравнишь экраны. Мои метрики, экраны и сборщики не меняй. После переноса покажи вывод сверки по таблицам. Если любой скрипт напечатал `STOP`, остановись и скажи мне. Старую базу не удаляй. Пароли в чат не выводи.

**Проверить копии:**

> Проверь резервную копию дашборда по `references/postgres.md`, раздел 5: запусти `restore_check.sh` и покажи результат. Скажи, где лежат копии и есть ли копия файлов настроек. Сами настройки в чат не выводи.

## 12. Что проверено, что нет

Проверено 30.12.2026 на двух чистых серверах Ubuntu 24.04, весь путь целиком, данные выдуманные:
- сервер, где уже работает чужой PostgreSQL 16 со своей базой `dashboard`: 34 шага. Установка его не перезапустила, переезд не изменил;
- сервер без другого PostgreSQL: 29 шагов;
- что входило: установка PostgreSQL 17, старая версия на SQLite, `create_db.sh`, `check`, `switch`, `open`, `back` до и после `open`, вторая попытка, 12 одинаковых ответов API до и после, прежний ключ сборщика, `/alerts` и сводка без отправки, копия и `restore_check.sh`, восстановление после потери базы, нет пароля в журналах, `17/main` после его потери, доставка через `git archive`, `venv` сразу под постоянным путём, запрет запуска служб до `open`, сорванная смена пароля. Все 113 тестов прошли и там.

Один шаг на обоих серверах сначала не прошёл: копия настроек останавливалась на битой ссылке среди служб системы. Команда исправлена и повторена там же: в копию вошли все службы дашборда и свой сборщик `ads`.

Настоящей перезагрузки сервера в проверке не было: службы до `open` пробовали запустить вручную.

Проверено запуском на настоящем PostgreSQL 17 (Mac, временный сервер):
- все тесты из `starter.md`, `web-login.md`, `alerts.md` и тесты переезда: пропущенных нет;
- серверные скрипты `create_db.sh`, `restore_check.sh`, `move_sqlite.sh` – в песочнице: база настоящая, а systemd, права root и системные папки подставные. Занятое имя роли или базы не меняется, незаконченная работа убирается, чужая база не удаляется;
- `create_db.sh` отдельно на сервере с парольным входом (SCRAM) и полным журналом: вход по паролю работает, пароля в журнале нет;
- переезд целиком: `check`, `switch`, `open`, `back`, в том числе после обрыва и после новых данных; база берётся у работающей службы, а не из стандартного места;
- отказы до остановки: чужая, занятая или удалённая база в `DATABASE_URL`, другой путь к SQLite, пропавшая служба, задание cron; пароль из испорченного адреса не печатается;
- сорванная смена пароля: старый пароль продолжает работать;
- перенос: связанные таблицы в любом порядке, таблица без уникального ключа, повторный запуск, счётчики id, повреждённый файл, недопустимый текст.

Сверено с официальной страницей: команды установки для Ubuntu (30.12.2026).

Не проверено:
- Debian и Ubuntu других версий;
- Adminer, `php` и SSH-туннель; копирование на другую машину;
- подключение к Supabase.
