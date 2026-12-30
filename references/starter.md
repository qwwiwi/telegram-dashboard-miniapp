# Каркас проекта: бот, мини-приложение, backend, сборщик

Это рабочий минимум. Все файлы согласованы между собой: цифры, имена таблиц и адреса API одни и те же. Каркас запускается и проходит свои тесты. Берите его целиком, потом меняйте под бизнес: прежде всего список метрик в `app/metrics.py` и источник в сборщике.

Файл длинный, потому что в нём весь код. Читайте только нужный раздел: список файлов ниже говорит, что где лежит.

Код: Python 3.12+, FastAPI (веб-фреймворк), PostgreSQL 17 (база данных), страница на чистом JavaScript с библиотекой Chart.js для графиков. Комментарии в коде на английском.

## 1. Файлы

```
dashboard/
  .env.example  .gitignore  requirements.txt  requirements-dev.txt
  app/
    settings.py     настройки из переменных окружения
    metrics.py      каталог метрик, отделы, формулы производных (одно место правды)
    db.py           схема PostgreSQL, подключение, синхронизация метрик и allowlist
    auth.py         проверка initData, токен сессии, ключи сборщиков, лимит попыток
    main.py         API: /api/login, /api/summary, /api/department/{name}, /api/sections, /ingest
    keys.py         команда для ключей сборщиков
  static/
    index.html      мини-приложение (карточки, график, разбивка)
    vendor/chart.umd.min.js   библиотека графиков, скачать один раз и закоммитить
  bot/bot.py        бот: кнопка «Открыть дашборд», кнопка меню
  collectors/push_example.py   пример сборщика (+ демо-данные)
  tools/with_pg.sh             временный PostgreSQL для тестов и демо-экрана: поднять, выполнить команду, удалить
  tools/dev_server.py          экран в обычном браузере с подставным пользователем
  tests/conftest.py  tests/test_dashboard.py  tests/test_bot.py  tests/test_deploy.py
  deploy/           create_db.sh (роль и база на сервере), restore_check.sh (проверка копии), Caddyfile,
                    systemd-службы и таймеры
```

## 2. Первый запуск на своём компьютере

Нужны Python 3.12+ и программы PostgreSQL 17. Как поставить PostgreSQL на Ubuntu и Debian – в `postgres.md`, раздел 2; на Mac: `brew install postgresql@17`. Настраивать и запускать его для этого шага не нужно: `tools/with_pg.sh` (раздел 8) сам поднимает отдельный временный сервер, выполняет одну команду и всё за собой удаляет. Другие базы на этом компьютере он не трогает.

```bash
python3 -m venv venv && venv/bin/pip install -r requirements-dev.txt
mkdir -p static/vendor
curl -L -o static/vendor/chart.umd.min.js https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js
bash tools/with_pg.sh venv/bin/python -m pytest              # all green before anything else, 0 skipped
bash tools/with_pg.sh venv/bin/python tools/dev_server.py    # then open http://127.0.0.1:8765/dev, stop with Ctrl+C
```

Запускайте от обычного пользователя, не от root: PostgreSQL от root не стартует. Если программы лежат в необычной папке, укажите её: `PG_BIN=/путь/к/bin bash tools/with_pg.sh ...`.

`tools/dev_server.py` заливает 90 дней демо-цифр через настоящий `/ingest` и открывает страницу с подставным Telegram-пользователем. Его нельзя выкладывать на сервер.
Предупреждение pytest про `httpx` в новых версиях Starlette безвредно.

## 3. Настройки (`.env.example`)

Копия называется `.env` и в git не попадает. Приложение читает обычные переменные окружения (сам `.env` оно не открывает): локально загрузите их командой `set -a; . ./.env; set +a`, на сервере их подставляет systemd из `/etc/dashboard/*.env` (см. деплой).

```bash
# Copy to .env (never commit .env). Real values only on the server.
BOT_TOKEN=<<from BotFather>>
# Comma-separated Telegram numeric ids that may open the dashboard
ALLOWED_TG_IDS=111111111
# Long random string: python -c "import secrets; print(secrets.token_urlsafe(32))"
SESSION_SECRET=<<random string, 32+ characters>>
# PostgreSQL address, required. On the server deploy/create_db.sh writes this line itself, with a generated password.
DATABASE_URL=postgresql://dashboard:<<generated password>>@127.0.0.1:5432/dashboard
# Business timezone: day boundaries of all daily numbers. Set once, never change.
BUSINESS_TZ=UTC
CURRENCY=₽
# Bot and collectors only
PUBLIC_URL=https://dashboard.example.com
INGEST_URL=http://127.0.0.1:8000
INGEST_KEY=<<from app.keys create>>
```

`.gitignore`:

```text
.env
*.env
*.dump
venv/
__pycache__/
.pytest_cache/
```

`requirements.txt`:

```text
fastapi
uvicorn[standard]
psycopg[binary]
```

`psycopg` версии 3 – нынешний драйвер PostgreSQL для Python; сборка `[binary]` ставится без компилятора.

`requirements-dev.txt`:

```text
-r requirements.txt
pytest
httpx
```

## 4. Backend

### `app/settings.py`

```python
"""Settings from environment variables. Values are never logged."""

from __future__ import annotations

import os
from collections.abc import Mapping
from dataclasses import dataclass, field
from zoneinfo import ZoneInfo


@dataclass(frozen=True)
class Settings:
    """Runtime settings of the dashboard backend."""

    bot_token: str
    session_secret: bytes
    allowed_tg_ids: frozenset[int]
    database_url: str = field(repr=False)  # postgresql://..., contains the password
    tz: ZoneInfo
    currency: str = "₽"
    init_data_max_age_s: int = 300  # login must follow the Mini App launch within 5 minutes
    session_ttl_s: int = 12 * 3600


def load_settings(env: Mapping[str, str] | None = None) -> Settings:
    """Build Settings from a mapping (default: the process environment).

    Raises:
        RuntimeError: a required variable is missing or malformed. The message names variables, never values.
    """
    env = os.environ if env is None else env
    required = ("BOT_TOKEN", "ALLOWED_TG_IDS", "SESSION_SECRET", "DATABASE_URL")
    missing = [n for n in required if not env.get(n, "").strip()]
    if missing:
        raise RuntimeError("missing settings: " + ", ".join(missing))
    try:
        ids = frozenset(int(x) for x in env["ALLOWED_TG_IDS"].split(",") if x.strip())
    except ValueError as exc:
        raise RuntimeError("ALLOWED_TG_IDS must be comma-separated integers") from exc
    if len(env["SESSION_SECRET"]) < 32:
        raise RuntimeError("SESSION_SECRET must be at least 32 characters")
    if not env["DATABASE_URL"].strip().startswith(("postgresql://", "postgres://")):
        raise RuntimeError("DATABASE_URL must start with postgresql://")
    return Settings(
        bot_token=env["BOT_TOKEN"].strip(),
        session_secret=env["SESSION_SECRET"].encode(),
        allowed_tg_ids=ids,
        database_url=env["DATABASE_URL"].strip(),
        tz=ZoneInfo(env.get("BUSINESS_TZ", "UTC")),
        currency=env.get("CURRENCY", "₽"),
    )
```

### `app/metrics.py`: каталог метрик

Сюда вносят всё, что показывает дашборд. Остальной код общий для любых метрик.

```python
"""The catalogue of metrics: the single place that says what the dashboard shows.

To add a number: add a Metric below (stored: a collector pushes it; derived: computed from totals on read).
"""

from __future__ import annotations

from collections.abc import Callable
from dataclasses import dataclass

DEPARTMENTS: dict[str, str] = {"marketing": "Маркетинг", "sales": "Продажи", "finance": "Финансы"}


@dataclass(frozen=True)
class Metric:
    """One number on the dashboard.

    kind: ``sum`` (add up the days of a period), ``balance`` (the last value of the period) or ``derived``
    (a ratio of other totals, computed on read, never stored).
    good: which direction is good news (``up``, ``down`` or None for neutral).
    """

    key: str
    department: str
    title: str
    unit: str  # count | money | percent
    kind: str  # sum | balance | derived
    good: str | None = "up"
    derive: Callable[[dict[str, float | None]], float | None] | None = None


def div(a: float | None, b: float | None, scale: float = 1.0) -> float | None:
    """a / b * scale; None when a number is missing or b is zero (an unknown stays unknown, never 0)."""
    return None if a is None or not b else a / b * scale


def sub(a: float | None, b: float | None) -> float | None:
    """a - b; None when either is missing."""
    return None if a is None or b is None else a - b


METRICS: list[Metric] = [
    Metric("marketing.visits", "marketing", "Трафик (визиты)", "count", "sum"),
    Metric("marketing.leads", "marketing", "Заявки", "count", "sum"),
    Metric("marketing.spend", "marketing", "Расходы на рекламу", "money", "sum", good=None),
    Metric("marketing.cost_per_lead", "marketing", "Стоимость заявки", "money", "derived", good="down",
           derive=lambda t: div(t.get("marketing.spend"), t.get("marketing.leads"))),
    Metric("sales.deals", "sales", "Сделки", "count", "sum"),
    Metric("sales.conversion", "sales", "Конверсия заявка → сделка", "percent", "derived",
           derive=lambda t: div(t.get("sales.deals"), t.get("marketing.leads"), 100)),
    Metric("sales.revenue", "sales", "Выручка", "money", "sum"),
    Metric("finance.income", "finance", "Доходы", "money", "sum"),
    Metric("finance.expenses", "finance", "Расходы", "money", "sum", good="down"),
    Metric("finance.profit", "finance", "Прибыль", "money", "derived",
           derive=lambda t: sub(t.get("finance.income"), t.get("finance.expenses"))),
    Metric("finance.cash_balance", "finance", "Остаток денег", "money", "balance"),
]
BY_KEY: dict[str, Metric] = {m.key: m for m in METRICS}
STORED: dict[str, Metric] = {m.key: m for m in METRICS if m.kind != "derived"}
# The «Сводка» screen: 4-6 numbers, in this order.
SUMMARY_KEYS = ["marketing.leads", "marketing.cost_per_lead", "sales.deals", "sales.revenue", "finance.profit",
                "finance.cash_balance"]
SUMMARY_CHART_KEY = "sales.revenue"
```

### `app/db.py`: схема

Те же таблицы описаны в `database.md`.

```python
"""PostgreSQL access: one short-lived connection per request. The address comes from DATABASE_URL.

Connections are in autocommit mode: a single statement is its own transaction, several statements that belong together
go inside ``with conn.transaction():``. Do NOT write ``with conn:``: in psycopg that closes the connection at the end.
"""

from __future__ import annotations

from collections.abc import Iterable
from typing import Any

import psycopg
from psycopg.rows import dict_row

from app.metrics import STORED

Conn = psycopg.Connection[dict[str, Any]]  # rows are dicts: row["key"]

# Days are text 'YYYY-MM-DD' and moments are text 'YYYY-MM-DD HH:MM:SS' in UTC: they compare and sort as they read.
UTC_NOW = "to_char(now() AT TIME ZONE 'UTC', 'YYYY-MM-DD HH24:MI:SS')"

SCHEMA = f"""
CREATE TABLE IF NOT EXISTS allowed_users (
  tg_id BIGINT PRIMARY KEY,
  name TEXT NOT NULL DEFAULT '',
  added_at TEXT NOT NULL DEFAULT ({UTC_NOW}),
  revoked_at TEXT
);
CREATE TABLE IF NOT EXISTS metric_defs (
  key TEXT PRIMARY KEY,
  department TEXT NOT NULL,
  title TEXT NOT NULL,
  unit TEXT NOT NULL CHECK (unit IN ('count', 'money', 'percent')),
  kind TEXT NOT NULL CHECK (kind IN ('sum', 'balance'))
);
CREATE TABLE IF NOT EXISTS metric_values (
  key TEXT NOT NULL REFERENCES metric_defs(key),
  day TEXT NOT NULL,
  dim TEXT NOT NULL DEFAULT '',
  value DOUBLE PRECISION NOT NULL,
  source TEXT NOT NULL,
  updated_at TEXT NOT NULL DEFAULT ({UTC_NOW}),
  PRIMARY KEY (key, day, dim)
);
CREATE INDEX IF NOT EXISTS metric_values_day ON metric_values(day);
CREATE TABLE IF NOT EXISTS ingest_keys (
  id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  name TEXT NOT NULL UNIQUE,
  key_hash TEXT NOT NULL UNIQUE,
  created_at TEXT NOT NULL DEFAULT ({UTC_NOW}),
  revoked_at TEXT,
  last_used_at TEXT
);
CREATE TABLE IF NOT EXISTS ingest_log (
  id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  at TEXT NOT NULL DEFAULT ({UTC_NOW}),
  key_name TEXT NOT NULL,
  source TEXT NOT NULL,
  rows INTEGER NOT NULL
);
"""


def connect(url: str) -> Conn:
    """Open one connection.

    Raises:
        RuntimeError: the address is malformed. The driver's own message may quote the password, so it is not shown.
    """
    try:
        return psycopg.connect(url, autocommit=True, row_factory=dict_row, connect_timeout=5)
    except psycopg.ProgrammingError:
        raise RuntimeError("DATABASE_URL is not a valid PostgreSQL address") from None


def migrate(conn: Conn, allowed_ids: Iterable[int]) -> None:
    """Create tables, sync metric_defs with app.metrics, add allowlist ids (a revoked id stays revoked)."""
    with conn.transaction():
        conn.execute("SELECT pg_advisory_xact_lock(7203391)")  # two processes starting at once do not collide
        conn.execute(SCHEMA)
        for m in STORED.values():
            conn.execute(
                "INSERT INTO metric_defs(key, department, title, unit, kind) VALUES (%s, %s, %s, %s, %s) "
                "ON CONFLICT(key) DO UPDATE SET department=excluded.department, title=excluded.title, "
                "unit=excluded.unit, kind=excluded.kind", (m.key, m.department, m.title, m.unit, m.kind))
        for tg_id in allowed_ids:
            conn.execute("INSERT INTO allowed_users(tg_id) VALUES (%s) ON CONFLICT(tg_id) DO NOTHING", (tg_id,))
```

### `app/auth.py`: проверка initData, сессии, ключи

`validate_init_data` реализует официальный алгоритм проверки по токену бота. Если захотите проверять подпись без токена на сервере (сторонний сервис), у Telegram есть второй способ с открытым ключом Ed25519: он описан на той же странице, поле `signature`. Для личного дашборда этого не нужно.

```python
"""Telegram Mini App login: initData check, signed session token, ingest keys, a tiny rate limiter."""

from __future__ import annotations

import hashlib
import hmac
import json
import secrets
import time
from collections import defaultdict
from typing import Any
from urllib.parse import parse_qsl

from app.db import Conn

MAX_INIT_DATA = 4096


class InitDataError(ValueError):
    """initData is malformed, forged or too old. The message never contains the data itself."""


def validate_init_data(init_data: str, bot_token: str, now: float, max_age_s: int = 300) -> dict[str, Any]:
    """Check Telegram Mini App initData (official HMAC algorithm) and return the user object.

    Steps (core.telegram.org/bots/webapps, «Validating data received via the Mini App»):
      1. split the query string into fields, take ``hash`` out (it is not part of the signed text);
      2. data-check-string = the other fields as ``key=value`` (values URL-decoded), sorted by key, joined by ``\\n``
         (the ``signature`` field, if present, stays in: only ``hash`` is removed);
      3. secret = HMAC_SHA256(key="WebAppData", message=bot_token);
      4. expected = hex(HMAC_SHA256(key=secret, message=data-check-string)), compared in constant time;
      5. ``auth_date`` must be fresh (and not from the future).

    Raises:
        InitDataError: any check failed.
    """
    if not init_data or len(init_data) > MAX_INIT_DATA:
        raise InitDataError("bad size")
    try:
        pairs = parse_qsl(init_data, keep_blank_values=True, strict_parsing=True)
    except ValueError as exc:
        raise InitDataError("malformed") from exc
    fields = dict(pairs)
    if len(fields) != len(pairs):  # a repeated key makes «which value was signed» ambiguous
        raise InitDataError("duplicate field")
    received = fields.pop("hash", "")
    if not received:
        raise InitDataError("no hash")
    check_string = "\n".join(sorted(f"{k}={v}" for k, v in fields.items()))  # sort the lines, as Telegram's sample does
    secret = hmac.new(b"WebAppData", bot_token.encode(), hashlib.sha256).digest()
    expected = hmac.new(secret, check_string.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, received):
        raise InitDataError("bad signature")
    # Only signed data below this line.
    auth_date = fields.get("auth_date", "")
    if not (auth_date.isascii() and auth_date.isdigit()):
        raise InitDataError("bad auth_date")
    age = now - int(auth_date)
    if age > max_age_s or age < -60:
        raise InitDataError("expired")
    try:
        user = json.loads(fields.get("user", ""))
    except ValueError as exc:
        raise InitDataError("no user") from exc
    if not isinstance(user, dict) or not isinstance(user.get("id"), int) or isinstance(user.get("id"), bool):
        raise InitDataError("no user id")
    return user


def _sign(secret: bytes, payload: str) -> str:
    return hmac.new(secret, payload.encode(), hashlib.sha256).hexdigest()


def make_session(secret: bytes, tg_id: int, expires: int) -> str:
    """A signed token ``<tg_id>.<expires>.<signature>``; the server keeps no session table."""
    payload = f"{tg_id}.{expires}"
    return f"{payload}.{_sign(secret, payload)}"


def read_session(secret: bytes, token: str | None, now: float) -> int | None:
    """The Telegram id of a valid, unexpired token, else None."""
    if not token:
        return None
    parts = token.split(".")
    if len(parts) != 3 or not (parts[0].isdigit() and parts[1].isdigit()):
        return None
    if not hmac.compare_digest(_sign(secret, f"{parts[0]}.{parts[1]}"), parts[2]):
        return None
    return int(parts[0]) if int(parts[1]) > now else None


def is_allowed(conn: Conn, tg_id: int) -> bool:
    """True when the id is on the allowlist and not revoked. Checked on every request, so a revoke is instant."""
    row = conn.execute("SELECT 1 FROM allowed_users WHERE tg_id=%s AND revoked_at IS NULL", (tg_id,)).fetchone()
    return row is not None


def sha256_hex(value: str) -> str:
    """Hex sha256 of a string (ingest keys are stored only in this form)."""
    return hashlib.sha256(value.encode()).hexdigest()


def new_ingest_key() -> str:
    """A 256-bit random key; show it once, store only its hash."""
    return secrets.token_urlsafe(32)


def ingest_key_name(conn: Conn, presented: str | None, now_iso: str) -> str | None:
    """The name of the active ingest key behind ``presented`` (and stamp its last use), else None."""
    if not presented:
        return None
    row = conn.execute("SELECT id, name FROM ingest_keys WHERE key_hash=%s AND revoked_at IS NULL",
                       (sha256_hex(presented),)).fetchone()
    if row is None:
        return None
    conn.execute("UPDATE ingest_keys SET last_used_at=%s WHERE id=%s", (now_iso, row["id"]))
    return str(row["name"])


def bearer(header: str | None) -> str | None:
    """The token of an ``Authorization: Bearer <token>`` header."""
    scheme, _, value = (header or "").partition(" ")
    if scheme.lower() != "bearer":
        return None
    return value.strip() or None


class FailureLimiter:
    """At most ``limit`` failed logins per client per ``window_s`` seconds (in memory, enough for one process)."""

    def __init__(self, limit: int = 10, window_s: int = 600) -> None:
        self.limit, self.window_s = limit, window_s
        self._fails: dict[str, list[float]] = defaultdict(list)

    def blocked(self, client: str) -> bool:
        cutoff = time.time() - self.window_s
        self._fails[client] = [t for t in self._fails[client] if t > cutoff]
        return len(self._fails[client]) >= self.limit

    def record(self, client: str) -> None:
        self._fails[client].append(time.time())
```

### `app/main.py`: API

Адреса:
- `POST /api/login` – тело `{"init_data": "..."}`, ответ `{"token": "...", "expires_in": ...}`;
- `GET /api/sections` – меню;
- `GET /api/summary?days=7|30|90` – карточки «Сводки» и график;
- `GET /api/department/{name}?days=7|30|90` – карточки, ряды по дням и разбивка отдела;
- `POST /ingest` – для сборщиков, `Authorization: Bearer <ключ>`;
- `GET /healthz`.

Все `/api/...` кроме `login` требуют `Authorization: Bearer <токен сессии>`.

```python
"""The dashboard backend: login, read API for the Mini App, ingest for collectors, static files."""

from __future__ import annotations

import logging
import time
from collections.abc import Iterator
from datetime import date, datetime, timedelta, timezone
from pathlib import Path
from typing import Any

from fastapi import Depends, FastAPI, HTTPException, Query, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import FileResponse, JSONResponse
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel, Field, field_validator

from app import auth
from app.db import UTC_NOW, Conn, connect, migrate
from app.metrics import BY_KEY, DEPARTMENTS, METRICS, STORED, SUMMARY_CHART_KEY, SUMMARY_KEYS, Metric
from app.settings import Settings, load_settings

logger = logging.getLogger("dashboard")
STATIC = Path(__file__).resolve().parent.parent / "static"
PERIODS = (7, 30, 90)
MAX_PAST_DAYS = 400


# ---------- request models ----------

class LoginIn(BaseModel):
    init_data: str = Field(min_length=1, max_length=auth.MAX_INIT_DATA)


class RowIn(BaseModel):
    key: str = Field(max_length=64)
    day: str = Field(min_length=10, max_length=10)  # YYYY-MM-DD in the business timezone
    value: float = Field(allow_inf_nan=False)
    # '' = the total; else a breakdown value, e.g. a channel. PostgreSQL text cannot hold the NUL character.
    dim: str = Field(default="", max_length=64, pattern=r"^[^\x00]*$")

    @field_validator("day")
    @classmethod
    def _real_date(cls, v: str) -> str:
        date.fromisoformat(v)
        return v


class IngestIn(BaseModel):
    source: str = Field(pattern=r"^[a-z0-9_-]{1,40}$")
    rows: list[RowIn] = Field(max_length=2000)


# ---------- dependencies ----------

def get_settings(request: Request) -> Settings:
    return request.app.state.settings


def get_conn(request: Request) -> Iterator[Conn]:
    conn = connect(request.app.state.settings.database_url)
    try:
        yield conn
    finally:
        conn.close()


def now_ts(request: Request) -> float:
    return float(request.app.state.clock())


def current_user(request: Request, conn: Conn = Depends(get_conn),
                 settings: Settings = Depends(get_settings), t: float = Depends(now_ts)) -> int:
    """The Telegram id behind a valid session token that is STILL on the allowlist; 401 / 403 otherwise."""
    tg_id = auth.read_session(settings.session_secret, auth.bearer(request.headers.get("authorization")), t)
    if tg_id is None:
        raise HTTPException(status_code=401)
    if not auth.is_allowed(conn, tg_id):
        raise HTTPException(status_code=403)
    return tg_id


def ingest_key(request: Request, conn: Conn = Depends(get_conn), t: float = Depends(now_ts)) -> str:
    """The name of the ingest key presented as a Bearer token; 401 when unknown or revoked."""
    stamp = datetime.fromtimestamp(t, timezone.utc).strftime("%Y-%m-%d %H:%M:%S")
    name = auth.ingest_key_name(conn, auth.bearer(request.headers.get("authorization")), stamp)
    if name is None:
        logger.warning("ingest: bad key")
        raise HTTPException(status_code=401)
    return name


# ---------- numbers ----------

def local_today(settings: Settings, t: float) -> date:
    return datetime.fromtimestamp(t, settings.tz).date()


def windows(today: date, days: int) -> tuple[tuple[str, str], tuple[str, str]]:
    """(current, previous) windows of ``days`` FULL days ending yesterday (today is a partial day, never compared)."""
    end = today - timedelta(days=1)
    start = end - timedelta(days=days - 1)
    prev_end = start - timedelta(days=1)
    prev_start = prev_end - timedelta(days=days - 1)
    return (start.isoformat(), end.isoformat()), (prev_start.isoformat(), prev_end.isoformat())


def totals(conn: Conn, start: str, end: str) -> dict[str, float | None]:
    """Total per metric over [start, end]: sum / last balance for stored ones, then the derived ratios.

    A metric with no rows in the window is None («no data»), never 0.
    """
    out: dict[str, float | None] = {k: None for k in BY_KEY}
    for r in conn.execute("SELECT v.key, SUM(v.value) AS s FROM metric_values v JOIN metric_defs d ON d.key=v.key "
                          "WHERE v.dim='' AND d.kind='sum' AND v.day BETWEEN %s AND %s GROUP BY v.key", (start, end)):
        out[r["key"]] = r["s"]
    for r in conn.execute(
            "SELECT v.key, v.value FROM metric_values v JOIN metric_defs d ON d.key=v.key "
            "JOIN (SELECT key, MAX(day) AS day FROM metric_values WHERE dim='' AND day BETWEEN %s AND %s GROUP BY key) m "
            "ON m.key=v.key AND m.day=v.day WHERE v.dim='' AND d.kind='balance'", (start, end)):
        out[r["key"]] = r["value"]
    for m in METRICS:
        if m.derive is not None:
            out[m.key] = m.derive(out)
    return out


def card(m: Metric, cur: float | None, prev: float | None) -> dict[str, Any]:
    """One number with its change against the previous period (None when either side is unknown or prev is 0)."""
    delta = None if cur is None or not prev else round((cur - prev) / abs(prev) * 100, 1)
    return {"key": m.key, "title": m.title, "unit": m.unit, "good": m.good, "value": cur, "prev": prev,
            "delta_pct": delta, "plot": m.kind != "derived"}


def series(conn: Conn, key: str, start: str, end: str) -> list[dict[str, Any]]:
    """One point per day of [start, end]; a day without data is null (a gap in the chart), never 0."""
    have = {r["day"]: r["value"] for r in conn.execute(
        "SELECT day, value FROM metric_values WHERE key=%s AND dim='' AND day BETWEEN %s AND %s", (key, start, end))}
    d, last, points = date.fromisoformat(start), date.fromisoformat(end), []
    while d <= last:
        points.append({"day": d.isoformat(), "value": have.get(d.isoformat())})
        d += timedelta(days=1)
    return points


def period_param(days: int = Query(7)) -> int:
    if days not in PERIODS:
        raise HTTPException(status_code=422, detail="days: 7, 30 or 90")
    return days


# ---------- app ----------

def create_app(settings: Settings | None = None) -> FastAPI:
    """Application factory (uvicorn ``--factory``); tests pass their own settings."""
    settings = settings or load_settings()
    conn = connect(settings.database_url)
    try:
        migrate(conn, settings.allowed_tg_ids)
    finally:
        conn.close()
    app = FastAPI(title="dashboard", docs_url=None, redoc_url=None, openapi_url=None)  # no public API docs
    app.state.settings = settings
    app.state.clock = time.time
    app.state.limiter = auth.FailureLimiter()

    @app.exception_handler(RequestValidationError)
    async def validation_error(request: Request, exc: RequestValidationError) -> JSONResponse:
        """422 without the rejected input: a login body carries signed user data and must never be echoed."""
        detail = [{"loc": [str(x) for x in e.get("loc", ())], "msg": str(e.get("msg", ""))} for e in exc.errors()]
        return JSONResponse({"detail": detail}, status_code=422)

    @app.middleware("http")
    async def no_store(request: Request, call_next: Any) -> Any:
        response = await call_next(request)
        if request.url.path.startswith(("/api/", "/ingest")):
            response.headers["Cache-Control"] = "no-store"
        return response

    @app.get("/healthz")
    def healthz() -> dict[str, bool]:
        return {"ok": True}

    @app.post("/api/login")
    def login(body: LoginIn, request: Request, conn: Conn = Depends(get_conn),
              s: Settings = Depends(get_settings), t: float = Depends(now_ts)) -> JSONResponse:
        """Exchange Telegram initData for a session token. The browser's own claims are never trusted."""
        client = request.client.host if request.client else "unknown"
        limiter: auth.FailureLimiter = request.app.state.limiter
        if limiter.blocked(client):
            raise HTTPException(status_code=429, detail="Слишком много попыток, подождите 10 минут")
        try:
            user = auth.validate_init_data(body.init_data, s.bot_token, t, s.init_data_max_age_s)
        except auth.InitDataError as exc:
            limiter.record(client)
            logger.info("login refused: %s", exc)
            raise HTTPException(status_code=401, detail="Подпись Telegram не прошла проверку") from None
        if not auth.is_allowed(conn, user["id"]):
            limiter.record(client)
            raise HTTPException(status_code=403, detail="Нет доступа")
        token = auth.make_session(s.session_secret, user["id"], int(t) + s.session_ttl_s)
        name = str(user.get("first_name", ""))[:40]
        return JSONResponse({"token": token, "expires_in": s.session_ttl_s, "name": name})

    @app.get("/api/summary")
    def summary(days: int = Depends(period_param), _: int = Depends(current_user),
                conn: Conn = Depends(get_conn), s: Settings = Depends(get_settings),
                t: float = Depends(now_ts)) -> dict[str, Any]:
        (start, end), (pstart, pend) = windows(local_today(s, t), days)
        cur, prev = totals(conn, start, end), totals(conn, pstart, pend)
        chart = BY_KEY[SUMMARY_CHART_KEY]
        return {"period": {"from": start, "to": end, "days": days}, "currency": s.currency,
                "cards": [card(BY_KEY[k], cur[k], prev[k]) for k in SUMMARY_KEYS],
                "chart": {"key": chart.key, "title": chart.title, "unit": chart.unit,
                          "points": series(conn, chart.key, start, end)}}

    @app.get("/api/department/{name}")
    def department(name: str, days: int = Depends(period_param), _: int = Depends(current_user),
                   conn: Conn = Depends(get_conn), s: Settings = Depends(get_settings),
                   t: float = Depends(now_ts)) -> dict[str, Any]:
        if name not in DEPARTMENTS:
            raise HTTPException(status_code=404)
        (start, end), (pstart, pend) = windows(local_today(s, t), days)
        cur, prev = totals(conn, start, end), totals(conn, pstart, pend)
        mine = [m for m in METRICS if m.department == name]
        breakdown: dict[str, list[dict[str, Any]]] = {}
        for m in mine:
            if m.kind == "sum":
                rows = conn.execute("SELECT dim, SUM(value) AS s FROM metric_values WHERE key=%s AND dim!='' "
                                    "AND day BETWEEN %s AND %s GROUP BY dim ORDER BY s DESC, dim LIMIT 20",
                                    (m.key, start, end)).fetchall()
                if rows:
                    breakdown[m.key] = [{"dim": r["dim"], "value": r["s"]} for r in rows]
        return {"department": name, "title": DEPARTMENTS[name],
                "period": {"from": start, "to": end, "days": days}, "currency": s.currency,
                "cards": [card(m, cur[m.key], prev[m.key]) for m in mine],
                "series": {m.key: series(conn, m.key, start, end) for m in mine if m.key in STORED},
                "breakdown": breakdown}

    @app.get("/api/sections")
    def sections(_: int = Depends(current_user)) -> list[dict[str, str]]:
        """The menu: the frontend builds its tabs from this list."""
        return [{"id": "summary", "title": "Сводка"}] + [{"id": k, "title": v} for k, v in DEPARTMENTS.items()]

    @app.post("/ingest")
    def ingest(body: IngestIn, conn: Conn = Depends(get_conn), key_name: str = Depends(ingest_key),
               s: Settings = Depends(get_settings), t: float = Depends(now_ts)) -> dict[str, int]:
        """Collectors push daily numbers. Re-sending a day replaces its value (idempotent)."""
        today = local_today(s, t)
        for r in body.rows:
            m = STORED.get(r.key)
            if m is None:
                raise HTTPException(status_code=422, detail=f"unknown metric: {r.key[:64]}")
            d = date.fromisoformat(r.day)
            if d > today or (today - d).days > MAX_PAST_DAYS:
                raise HTTPException(status_code=422, detail="day out of range")
            if r.value < 0 and m.kind != "balance":
                raise HTTPException(status_code=422, detail="negative value")
        # One fixed order of rows: two collectors that push the same days at once wait for each other, never deadlock.
        rows = sorted(body.rows, key=lambda r: (r.key, r.day, r.dim))
        with conn.transaction(), conn.cursor() as cur:
            cur.executemany(
                "INSERT INTO metric_values(key, day, dim, value, source) VALUES (%s, %s, %s, %s, %s) "
                "ON CONFLICT(key, day, dim) DO UPDATE SET value=excluded.value, source=excluded.source, "
                f"updated_at={UTC_NOW}", [(r.key, r.day, r.dim, r.value, body.source) for r in rows])
            cur.execute("INSERT INTO ingest_log(key_name, source, rows) VALUES (%s, %s, %s)",
                        (key_name, body.source, len(rows)))
        return {"stored": len(body.rows)}

    @app.get("/")
    def index() -> FileResponse:
        return FileResponse(STATIC / "index.html", headers={"Cache-Control": "no-cache"})

    app.mount("/static", StaticFiles(directory=STATIC), name="static")
    return app
```

### `app/keys.py`: ключи для сборщиков

```python
"""Manage ingest keys: ``python -m app.keys create <name>`` | ``revoke <name>`` | ``list``.

A new key is printed once. Only its sha256 is stored, so a lost key cannot be recovered: revoke and create another.
"""

from __future__ import annotations

import sys

from app.auth import new_ingest_key, sha256_hex
from app.db import UTC_NOW, connect, migrate
from app.settings import load_settings


def main(argv: list[str]) -> int:
    """Run the command; returns a process exit code."""
    settings = load_settings()
    conn = connect(settings.database_url)
    migrate(conn, settings.allowed_tg_ids)
    cmd = argv[0] if argv else ""
    if cmd == "create" and len(argv) == 2:
        key = new_ingest_key()
        conn.execute("INSERT INTO ingest_keys(name, key_hash) VALUES (%s, %s)", (argv[1], sha256_hex(key)))
        print(f"Key for «{argv[1]}» (shown once, put it into the collector's env file):\n{key}")
    elif cmd == "revoke" and len(argv) == 2:
        n = conn.execute(f"UPDATE ingest_keys SET revoked_at={UTC_NOW} WHERE name=%s AND revoked_at IS NULL",
                         (argv[1],)).rowcount
        print("revoked" if n else "no active key with this name")
    elif cmd == "list":
        for r in conn.execute("SELECT name, created_at, revoked_at, last_used_at FROM ingest_keys ORDER BY id"):
            print(r["name"], r["created_at"], r["revoked_at"] or "active", r["last_used_at"] or "never used")
    else:
        print(__doc__)
        return 2
    conn.close()
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

## 5. Мини-приложение: `static/index.html`

Одна страница. Меню, периоды и карточки строятся из ответов API: новый отдел появляется без правок страницы. Страница подключает официальный скрипт Telegram и загружает токен через `/api/login`. Вне Telegram она просит открыть дашборд через бота.

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="robots" content="noindex, nofollow">
  <title>Моя компания</title>
  <!-- Telegram Mini App SDK: official file, must load before our script -->
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <!-- Chart library, saved once into static/vendor (do not hotlink a foreign CDN: it stalls on some mobile networks) -->
  <script src="/static/vendor/chart.umd.min.js" defer></script>
  <style>
    :root { --bg: var(--tg-theme-bg-color, #fff); --text: var(--tg-theme-text-color, #111);
            --hint: var(--tg-theme-hint-color, #777); --card: var(--tg-theme-secondary-bg-color, #f2f2f4);
            --accent: var(--tg-theme-button-color, #2481cc); --good: #1a8f4c; --bad: #d03a3a; }
    * { box-sizing: border-box; }
    body { margin: 0; background: var(--bg); color: var(--text); font: 15px/1.4 system-ui, sans-serif; }
    main { padding: 12px 12px 32px; max-width: 760px; margin: 0 auto; }
    nav, .periods { display: flex; gap: 8px; overflow-x: auto; margin-bottom: 12px; }
    button { border: 0; border-radius: 16px; padding: 8px 14px; background: var(--card); color: var(--text);
             font: inherit; white-space: nowrap; }
    button.on { background: var(--accent); color: var(--tg-theme-button-text-color, #fff); }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; }
    .card { background: var(--card); border-radius: 12px; padding: 12px; min-width: 0; }
    .card.pick { cursor: pointer; }
    .card.sel { outline: 2px solid var(--accent); }
    .title { color: var(--hint); font-size: 13px; overflow-wrap: anywhere; }
    .value { font-size: 22px; font-weight: 650; margin: 4px 0; overflow-wrap: anywhere; }
    .delta.good { color: var(--good); } .delta.bad { color: var(--bad); } .delta.none { color: var(--hint); }
    .chart { background: var(--card); border-radius: 12px; padding: 12px; margin-top: 12px; height: 260px; }
    h2 { font-size: 15px; margin: 16px 0 6px; }
    table { width: 100%; border-collapse: collapse; }
    td { padding: 6px 0; border-bottom: 1px solid var(--card); }
    td:last-child { text-align: right; }
    #msg { color: var(--hint); padding: 24px 0; text-align: center; }
  </style>
</head>
<body>
<main>
  <nav id="tabs" aria-label="Разделы"></nav>
  <div class="periods" id="periods" aria-label="Период"></div>
  <div id="msg">Загрузка…</div>
  <div class="grid" id="cards"></div>
  <div class="chart" id="chartbox" hidden><canvas id="chart"></canvas></div>
  <div id="extra"></div>
</main>
<script>
"use strict";
const tg = window.Telegram && window.Telegram.WebApp;
const $ = (id) => document.getElementById(id);
const state = { section: "summary", days: 7, plot: null, data: null, chart: null, token: null, currency: "" };

function el(tag, cls, text) {                       // build DOM with textContent only: server data never becomes HTML
  const e = document.createElement(tag);
  if (cls) e.className = cls;
  if (text !== undefined) e.textContent = text;
  return e;
}
function fmt(value, unit) {
  if (value === null || value === undefined) return "нет данных";
  if (unit === "percent") return new Intl.NumberFormat("ru-RU", { maximumFractionDigits: 1 }).format(value) + " %";
  const n = new Intl.NumberFormat("ru-RU", { maximumFractionDigits: unit === "money" ? 0 : 1 }).format(value);
  return unit === "money" ? n + " " + state.currency : n;
}
function say(text) { $("msg").textContent = text; $("msg").hidden = !text; }

async function login() {                            // the ONLY place that sends initData; the server decides who you are
  const r = await fetch("/api/login", { method: "POST", headers: { "Content-Type": "application/json" },
                                        body: JSON.stringify({ init_data: tg.initData }) });
  if (r.status === 403) throw new Error("У этого аккаунта нет доступа к дашборду.");
  if (!r.ok) throw new Error("Не удалось войти. Закройте окно и откройте дашборд снова из бота.");
  state.token = (await r.json()).token;
  sessionStorage.setItem("token", state.token);
}
async function api(path, retry = true) {
  const r = await fetch(path, { headers: { Authorization: "Bearer " + state.token, Accept: "application/json" } });
  if (r.status === 401 && retry) { await login(); return api(path, false); }
  if (r.status === 403) throw new Error("У этого аккаунта нет доступа к дашборду.");
  if (!r.ok) throw new Error("Сервер ответил " + r.status);
  return r.json();
}

function deltaNode(c) {
  if (c.delta_pct === null) return el("div", "delta none", "нет сравнения");
  const up = c.delta_pct >= 0;
  const good = c.good === null ? null : (c.good === "up") === up;
  const cls = c.delta_pct === 0 || good === null ? "none" : good ? "good" : "bad";
  return el("div", "delta " + cls, (up ? "+" : "") + c.delta_pct + " % к прошлому периоду");
}
function drawChart(title, unit, points) {
  const canvas = $("chart");
  $("chartbox").hidden = !window.Chart;
  if (!window.Chart) return;                         // library missing: cards still work
  if (state.chart) state.chart.destroy();
  state.chart = new Chart(canvas, {
    type: "line",
    data: { labels: points.map((p) => p.day.slice(5)),
            datasets: [{ label: title, data: points.map((p) => p.value), borderColor: "#2481cc", tension: 0.25,
                         spanGaps: false, pointRadius: 2 }] },
    options: { responsive: true, maintainAspectRatio: false, animation: false,
               plugins: { legend: { display: true }, tooltip: { callbacks: { label: (c) => fmt(c.parsed.y, unit) } } },
               scales: { y: { beginAtZero: true, ticks: { callback: (v) => new Intl.NumberFormat("ru-RU").format(v) } } } },
  });
}
function render() {
  const d = state.data;
  state.currency = d.currency;
  const grid = $("cards");
  grid.replaceChildren();
  for (const c of d.cards) {
    const node = el("div", "card" + (c.plot && d.series ? " pick" : "") + (state.plot === c.key ? " sel" : ""));
    node.append(el("div", "title", c.title), el("div", "value", fmt(c.value, c.unit)), deltaNode(c));
    if (c.plot && d.series) node.onclick = () => { state.plot = c.key; render(); };
    grid.append(node);
  }
  if (d.chart) drawChart(d.chart.title, d.chart.unit, d.chart.points);
  else {
    const c = d.cards.find((x) => x.key === state.plot) || d.cards.find((x) => x.plot);
    state.plot = c.key;
    drawChart(c.title, c.unit, d.series[c.key]);
  }
  const extra = $("extra");
  extra.replaceChildren();
  for (const [key, rows] of Object.entries(d.breakdown || {})) {   // e.g. leads by channel
    const title = d.cards.find((x) => x.key === key).title;
    const table = el("table");
    for (const r of rows) { const tr = el("tr"); tr.append(el("td", "", r.dim), el("td", "", fmt(r.value, "count"))); table.append(tr); }
    extra.append(el("h2", "", title + ": по каналам"), table);
  }
  say("");
}
async function load() {
  say("Загрузка…");
  try {
    const path = state.section === "summary" ? "/api/summary" : "/api/department/" + state.section;
    state.data = await api(path + "?days=" + state.days);
    render();
  } catch (e) { say(e.message); }
}
function buttons(box, items, current, onPick) {
  box.replaceChildren();
  for (const [id, label] of items) {
    const b = el("button", id === current ? "on" : "", label);
    b.type = "button";
    b.onclick = () => onPick(id);
    box.append(b);
  }
}
function drawControls(sections) {
  buttons($("tabs"), sections.map((s) => [s.id, s.title]), state.section, (id) => { state.section = id; state.plot = null; drawControls(sections); load(); });
  buttons($("periods"), [[7, "7 дней"], [30, "30 дней"], [90, "90 дней"]], state.days, (d) => { state.days = d; drawControls(sections); load(); });
}
async function start() {
  if (!tg || !tg.initData) { say("Откройте дашборд через бота в Telegram."); return; }
  tg.ready(); tg.expand();
  try {
    state.token = sessionStorage.getItem("token");
    if (!state.token) await login();
    drawControls(await api("/api/sections"));
    await load();
  } catch (e) { say(e.message); }
}
start();
</script>
</body>
</html>
```

Дальше по желанию: вынести скрипт и стили в отдельные файлы и добавить заголовок `Content-Security-Policy` (разрешить свой домен и `https://telegram.org`); после этого проверить, что приложение открывается в Telegram.

## 6. Бот: `bot/bot.py`

Мини-приложение открывается двумя способами, и оба нужны:
- **кнопка под сообщением** (`web_app` в inline-клавиатуре): бот присылает её на `/start`;
- **кнопка меню** рядом с полем ввода: `python -m bot.bot set-menu` вызывает метод Bot API `setChatMenuButton` для каждого id из списка. То же можно сделать в BotFather (раздел настроек бота, пункт про кнопку меню; названия пунктов в BotFather могут отличаться).

Адрес мини-приложения должен быть HTTPS.

```python
"""The bot: answers /start with a button that opens the Mini App, for allowlisted people only.

Run:  python -m bot.bot            (from the project folder; long polling, keep it running as a service)
      python -m bot.bot set-menu   (one-off: puts the «Дашборд» button next to the message field of each allowed chat)
Environment: BOT_TOKEN, ALLOWED_TG_IDS, PUBLIC_URL (https://..., the address where the dashboard is served).
Only the standard library is used. The token is part of the Bot API URL and is never logged.
"""

from __future__ import annotations

import json
import logging
import os
import sys
import time
import urllib.error
import urllib.request
from typing import Any

logger = logging.getLogger("dashboard-bot")
NO_ACCESS = "Нет доступа."
BUTTON_TEXT = "Дашборд"


def call(token: str, method: str, body: dict[str, Any], timeout: float = 40) -> Any:
    """Call a Bot API method; returns ``result`` or raises RuntimeError (the message has no URL and no token)."""
    req = urllib.request.Request(f"https://api.telegram.org/bot{token}/{method}", data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            data = json.load(resp)
    except (urllib.error.URLError, TimeoutError, OSError, ValueError) as exc:
        raise RuntimeError(f"{method}: {type(exc).__name__}") from None
    if not data.get("ok"):
        raise RuntimeError(f"{method}: not ok")
    return data.get("result")


def open_button(public_url: str) -> dict[str, Any]:
    """An inline button that opens the Mini App inside Telegram (a web_app button, not a plain link)."""
    return {"inline_keyboard": [[{"text": "Открыть дашборд", "web_app": {"url": public_url}}]]}


def set_menu_buttons(token: str, allowed: frozenset[int], public_url: str) -> None:
    """Put the «Дашборд» menu button into each allowed private chat."""
    for chat_id in sorted(allowed):
        call(token, "setChatMenuButton", {"chat_id": chat_id, "menu_button": {
            "type": "web_app", "text": BUTTON_TEXT, "web_app": {"url": public_url}}})
        logger.info("menu button set for %s", chat_id)


def handle(token: str, update: dict[str, Any], allowed: frozenset[int], public_url: str) -> None:
    """Answer one message. Strangers get a refusal and no button."""
    msg = update.get("message") or {}
    chat = msg.get("chat") or {}
    if chat.get("type") != "private":
        return
    if (msg.get("from") or {}).get("id") not in allowed:
        call(token, "sendMessage", {"chat_id": chat["id"], "text": NO_ACCESS})
        return
    call(token, "sendMessage", {"chat_id": chat["id"], "text": "Дашборд компании. Нажмите кнопку ниже.",
                                "reply_markup": open_button(public_url)})


def main() -> int:
    """Entry point; returns a process exit code."""
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")
    try:
        token, public_url = os.environ["BOT_TOKEN"], os.environ["PUBLIC_URL"].rstrip("/") + "/"
        allowed = frozenset(int(x) for x in os.environ["ALLOWED_TG_IDS"].split(",") if x.strip())
    except (KeyError, ValueError) as exc:
        logger.error("bad configuration: %s", type(exc).__name__)
        return 2
    if sys.argv[1:] == ["set-menu"]:
        set_menu_buttons(token, allowed, public_url)
        return 0
    offset = 0
    while True:
        try:
            updates = call(token, "getUpdates", {"offset": offset, "timeout": 30, "allowed_updates": ["message"]}, 40)
        except RuntimeError as exc:
            logger.warning("getUpdates failed: %s", exc)
            time.sleep(5)
            continue
        for update in updates:
            offset = max(offset, int(update["update_id"]) + 1)
            try:
                handle(token, update, allowed, public_url)
            except Exception:  # noqa: BLE001 - one bad message must not stop the bot
                logger.exception("update failed")


if __name__ == "__main__":
    sys.exit(main())
```

## 7. Сборщик: `collectors/push_example.py`

Меняют одну функцию: `read_source`. Она возвращает строки одного законченного дня или ничего. `--demo` нужен только для первого просмотра.

```python
"""Example collector: reads numbers from a source and pushes them to the dashboard's /ingest.

Run:  python collectors/push_example.py             (push the last 3 days; safe to repeat, the server replaces them)
      python collectors/push_example.py --dry-run   (print what would be sent)
      python collectors/push_example.py --demo      (push 60 days of FAKE numbers, source «demo», to try the screens)
Environment: INGEST_URL (e.g. http://127.0.0.1:8000), INGEST_KEY (from ``python -m app.keys create``).
Real collectors replace ``read_source`` only: it must return the FINISHED day's numbers, or nothing when unsure.
"""

from __future__ import annotations

import argparse
import json
import logging
import os
import random
import sys
import urllib.error
import urllib.request
from datetime import date, datetime, timedelta
from typing import Any
from zoneinfo import ZoneInfo

logger = logging.getLogger("collector")
SOURCE = "example"
BUSINESS_TZ = ZoneInfo(os.environ.get("BUSINESS_TZ", "UTC"))  # the same value as the server's, set once


class _NoRedirect(urllib.request.HTTPRedirectHandler):
    """Never follow a redirect: urllib would resend the Authorization header to the new address."""

    def redirect_request(self, *args: Any, **kwargs: Any) -> None:
        return None


def read_source(day: date) -> list[dict[str, Any]]:
    """Return the rows of one finished day. REPLACE THIS with a real read (CRM, ad cabinet, bank export, sheet).

    A row is ``{"key", "day", "value"}`` plus an optional ``"dim"`` (a breakdown value such as a channel).
    Return [] when the source has no answer: a missing day stays empty, it is never sent as 0.
    """
    return []


def demo_rows(day: date, rng: random.Random) -> list[dict[str, Any]]:
    """Fake numbers for one day (only for ``--demo``)."""
    d = day.isoformat()
    leads = rng.randint(15, 40)
    deals = max(1, leads // rng.randint(4, 8))
    revenue = deals * rng.randint(9000, 15000)
    expenses = rng.randint(4000, 9000) + int(revenue * 0.3)
    rows = [("marketing.visits", leads * rng.randint(25, 40)), ("marketing.leads", leads),
            ("marketing.spend", leads * rng.randint(150, 300)), ("sales.deals", deals), ("sales.revenue", revenue),
            ("finance.income", revenue), ("finance.expenses", expenses),
            ("finance.cash_balance", 500000 + (day.toordinal() % 60) * 3000)]
    out: list[dict[str, Any]] = [{"key": k, "day": d, "value": v} for k, v in rows]
    for channel, share in (("telegram", 0.5), ("сайт", 0.3), ("реклама", 0.2)):
        out.append({"key": "marketing.leads", "day": d, "dim": channel, "value": round(leads * share)})
    return out


def push(url: str, key: str, source: str, rows: list[dict[str, Any]]) -> int:
    """POST rows in chunks; returns how many the server stored. The key is never logged."""
    opener = urllib.request.build_opener(_NoRedirect)
    stored = 0
    for i in range(0, len(rows), 1000):
        req = urllib.request.Request(url.rstrip("/") + "/ingest", method="POST",
                                     data=json.dumps({"source": source, "rows": rows[i:i + 1000]}).encode(),
                                     headers={"Content-Type": "application/json", "Authorization": f"Bearer {key}"})
        try:
            with opener.open(req, timeout=30) as resp:
                stored += int(json.load(resp)["stored"])
        except urllib.error.HTTPError as exc:
            raise RuntimeError(f"server answered {exc.code}: {exc.read(300).decode(errors='replace')}") from None
        except (urllib.error.URLError, TimeoutError, OSError, ValueError) as exc:
            raise RuntimeError(type(exc).__name__) from None
    return stored


def main() -> int:
    """Entry point; a non-zero exit code makes the scheduler (systemd) show the run as failed."""
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")
    parser = argparse.ArgumentParser()
    parser.add_argument("--dry-run", action="store_true")
    parser.add_argument("--demo", action="store_true")
    args = parser.parse_args()
    today = datetime.now(BUSINESS_TZ).date()
    if args.demo:
        rng, source = random.Random(1), "demo"
        rows = [r for i in range(1, 61) for r in demo_rows(today - timedelta(days=i), rng)]
    else:
        source = SOURCE
        rows = [r for i in (1, 2, 3) for r in read_source(today - timedelta(days=i))]
    if args.dry_run:
        print(json.dumps({"source": source, "rows": rows[:5], "count": len(rows)}, ensure_ascii=False, indent=1))
        return 0
    try:
        url, key = os.environ["INGEST_URL"], os.environ["INGEST_KEY"]
    except KeyError as exc:
        logger.error("missing environment variable %s", exc.args[0])
        return 2
    if not rows:
        logger.warning("nothing to send")
        return 0
    try:
        logger.info("stored %d rows", push(url, key, source, rows))
    except RuntimeError as exc:
        logger.error("push failed: %s", exc)
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## 8. Временная база и экран без Telegram

### `tools/with_pg.sh`

Поднимает отдельный PostgreSQL во временной папке, передаёт его адрес команде в `TEST_DATABASE_URL` и после команды всё удаляет. Сетевой порт не открывается: сервер доступен только через сокет в этой папке. Рабочая переменная `DATABASE_URL` тестами и демо-экраном не читается, поэтому задеть рабочую базу они не могут.

```bash
#!/usr/bin/env bash
# DEV ONLY: run one command with a throwaway PostgreSQL, then stop the server and delete its files.
#   bash tools/with_pg.sh venv/bin/python -m pytest
# The server lives in a new temporary folder, opens no network port (a private unix socket only) and never touches
# another PostgreSQL on this computer. Run as an ordinary user: PostgreSQL refuses to start as root.
set -euo pipefail

if [[ $# -eq 0 ]]; then
  echo "usage: bash tools/with_pg.sh <command> [arguments]" >&2
  exit 2
fi

bin=""
for dir in "${PG_BIN:-}" /usr/lib/postgresql/17/bin /opt/homebrew/opt/postgresql@17/bin /usr/local/opt/postgresql@17/bin; do
  if [[ -n "$dir" && -x "$dir/initdb" ]]; then
    bin="$dir"
    break
  fi
done
if [[ -z "$bin" ]]; then
  echo "PostgreSQL 17 is not found: install it (references/postgres.md, section 2) or set PG_BIN" >&2
  exit 2
fi

tmp="$(mktemp -d "${TMPDIR:-/tmp}/dashpg.XXXXXX")"
cleanup() {
  "$bin/pg_ctl" -D "$tmp/data" -m immediate -w stop >/dev/null 2>&1 || true
  rm -rf "$tmp"
}
trap cleanup EXIT

"$bin/initdb" -D "$tmp/data" -U postgres --auth=trust --encoding=UTF8 --locale=C --no-sync >"$tmp/initdb.log" 2>&1 \
  || { cat "$tmp/initdb.log" >&2; exit 1; }
# LC_ALL=C: on a Mac without a configured locale the server would refuse to start.
LC_ALL=C "$bin/pg_ctl" -D "$tmp/data" -w -l "$tmp/server.log" \
  -o "-c listen_addresses='' -c unix_socket_directories='$tmp' -c fsync=off" start >/dev/null \
  || { cat "$tmp/server.log" >&2; exit 1; }

export PG_BIN="$bin" TEST_DATABASE_URL="postgresql:///postgres?host=$tmp&user=postgres"
"$@"
```

### `tools/dev_server.py`

```python
"""DEV ONLY: open the dashboard in an ordinary browser with a FAKE Telegram user and demo numbers.

Run from the project folder:  bash tools/with_pg.sh venv/bin/python tools/dev_server.py
then open http://127.0.0.1:8765/dev
It uses the throwaway database of TEST_DATABASE_URL (its own schema «dashboard_dev», recreated at every start) and a fake
bot token, listens on 127.0.0.1 only, and must never be deployed.
"""

from __future__ import annotations

import os
import random
import sys
import time
from datetime import date, timedelta
from pathlib import Path
from zoneinfo import ZoneInfo

import uvicorn
from fastapi.responses import HTMLResponse
from fastapi.testclient import TestClient

ROOT = Path(__file__).resolve().parent.parent
sys.path[:0] = [str(ROOT), str(ROOT / "collectors")]

from app import auth  # noqa: E402
from app.db import connect  # noqa: E402
from app.main import STATIC, create_app  # noqa: E402
from app.settings import Settings  # noqa: E402
from push_example import demo_rows  # noqa: E402
from tests.test_dashboard import sign_init_data  # noqa: E402

FAKE_TOKEN, FAKE_USER = "123456:DEV-ONLY-FAKE-TOKEN", 1


def main() -> None:
    """Create the app, fill it with demo data through the real /ingest, serve /dev."""
    base = os.environ.get("TEST_DATABASE_URL", "")
    if not base:
        sys.exit("TEST_DATABASE_URL is not set: run this through tools/with_pg.sh")
    admin = connect(base)
    admin.execute("DROP SCHEMA IF EXISTS dashboard_dev CASCADE")
    admin.execute("CREATE SCHEMA dashboard_dev")
    admin.close()
    url = base + ("&" if "?" in base else "?") + "options=-csearch_path%3Ddashboard_dev"
    settings = Settings(bot_token=FAKE_TOKEN, session_secret=b"d" * 40, allowed_tg_ids=frozenset({FAKE_USER}),
                        database_url=url, tz=ZoneInfo("UTC"), init_data_max_age_s=86400)
    app = create_app(settings)
    key = auth.new_ingest_key()
    conn = connect(url)
    conn.execute("INSERT INTO ingest_keys(name, key_hash) VALUES ('dev', %s)", (auth.sha256_hex(key),))
    conn.close()
    rng, today = random.Random(1), date.today()
    rows = [r for i in range(1, 91) for r in demo_rows(today - timedelta(days=i), rng)]
    reply = TestClient(app).post("/ingest", json={"source": "demo", "rows": rows},
                                 headers={"Authorization": f"Bearer {key}"})
    assert reply.status_code == 200, reply.text

    @app.get("/dev")
    def dev_page() -> HTMLResponse:
        stub = ("<script>window.Telegram = {WebApp: {initData: %r, ready() {}, expand() {}}};</script>"
                % sign_init_data(FAKE_USER, int(time.time()), FAKE_TOKEN))
        html = (STATIC / "index.html").read_text(encoding="utf-8")
        return HTMLResponse(html.replace('<script src="https://telegram.org/js/telegram-web-app.js"></script>', stub))

    uvicorn.run(app, host="127.0.0.1", port=8765, log_level="warning")


if __name__ == "__main__":
    main()
```

## 9. Тесты

Подпись initData в тестах собрана вручную по описанию Telegram, независимо от кода проверки. Перед тем как верить тестам, один раз сломайте проверку подписи (например, замените условие на `if False:`): хотя бы один тест обязан упасть.

Тесты идут на настоящем PostgreSQL: `bash tools/with_pg.sh venv/bin/python -m pytest`. Каждый тест получает свою пустую схему `t_...` и удаляет её. Без `TEST_DATABASE_URL` тесты базы не пропускаются, а падают с понятным сообщением: зелёный прогон всегда означает, что база проверена.

### `tests/conftest.py`

```python
"""Shared fixtures: every test gets its own empty schema in the PostgreSQL of TEST_DATABASE_URL."""

from __future__ import annotations

import os
import uuid
from collections.abc import Callable, Iterator

import psycopg
import pytest


@pytest.fixture()
def new_db() -> Iterator[Callable[[], str]]:
    """A factory: each call makes a fresh empty schema and returns the database address that opens it."""
    base = os.environ.get("TEST_DATABASE_URL", "")
    if not base:
        pytest.fail("TEST_DATABASE_URL is not set: run the tests through tools/with_pg.sh", pytrace=False)
    schemas: list[str] = []
    with psycopg.connect(base, autocommit=True) as admin:

        def make() -> str:
            schema = "t_" + uuid.uuid4().hex[:10]
            admin.execute(f"CREATE SCHEMA {schema}")
            schemas.append(schema)
            sep = "&" if "?" in base else "?"
            return f"{base}{sep}options=-csearch_path%3D{schema}&application_name={schema}"

        try:
            yield make
        finally:  # close the sessions a test left open, or DROP SCHEMA waits for them forever
            for schema in schemas:
                admin.execute("SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = %s", (schema,))
                admin.execute(f"DROP SCHEMA {schema} CASCADE")


@pytest.fixture()
def pg_url(new_db: Callable[[], str]) -> str:
    """The address of one fresh empty schema."""
    return new_db()
```

### `tests/test_dashboard.py`

```python
"""Checks for the dashboard skeleton. initData is signed here by hand, following the Telegram documentation."""

from __future__ import annotations

import hashlib
import hmac
import json
import time
from concurrent.futures import ThreadPoolExecutor
from typing import Any
from urllib.parse import urlencode
from zoneinfo import ZoneInfo

import pytest
from fastapi.testclient import TestClient

from app import auth
from app.db import UTC_NOW, connect
from app.main import create_app
from app.settings import Settings, load_settings

BOT_TOKEN = "123456:TEST-TOKEN-NOT-REAL"
OWNER = 111
STRANGER = 222


def sign_init_data(user_id: int, auth_date: int, token: str = BOT_TOKEN, extra: dict[str, str] | None = None) -> str:
    """Build a signed initData string exactly as the documentation describes."""
    fields = {"auth_date": str(auth_date), "query_id": "AAH-test", "user": json.dumps({"id": user_id, "first_name": "Test"}),
              **(extra or {})}
    check_string = "\n".join(sorted(f"{k}={v}" for k, v in fields.items()))
    secret = hmac.new(b"WebAppData", token.encode(), hashlib.sha256).digest()
    fields["hash"] = hmac.new(secret, check_string.encode(), hashlib.sha256).hexdigest()
    return urlencode(fields)


@pytest.fixture()
def env(pg_url: str) -> tuple[TestClient, Settings]:
    settings = Settings(bot_token=BOT_TOKEN, session_secret=b"s" * 40, allowed_tg_ids=frozenset({OWNER}),
                        database_url=pg_url, tz=ZoneInfo("UTC"))
    app = create_app(settings)
    return TestClient(app), settings


def login(client: TestClient, user_id: int = OWNER) -> str:
    r = client.post("/api/login", json={"init_data": sign_init_data(user_id, int(time.time()))})
    assert r.status_code == 200, r.text
    return str(r.json()["token"])


def make_key(settings: Settings, name: str = "test") -> str:
    key = auth.new_ingest_key()
    conn = connect(settings.database_url)
    conn.execute("INSERT INTO ingest_keys(name, key_hash) VALUES (%s, %s)", (name, auth.sha256_hex(key)))
    conn.close()
    return key


def test_valid_init_data_accepted() -> None:
    now = int(time.time())
    user = auth.validate_init_data(sign_init_data(OWNER, now), BOT_TOKEN, now)
    assert user["id"] == OWNER


def test_signature_field_stays_in_check_string() -> None:
    now = int(time.time())
    data = sign_init_data(OWNER, now, extra={"signature": "abc_DEF-123"})
    assert auth.validate_init_data(data, BOT_TOKEN, now)["id"] == OWNER


@pytest.mark.parametrize("mutate", ["token", "tamper_user", "no_hash", "expired", "future", "empty", "duplicate"])
def test_bad_init_data_refused(mutate: str) -> None:
    now = int(time.time())
    data = sign_init_data(OWNER, now)
    token = BOT_TOKEN
    if mutate == "token":
        token = "999:OTHER"
    elif mutate == "tamper_user":
        data = data.replace("%22id%22%3A+111", "%22id%22%3A+222")
        assert "222" in data
    elif mutate == "no_hash":
        data = "&".join(p for p in data.split("&") if not p.startswith("hash="))
    elif mutate == "expired":
        data = sign_init_data(OWNER, now - 3600)
    elif mutate == "future":
        data = sign_init_data(OWNER, now + 3600)
    elif mutate == "empty":
        data = ""
    elif mutate == "duplicate":
        data = data + "&auth_date=1"
    with pytest.raises(auth.InitDataError):
        auth.validate_init_data(data, token, now)


def test_login_flow_and_allowlist(env: tuple[TestClient, Settings]) -> None:
    client, _ = env
    assert client.get("/api/summary").status_code == 401  # no token
    token = login(client)
    assert client.get("/api/summary", headers={"Authorization": f"Bearer {token}"}).status_code == 200
    stranger = client.post("/api/login", json={"init_data": sign_init_data(STRANGER, int(time.time()))})
    assert stranger.status_code == 403  # genuine Telegram signature, but not on the allowlist
    forged = client.post("/api/login", json={"init_data": sign_init_data(OWNER, int(time.time()), token="1:x")})
    assert forged.status_code == 401


def test_revoked_user_loses_access_at_once(env: tuple[TestClient, Settings]) -> None:
    client, settings = env
    token = login(client)
    conn = connect(settings.database_url)
    conn.execute(f"UPDATE allowed_users SET revoked_at={UTC_NOW} WHERE tg_id=%s", (OWNER,))
    conn.close()
    assert client.get("/api/summary", headers={"Authorization": f"Bearer {token}"}).status_code == 403


def test_bad_session_tokens_refused(env: tuple[TestClient, Settings]) -> None:
    client, settings = env
    now = time.time()
    good = auth.make_session(settings.session_secret, OWNER, int(now) + 100)
    assert auth.read_session(settings.session_secret, good, now) == OWNER
    assert auth.read_session(settings.session_secret, good, now + 1000) is None  # expired
    flipped = good[:-1] + ("1" if good[-1] == "0" else "0")  # always a different last character
    assert auth.read_session(settings.session_secret, flipped, now) is None  # tampered
    assert auth.read_session(b"x" * 40, good, now) is None  # other secret
    assert auth.read_session(settings.session_secret, "garbage", now) is None


def test_ingest_needs_a_known_key(env: tuple[TestClient, Settings]) -> None:
    client, settings = env
    body: dict[str, Any] = {"source": "test", "rows": [{"key": "sales.deals", "day": "2020-01-01", "value": 3}]}
    assert client.post("/ingest", json=body).status_code == 401
    assert client.post("/ingest", json=body, headers={"Authorization": "Bearer nope"}).status_code == 401
    key = make_key(settings)
    day = time.strftime("%Y-%m-%d", time.gmtime(time.time() - 86400 * 3))
    body["rows"][0]["day"] = day
    ok = client.post("/ingest", json=body, headers={"Authorization": f"Bearer {key}"})
    assert ok.status_code == 200 and ok.json() == {"stored": 1}
    conn = connect(settings.database_url)
    stored = conn.execute("SELECT key_hash FROM ingest_keys").fetchone()["key_hash"]
    assert stored == auth.sha256_hex(key) and key not in stored  # only the hash is kept


def test_key_stamps_are_utc(pg_url: str) -> None:
    settings = Settings(bot_token=BOT_TOKEN, session_secret=b"s" * 40, allowed_tg_ids=frozenset({OWNER}),
                        database_url=pg_url, tz=ZoneInfo("Asia/Tokyo"))
    app = create_app(settings)
    app.state.clock = lambda: 1_790_730_000.0  # 2026-09-30 01:00:00 UTC
    headers = {"Authorization": f"Bearer {make_key(settings)}"}
    assert TestClient(app).post("/ingest", json={"source": "t", "rows": []}, headers=headers).status_code == 200
    conn = connect(pg_url)
    assert conn.execute("SELECT last_used_at AS at FROM ingest_keys").fetchone() == {"at": "2026-09-30 01:00:00"}
    conn.close()


def test_ingest_is_idempotent_and_validated(env: tuple[TestClient, Settings]) -> None:
    client, settings = env
    h = {"Authorization": f"Bearer {make_key(settings)}"}
    day = time.strftime("%Y-%m-%d", time.gmtime(time.time() - 86400))

    def push(rows: list[dict[str, object]]) -> int:
        return client.post("/ingest", json={"source": "t", "rows": rows}, headers=h).status_code

    assert push([{"key": "sales.deals", "day": day, "value": 3}]) == 200
    assert push([{"key": "sales.deals", "day": day, "value": 5}]) == 200  # same day again: replaced
    conn = connect(settings.database_url)
    rows = conn.execute("SELECT value FROM metric_values WHERE key='sales.deals'").fetchall()
    assert [r["value"] for r in rows] == [5.0]
    assert push([{"key": "sales.nope", "day": day, "value": 1}]) == 422  # unknown metric
    assert push([{"key": "sales.deals", "day": "2999-01-01", "value": 1}]) == 422  # future day
    assert push([{"key": "sales.deals", "day": "2020-02-30", "value": 1}]) == 422  # not a date
    assert push([{"key": "sales.deals", "day": day, "value": -1}]) == 422  # negative on a sum metric
    assert push([{"key": "finance.cash_balance", "day": day, "value": -50}]) == 200  # a balance may be negative
    assert client.post("/ingest", json={"source": "t", "rows": [{"key": "sales.deals", "day": day, "value": "NaN"}]},
                       headers=h).status_code == 422
    assert conn.execute("SELECT COUNT(*) AS n FROM ingest_log").fetchone()["n"] == 3


def test_summary_and_department_numbers(env: tuple[TestClient, Settings]) -> None:
    client, settings = env
    h = {"Authorization": f"Bearer {make_key(settings)}"}
    today = time.time()
    rows: list[dict[str, object]] = []
    for i in range(1, 15):  # 14 full days back from yesterday: 7 current + 7 previous
        day = time.strftime("%Y-%m-%d", time.gmtime(today - 86400 * i))
        current = i <= 7
        rows += [{"key": "marketing.leads", "day": day, "value": 20 if current else 10},
                 {"key": "marketing.spend", "day": day, "value": 1000},
                 {"key": "sales.deals", "day": day, "value": 2},
                 {"key": "sales.revenue", "day": day, "value": 500},
                 {"key": "finance.income", "day": day, "value": 500},
                 {"key": "finance.expenses", "day": day, "value": 300},
                 {"key": "finance.cash_balance", "day": day, "value": 10000 + (100 - i)},
                 {"key": "marketing.leads", "day": day, "value": 12, "dim": "telegram"}]
    assert client.post("/ingest", json={"source": "t", "rows": rows}, headers=h).status_code == 200
    s = {"Authorization": f"Bearer {login(client)}"}
    cards = {c["key"]: c for c in client.get("/api/summary?days=7", headers=s).json()["cards"]}
    assert cards["marketing.leads"]["value"] == 140 and cards["marketing.leads"]["prev"] == 70
    assert cards["marketing.leads"]["delta_pct"] == 100.0
    assert cards["marketing.cost_per_lead"]["value"] == pytest.approx(7000 / 140)  # ratio of totals, not of daily ratios
    assert cards["finance.profit"]["value"] == 7 * 200
    assert cards["finance.cash_balance"]["value"] == 10000 + 99  # the last day of the window (yesterday), not a sum
    dep = client.get("/api/department/marketing?days=7", headers=s).json()
    assert dep["breakdown"]["marketing.leads"] == [{"dim": "telegram", "value": 84.0}]
    assert len(dep["series"]["marketing.leads"]) == 7
    assert client.get("/api/department/nope", headers=s).status_code == 404
    assert client.get("/api/summary?days=5", headers=s).status_code == 422


def test_missing_data_is_null_not_zero(env: tuple[TestClient, Settings]) -> None:
    client, _ = env
    s = {"Authorization": f"Bearer {login(client)}"}
    body = client.get("/api/summary?days=7", headers=s).json()
    assert all(c["value"] is None and c["delta_pct"] is None for c in body["cards"])
    assert all(p["value"] is None for p in body["chart"]["points"])


def test_validation_errors_do_not_echo_input(env: tuple[TestClient, Settings]) -> None:
    client, _ = env
    r = client.post("/api/login", json={"init_data": "", "secret_marker": "LEAK-ME"})
    assert r.status_code == 422 and "LEAK-ME" not in r.text and "input" not in r.text


def test_index_and_headers(env: tuple[TestClient, Settings]) -> None:
    client, _ = env
    assert client.get("/healthz").json() == {"ok": True}
    assert "Cache-Control" in client.get("/").headers
    assert client.get("/api/summary").headers["cache-control"] == "no-store"


def test_database_url_is_required_and_never_shown() -> None:
    full = {"BOT_TOKEN": BOT_TOKEN, "ALLOWED_TG_IDS": "111", "SESSION_SECRET": "s" * 40,
            "DATABASE_URL": "postgresql://dashboard:SECRET-PW@127.0.0.1:5432/dashboard"}
    assert "SECRET-PW" not in repr(load_settings(full))
    with pytest.raises(RuntimeError, match="missing settings: DATABASE_URL"):
        load_settings({**full, "DATABASE_URL": " "})
    with pytest.raises(RuntimeError, match="must start with postgresql://") as other:
        load_settings({**full, "DATABASE_URL": "mysql://u:SECRET-PW@h/db"})
    with pytest.raises(RuntimeError, match="not a valid PostgreSQL address") as broken:
        connect("postgresql://dashboard:SECRET%PW@127.0.0.1/dashboard")  # the driver quotes the bad part of the address
    assert "SECRET" not in str(other.value) + str(broken.value)


def test_storage_precision_large_ids_and_rollback(env: tuple[TestClient, Settings]) -> None:
    client, settings = env
    big_id = 5_000_000_000  # a real Telegram id can be this large: a 4-byte INTEGER would overflow
    conn = connect(settings.database_url)
    conn.execute("INSERT INTO allowed_users(tg_id) VALUES (%s)", (big_id,))
    assert client.post("/api/login", json={"init_data": sign_init_data(big_id, int(time.time()))}).status_code == 200
    h = {"Authorization": f"Bearer {make_key(settings)}"}
    row = {"key": "sales.revenue", "day": time.strftime("%Y-%m-%d", time.gmtime(time.time() - 86400)), "value": 1234567.891}
    assert client.post("/ingest", json={"source": "t", "rows": [{**row, "dim": "сайт"}, row]}, headers=h).status_code == 200
    assert client.post("/ingest", json={"source": "t", "rows": [{**row, "dim": "a\x00b"}]}, headers=h).status_code == 422
    query = "SELECT dim, value, updated_at FROM metric_values WHERE key='sales.revenue' ORDER BY dim"
    stored = conn.execute(query).fetchall()
    assert [(r["dim"], r["value"]) for r in stored] == [("", 1234567.891), ("сайт", 1234567.891)]  # not cut to 4 bytes
    assert len(stored[0]["updated_at"]) == 19  # 'YYYY-MM-DD HH:MM:SS'
    with pytest.raises(RuntimeError, match="boom"):
        with conn.transaction():
            conn.execute("UPDATE metric_values SET value=0")
            raise RuntimeError("boom")
    assert conn.execute(query).fetchall() == stored  # rolled back, and the connection still works
    conn.close()


def test_two_collectors_pushing_the_same_days_do_not_deadlock(env: tuple[TestClient, Settings]) -> None:
    client, settings = env
    h = {"Authorization": f"Bearer {make_key(settings)}"}
    days = [time.strftime("%Y-%m-%d", time.gmtime(time.time() - 86400 * i)) for i in range(1, 301)]
    rows = [{"key": k, "day": d, "value": 1} for d in days for k in ("sales.deals", "sales.revenue", "marketing.leads")]

    def push(batch: list[dict[str, object]]) -> int:
        return client.post("/ingest", json={"source": "t", "rows": batch}, headers=h).status_code

    with ThreadPoolExecutor(4) as pool:
        assert set(pool.map(push, [rows, rows[::-1]] * 6)) == {200}
```

### `tests/test_bot.py`

```python
"""The bot answers allowlisted people with a Mini App button and everyone else with a refusal (no network)."""

from __future__ import annotations

from typing import Any

import pytest

from bot import bot as bot_module

URL = "https://dashboard.example.com/"


@pytest.fixture()
def sent(monkeypatch: pytest.MonkeyPatch) -> list[tuple[str, dict[str, Any]]]:
    calls: list[tuple[str, dict[str, Any]]] = []
    monkeypatch.setattr(bot_module, "call", lambda token, method, body, timeout=40: calls.append((method, body)))
    return calls


def update(user_id: int, chat_type: str = "private") -> dict[str, Any]:
    return {"update_id": 1, "message": {"chat": {"id": user_id, "type": chat_type}, "from": {"id": user_id},
                                        "text": "/start"}}


def test_allowed_user_gets_web_app_button(sent: list[tuple[str, dict[str, Any]]]) -> None:
    bot_module.handle("t", update(111), frozenset({111}), URL)
    method, body = sent[0]
    button = body["reply_markup"]["inline_keyboard"][0][0]
    assert method == "sendMessage" and button["web_app"] == {"url": URL}


def test_stranger_is_refused_and_groups_ignored(sent: list[tuple[str, dict[str, Any]]]) -> None:
    bot_module.handle("t", update(222), frozenset({111}), URL)
    assert sent[0][1]["text"] == bot_module.NO_ACCESS and "reply_markup" not in sent[0][1]
    bot_module.handle("t", update(111, chat_type="group"), frozenset({111}), URL)
    assert len(sent) == 1


def test_menu_button_is_a_web_app(sent: list[tuple[str, dict[str, Any]]]) -> None:
    bot_module.set_menu_buttons("t", frozenset({111}), URL)
    method, body = sent[0]
    assert method == "setChatMenuButton" and body["chat_id"] == 111
    assert body["menu_button"]["type"] == "web_app" and body["menu_button"]["web_app"]["url"] == URL
```

### `tests/test_deploy.py`

Проверяет серверные скрипты из `deploy/` на временной базе. Папки `/etc`, `/opt`, права root и systemd в нём подставные, поэтому тест безопасен на любом компьютере.

```python
"""The server scripts of deploy/ in a sandbox: a real PostgreSQL, but /etc, /opt, root and systemd are replaced."""

from __future__ import annotations

import os
import shutil
import subprocess
import tempfile
from collections.abc import Iterator
from pathlib import Path

import psycopg
import pytest
from psycopg import conninfo

ROOT = Path(__file__).resolve().parent.parent
# Commands that need root or systemd. «runuser -u NAME -- command» runs the command as the PostgreSQL role NAME.
FAKES = {
    "id": "echo 0",
    "chown": "exit 0",
    "flock": "exit 0",
    "sleep": "exit 0",
    "tac": "exec sed '1!G;h;$!d' \"$@\"",
    "runuser": 'user="$2"; shift 3; PGUSER="$user" exec "$@"',
    "systemctl": """
last="${*: -1}"
case "$last" in *.*) unit="$SANDBOX/active/$last" ;; *) unit="$SANDBOX/active/$last.service" ;; esac
case "$1" in
  start) [ -e "$SANDBOX/etc/systemd/system/${unit##*/}.d/zz-dashboard-move.conf" ] || touch "$unit" ;;  # held units do not start
  stop) rm -f "$unit" ;;
  show) echo 77 ;;
  is-active)
    if [ -e "$unit" ]; then answer=active; else answer=inactive; fi
    [ "$2" = --quiet ] || echo "$answer"
    [ "$answer" = active ] ;;
esac""",
}
# create_db.sh logs in over 127.0.0.1; the throwaway server has only a socket, so psql loses -h and -p here.
NO_NETWORK = 'a=(); while [ $# -gt 0 ]; do case "$1" in -h|-p) shift 2 ;; *) a+=("$1"); shift ;; esac; done; set -- "${a[@]}"'


class Server:
    """A folder that plays the server's root, and a PATH where the dangerous commands are replaced."""

    def __init__(self, root: Path, base: str) -> None:
        self.root, self.base = root, base
        self.address = conninfo.conninfo_to_dict(base)
        bin_dir = root / "bin"
        for folder in (bin_dir, root / "active", root / "etc/dashboard", root / "opt", root / "root", root / "var/tmp"):
            folder.mkdir(parents=True)
        for name, body in FAKES.items():
            self.script(bin_dir / name, body)
        real = Path(os.environ["PG_BIN"])
        for name in ("psql", "createdb", "dropdb", "pg_restore", "pg_dump"):  # always the throwaway server
            self.script(bin_dir / name, f'export PGHOST="{self.address["host"]}"\n{NO_NETWORK if name == "psql" else ""}\n'
                                        f'exec "{real / name}" "$@"')
        self.env = {**os.environ, "PATH": f"{bin_dir}:{os.environ['PATH']}", "SANDBOX": str(root)}

    @staticmethod
    def script(path: Path, body: str) -> None:
        path.write_text(f"#!/usr/bin/env bash\n{body}\n", encoding="utf-8")
        path.chmod(0o755)

    def run(self, name: str, *args: str) -> subprocess.CompletedProcess[str]:
        """Run a script of deploy/ with every absolute server path moved into the sandbox."""
        text = (ROOT / "deploy" / name).read_text(encoding="utf-8")
        for top in ("/etc/", "/opt/", "/root/", "/var/", "/proc/"):
            text = text.replace(top, f"{self.root}{top}")
        path = self.root / name
        path.write_text(text, encoding="utf-8")
        return subprocess.run(["bash", str(path), *args], env=self.env, capture_output=True, text=True, timeout=120)

    def sql(self, query: str, db: str = "postgres") -> list[tuple[object, ...]]:
        with psycopg.connect(conninfo.make_conninfo(self.base, dbname=db), autocommit=True) as conn:
            cur = conn.execute(query)
            return cur.fetchall() if cur.description else []

    def databases(self) -> set[object]:
        return {r[0] for r in self.sql("SELECT datname FROM pg_database")}


@pytest.fixture()
def server() -> Iterator[Server]:
    base = os.environ.get("TEST_DATABASE_URL", "")
    if not base or not os.environ.get("PG_BIN"):
        pytest.fail("run the tests through tools/with_pg.sh", pytrace=False)
    root = Path(tempfile.mkdtemp(prefix="dash", dir="/tmp")).resolve()  # short: a unix socket path has a length limit
    made = Server(root, base)
    names = "SELECT datname FROM pg_database WHERE datname LIKE 'dashboard%' UNION SELECT rolname FROM pg_roles WHERE rolname='dashboard'"
    assert made.sql(names) == [], "not a throwaway PostgreSQL"
    try:
        yield made
    finally:
        for name in made.databases():
            if str(name).startswith("dashboard"):
                made.sql(f'DROP DATABASE "{name}" WITH (FORCE)')
        made.sql("DROP ROLE IF EXISTS dashboard")
        shutil.rmtree(root)


def settings(server: Server) -> Path:
    path = server.root / "etc/dashboard/backend.env"
    path.write_text("BOT_TOKEN=1:x\nCURRENCY=₽\n", encoding="utf-8")
    return path


def test_create_db_makes_its_own_role_and_database(server: Server) -> None:
    env_file = settings(server)
    done = server.run("create_db.sh")
    assert done.returncode == 0, done.stderr
    lines = env_file.read_text(encoding="utf-8").splitlines()
    assert lines[:2] == ["BOT_TOKEN=1:x", "CURRENCY=₽"] and lines[2].startswith("DATABASE_URL=postgresql://dashboard:")
    password = lines[2].split(":")[2].split("@")[0]
    assert env_file.stat().st_mode & 0o777 == 0o600 and len(password) == 48
    assert password not in done.stdout + done.stderr
    assert server.sql("SELECT rolsuper, rolcreatedb, rolcreaterole FROM pg_roles WHERE rolname='dashboard'") == [(False,) * 3]
    assert server.run("create_db.sh").returncode == 0 and env_file.read_text(encoding="utf-8").splitlines() == lines  # repeat
    before = server.sql("SELECT rolpassword FROM pg_authid WHERE rolname='dashboard'")
    changed = server.run("create_db.sh", "--new-password")
    assert changed.returncode == 0, changed.stderr
    assert password not in env_file.read_text(encoding="utf-8")
    assert server.sql("SELECT rolpassword FROM pg_authid WHERE rolname='dashboard'") != before
    assert [p.name for p in env_file.parent.iterdir()] == ["backend.env"]  # no temporary files with the password


@pytest.mark.parametrize("taken", ["CREATE ROLE dashboard LOGIN PASSWORD 'theirs'", "CREATE DATABASE dashboard"])
def test_create_db_never_touches_a_foreign_role_or_database(server: Server, taken: str) -> None:
    env_file = settings(server)
    server.sql(taken)
    state = ("SELECT (SELECT rolpassword FROM pg_authid WHERE rolname='dashboard'), "
             "(SELECT datacl::text FROM pg_database WHERE datname='dashboard'), "
             "(SELECT count(*) FROM pg_roles WHERE rolname='dashboard'), (SELECT count(*) FROM pg_database WHERE datname='dashboard')")
    before = server.sql(state)
    done = server.run("create_db.sh")
    assert done.returncode != 0 and "STOP" in done.stderr
    assert server.sql(state) == before and "DATABASE_URL" not in env_file.read_text(encoding="utf-8")
    assert server.run("create_db.sh", "--new-password").returncode != 0 and server.sql(state) == before


def test_create_db_undoes_its_own_half_done_work(server: Server) -> None:
    settings(server)
    server.script(server.root / "bin/mv", "exit 1")  # a failure after the role and the database were made
    assert server.run("create_db.sh").returncode != 0
    assert "dashboard" not in server.databases() and server.sql("SELECT 1 FROM pg_roles WHERE rolname='dashboard'") == []


def test_a_failed_new_password_leaves_the_old_one_working(server: Server) -> None:
    env_file = settings(server)
    assert server.run("create_db.sh").returncode == 0
    text = env_file.read_text(encoding="utf-8")
    verifier = "SELECT rolpassword FROM pg_authid WHERE rolname='dashboard'"
    before = server.sql(verifier)
    psql = (server.root / "bin/psql").read_text(encoding="utf-8")
    for name, body in (("mv", "exit 1"), ("chown", "exit 1"),  # the settings file cannot be written
                       ("psql", psql.replace("exec ", '[ "$PGUSER" != dashboard ] || exit 2\nexec '))):  # no login over the socket
        real = (server.root / "bin" / name).read_text(encoding="utf-8") if (server.root / "bin" / name).exists() else None
        server.script(server.root / "bin" / name, body)
        failed = server.run("create_db.sh", "--new-password")
        assert failed.returncode != 0 and ("old password" in failed.stderr) == (name == "mv")  # the others stop before any change
        assert server.sql(verifier) == before and env_file.read_text(encoding="utf-8") == text, name
        (server.root / "bin" / name).unlink()
        if real is not None:
            server.script(server.root / "bin" / name, real)
    server.sql("ALTER DATABASE dashboard OWNER TO postgres")  # somebody else's database behind the same name
    refused = server.run("create_db.sh", "--new-password")
    assert "nothing proves" in refused.stderr and server.sql(verifier) == before


def test_restore_check_uses_its_own_database_and_stops_on_errors(server: Server) -> None:
    settings(server)
    assert server.run("create_db.sh").returncode == 0
    server.sql("CREATE TABLE metric_values (value float8); INSERT INTO metric_values VALUES (0.5), (2);"
               "CREATE TABLE allowed_users (revoked_at text); CREATE TABLE ingest_keys (revoked_at text)", "dashboard")
    dump = server.root / "copy.dump"
    subprocess.run([str(server.root / "bin/pg_dump"), "-U", "postgres", "-Fc", "-f", str(dump), "dashboard"], check=True)
    server.sql("CREATE DATABASE dashboard_theirs")
    before = server.databases()
    good = server.run("restore_check.sh", str(dump))
    assert good.returncode == 0 and "restore ok" in good.stdout, good.stderr
    server.sql("INSERT INTO metric_values VALUES (1)", "dashboard")
    assert server.run("restore_check.sh", str(dump)).returncode == 1  # different numbers
    dump.write_bytes(dump.read_bytes()[:-40])
    broken = server.run("restore_check.sh", str(dump))
    assert broken.returncode != 0 and "restored:" not in broken.stdout  # stopped at the error, compared nothing
    server.script(server.root / "bin/createdb", "echo 'already exists' >&2; exit 1")
    server.script(server.root / "bin/dropdb", 'echo "$@" >>"$SANDBOX/dropped"')
    assert server.run("restore_check.sh", str(dump)).returncode != 0
    assert not (server.root / "dropped").exists()  # what this run did not create, it does not drop
    assert server.databases() == before
```

## 10. Деплой: службы и HTTPS

Нужны: сервер на Linux с systemd, домен с записью A на адрес сервера, открытые порты 80 и 443. Выполняйте только после «да» владельца.

**Что должно быть на сервере**

```bash
sudo apt update && sudo apt install -y python3-venv rsync curl
python3 -c 'import sys; print(sys.version); sys.exit(sys.version_info < (3, 12))' || echo "STOP: Python 3.12+ is needed"
```

В Ubuntu 24.04 и новее Python подходит. В Ubuntu 22.04 системный Python старше (3.10). Если рядом уже стоит Python 3.12 (`python3.12 --version`, нужен и его пакет `python3.12-venv`), создавайте окружение им: в команде ниже `sudo python3.12 -m venv venv` вместо `sudo python3 -m venv venv`. Больше ничего не меняется: зависимости и службы берут Python из `venv`. Если Python 3.12 нет, остановитесь и решите с владельцем, обновлять ли сервер. Системный Python не подменяйте.

**Пользователь, код, окружение**

```bash
sudo useradd --system --home /opt/dashboard --shell /usr/sbin/nologin dashboard
sudo mkdir -p /opt/dashboard /etc/dashboard
```

Команда выкладки (из папки проекта). Она не переносит ничего скрытого (`.env`, `.git`), файлы настроек, ключи, базы и дампы, а всё перенесённое принадлежит root:

```bash
sudo rsync -a --chown=root:root --chmod=D755,F644 --exclude='.*' --exclude='*.env' --exclude='*.key' --exclude='*.pem' \
  --exclude='*.db*' --exclude='*.sqlite*' --exclude='*.dump*' --exclude=venv --exclude=__pycache__ ./ /opt/dashboard/
cd /opt/dashboard && sudo python3 -m venv venv && sudo venv/bin/python -m pip install -r requirements.txt
```

Код принадлежит root и доступен службе только на чтение. Данные лежат в PostgreSQL на этом же сервере, резервные копии – в `/var/lib/dashboard/backup`.

**Файлы настроек** (создать пустыми, заполнять на сервере, не через чат). Команда для **новой** установки: на заполненных файлах её не повторяйте, она их очистит.

```bash
sudo install -m 600 -o dashboard -g dashboard /dev/null /etc/dashboard/backend.env    # holds the database password
for f in bot collector; do
  sudo install -m 640 -o root -g dashboard /dev/null /etc/dashboard/$f.env
done
```

| Файл | Что внутри |
|---|---|
| `backend.env` | `BOT_TOKEN`, `ALLOWED_TG_IDS`, `SESSION_SECRET`, `BUSINESS_TZ`, `CURRENCY`; строку `DATABASE_URL` допишет `create_db.sh` |
| `bot.env` | `BOT_TOKEN`, `ALLOWED_TG_IDS`, `PUBLIC_URL=https://<домен>` |
| `collector.env` | `INGEST_URL=http://127.0.0.1:8000`, `INGEST_KEY`, `BUSINESS_TZ` |

`SESSION_SECRET` создают так: `python3 -c "import secrets; print(secrets.token_urlsafe(32))"`. Не выводите значения на экран и в логи.

**PostgreSQL.** Поставьте PostgreSQL 17 на этот же сервер: команды – в `postgres.md`, раздел 2. Затем создайте роль и базу:

```bash
sudo bash /opt/dashboard/deploy/create_db.sh
```

Скрипт работает только с кластером `17/main`. Если в нём уже есть роль или база `dashboard`, он останавливается и ничего не меняет. Пароль базы создаётся на месте, в PostgreSQL уходит только его проверочный код (SCRAM).

`deploy/create_db.sh`:

```bash
#!/usr/bin/env bash
# Create the dashboard's own role and database in the PostgreSQL cluster 17/main and write DATABASE_URL into backend.env.
#   sudo bash deploy/create_db.sh                  first setup; stops when the name «dashboard» is already taken
#   sudo bash deploy/create_db.sh --new-password   a new password for the role named in backend.env
# The password is generated here and never printed; PostgreSQL gets only its SCRAM verifier, not the password itself.
set -euo pipefail

env_file=/etc/dashboard/backend.env
export PGCLUSTER=17/main  # every PostgreSQL command below talks to this cluster, whatever else runs on the server
unset PGHOST PGHOSTADDR PGPORT PGUSER PGDATABASE PGSERVICE PGPASSWORD PGOPTIONS

stop() { echo "STOP: $1" >&2; exit 1; }
mode="${1:-create}"
if [[ "$mode" != create && "$mode" != --new-password ]]; then stop "unknown argument: $mode"; fi
if [[ "$(id -u)" -ne 0 ]]; then stop "run as root (sudo)"; fi
if [[ ! -f "$env_file" || -L "$env_file" ]]; then stop "no ordinary file $env_file: create the settings files first"; fi
if [[ "$mode" == create ]] && grep -q '^DATABASE_URL=.' "$env_file"; then
  echo "DATABASE_URL is already set in $env_file, nothing changed"
  exit 0
fi

cd /  # the system user postgres may have no access to the current folder
admin() { runuser -u postgres -- psql -X -q -At -v ON_ERROR_STOP=1 "$@"; }
port="$(admin -c 'SHOW port')" || stop "the PostgreSQL cluster $PGCLUSTER does not answer, look at pg_lsclusters"

if [[ "$mode" == create ]]; then
  taken="$(admin -c "SELECT 'role' FROM pg_roles WHERE rolname = 'dashboard'
                     UNION ALL SELECT 'database' FROM pg_database WHERE datname = 'dashboard'" | xargs)"
  if [[ -n "$taken" ]]; then
    stop "«dashboard» already exists in cluster $PGCLUSTER ($taken) and was not made by this run. Nothing changed (postgres.md, section 3)"
  fi
else
  if [[ "$(grep -c '^[[:space:]]*DATABASE_URL' "$env_file")" != 1 ]] \
    || ! grep -Eq "^DATABASE_URL=\"?postgresql://dashboard:[^@]+@127\.0\.0\.1:$port/dashboard\"?\$" "$env_file"; then
    stop "DATABASE_URL in $env_file is not the role «dashboard» on 127.0.0.1:$port. Nothing changed"
  fi
  # t: create_db.sh made this database; f: somebody else did; empty: it does not even belong to the role «dashboard».
  owned="$(admin -c "SELECT coalesce(shobj_description(d.oid, 'pg_database') LIKE 'dashboard: %', false) FROM pg_database d
                     JOIN pg_roles r ON r.oid = d.datdba WHERE d.datname = 'dashboard' AND r.rolname = 'dashboard' AND NOT r.rolsuper")"
fi

made_role="" made_db="" old_verifier="" finished=""
exec 9<"${env_file%/*}"
flock -n 9 || stop "another create_db.sh is running"
work="$(mktemp -d "$env_file.XXXXXX")"  # mode 700, next to the settings file
cleanup() {
  trap '' HUP INT TERM  # the way back is not interrupted either
  rm -rf "$work"
  if [[ -z "$finished" ]]; then  # undo only what this very run has created or changed
    if [[ -n "$old_verifier" ]]; then
      if admin <<<"ALTER ROLE dashboard PASSWORD '$old_verifier'"; then
        echo "the old password stays in force" >&2
      else
        echo "STOP: PostgreSQL does not answer and may have the new password. Start it and repeat --new-password at once" >&2
      fi
    fi
    if [[ -n "$made_db" ]]; then admin -c 'DROP DATABASE dashboard' || true; fi
    if [[ -n "$made_role" ]]; then admin -c 'DROP ROLE dashboard' || true; fi
  fi
}
trap cleanup EXIT

log_in() {  # with the password $1, the way the dashboard does it
  echo "127.0.0.1:$port:dashboard:dashboard:$1" >"$work/pgpass"
  chmod 600 "$work/pgpass"
  PGPASSFILE="$work/pgpass" psql -X -q -At -w -h 127.0.0.1 -p "$port" -U dashboard -d dashboard -c 'SELECT 1' >/dev/null 2>&1
}
socket_login() {  # backups, the digest and /alerts come over the local socket without a password
  runuser -u dashboard -- psql -X -q -At -w -d dashboard -c 'SELECT 1' >/dev/null \
    || stop "the local login without a password (peer, see pg_hba.conf) does not work, $env_file is unchanged"
}

if [[ "$mode" == --new-password ]]; then
  if [[ "$owned" == f ]] && log_in "$(sed -nE 's|^DATABASE_URL="?postgresql://dashboard:([^@]+)@.*|\1|p' "$env_file")"; then
    owned=t  # an installation without the mark: the working password in the settings is the proof
  fi
  if [[ "$owned" != t ]]; then stop "nothing proves that the role and the database «dashboard» are this dashboard's own. Nothing changed"; fi
  socket_login
fi

secret="$(python3 - <<'PY'
import base64, hashlib, hmac, secrets

password, salt = secrets.token_hex(24), secrets.token_bytes(16)
salted = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 4096)
stored = hashlib.sha256(hmac.digest(salted, b"Client Key", "sha256")).digest()
server = hmac.digest(salted, b"Server Key", "sha256")
salt64, stored64, server64 = (base64.b64encode(x).decode() for x in (salt, stored, server))
print(password, f"SCRAM-SHA-256$4096:{salt64}${stored64}:{server64}")
PY
)"
password="${secret%% *}"
verifier="${secret#* }"

# The new settings file is ready before anything changes in PostgreSQL: at the end it only takes the place of the old one.
{
  awk '!/^DATABASE_URL=/' "$env_file"
  echo "DATABASE_URL=postgresql://dashboard:$password@127.0.0.1:$port/dashboard"
} >"$work/env"
chown dashboard:dashboard "$work/env"
chmod 600 "$work/env"

if [[ "$mode" == create ]]; then
  # CREATE fails when the name appeared a moment ago, so another role or database is never changed.
  admin <<<"CREATE ROLE dashboard LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS PASSWORD '$verifier'"
  made_role=yes
  admin -c "CREATE DATABASE dashboard OWNER dashboard TEMPLATE template0 ENCODING 'UTF8' LOCALE_PROVIDER builtin BUILTIN_LOCALE 'C.UTF-8'"
  made_db=yes
  admin -c 'REVOKE ALL ON DATABASE dashboard FROM PUBLIC' \
        -c "COMMENT ON DATABASE dashboard IS 'dashboard: made by create_db.sh'"  # move_sqlite.sh works only with this mark
else
  old_verifier="$(admin -c "SELECT rolpassword FROM pg_authid WHERE rolname = 'dashboard'")"
  if [[ -z "$old_verifier" ]]; then stop "the role «dashboard» has no password. Nothing changed"; fi
  admin <<<"ALTER ROLE dashboard PASSWORD '$verifier'"
fi

log_in "$password" || stop "the login with the new password failed, $env_file is unchanged"
socket_login
trap '' HUP INT TERM  # the role and the file change together or not at all
mv "$work/env" "$env_file"
finished=yes
echo "done: database «dashboard», cluster $PGCLUSTER, 127.0.0.1:$port; DATABASE_URL is written to $env_file"
```

Таблицы создаст само приложение при первом запуске. Что делает каждая настройка и как проверить, что база закрыта снаружи, – в `postgres.md`, разделы 2 и 3.

Проверку резервной копии (когда запускать – в `postgres.md`, раздел 5) делает второй скрипт.

`deploy/restore_check.sh`:

```bash
#!/usr/bin/env bash
# Prove that a backup can be restored: load it into a new database with a unique name, compare it with the working one,
# drop it.     sudo bash /opt/dashboard/deploy/restore_check.sh [copy.dump]
set -euo pipefail

export PGCLUSTER=17/main  # the dashboard's cluster, whatever else runs on the server
unset PGHOST PGHOSTADDR PGPORT PGUSER PGDATABASE PGSERVICE PGPASSWORD PGOPTIONS

dump="${1:-/var/lib/dashboard/backup/dashboard.dump}"
if [[ "$(id -u)" -ne 0 ]]; then echo "STOP: run as root (sudo)" >&2; exit 1; fi
if [[ ! -s "$dump" ]]; then echo "STOP: no copy in $dump" >&2; exit 1; fi
exec 3<"$dump"
cd /

as_postgres() { runuser -u postgres -- "$@"; }
facts() {
  as_postgres psql -X -At -v ON_ERROR_STOP=1 -d "$1" -c "
    SELECT 'metric_values', count(*), sum(value::numeric) FROM metric_values
    UNION ALL SELECT 'allowed_users', count(*), count(revoked_at) FROM allowed_users
    UNION ALL SELECT 'ingest_keys', count(*), count(revoked_at) FROM ingest_keys"
}

check="dashboard_check_$(date -u +%Y%m%d%H%M%S)_$$"
as_postgres createdb --template=template0 --encoding=UTF8 --locale=C "$check"  # an error ends the script here
trap 'as_postgres dropdb "$check"' EXIT                                        # drops only the database made above
as_postgres pg_restore --no-owner --no-privileges --single-transaction --dbname="$check" <&3

working="$(facts dashboard)"
restored="$(facts "$check")"
printf 'working:\n%s\nrestored:\n%s\n' "$working" "$restored"
if [[ "$working" != "$restored" ]]; then
  echo "DIFFERENT: if the dashboard got new data after the copy, make a new copy and repeat" >&2
  exit 1
fi
echo "restore ok"
```

**Ключ для сборщика** (печатается один раз; сразу записать в `collector.env`):

```bash
sudo -u dashboard bash -c 'set -a; . /etc/dashboard/backend.env; set +a; cd /opt/dashboard && venv/bin/python -m app.keys create collector'
```

Список и отзыв: `... -m app.keys list`, `... -m app.keys revoke collector`.

**Службы**

```bash
sudo cp deploy/dashboard.service deploy/dashboard-bot.service deploy/dashboard-collector.service \
        deploy/dashboard-collector.timer deploy/dashboard-backup.service deploy/dashboard-backup.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now dashboard dashboard-bot dashboard-collector.timer dashboard-backup.timer
```

Файлы `deploy/*`:

`dashboard.service` (backend, слушает только `127.0.0.1:8000`):

```ini
[Unit]
Description=Business dashboard backend
After=network-online.target postgresql@17-main.service
Wants=network-online.target postgresql@17-main.service

[Service]
User=dashboard
Group=dashboard
WorkingDirectory=/opt/dashboard
EnvironmentFile=/etc/dashboard/backend.env
ExecStart=/opt/dashboard/venv/bin/python -m uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000 --proxy-headers --forwarded-allow-ips 127.0.0.1 --no-access-log
Restart=always
RestartSec=3
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

`dashboard-bot.service`:

```ini
[Unit]
Description=Business dashboard Telegram bot
After=network-online.target
Wants=network-online.target

[Service]
User=dashboard
Group=dashboard
WorkingDirectory=/opt/dashboard
EnvironmentFile=/etc/dashboard/bot.env
ExecStart=/opt/dashboard/venv/bin/python -m bot.bot
Restart=always
RestartSec=5
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

`dashboard-collector.service` и `dashboard-collector.timer` (раз в час, на 10-й минуте):

```ini
[Unit]
Description=Business dashboard collector (pushes daily numbers)
After=network-online.target dashboard.service
Wants=network-online.target

[Service]
Type=oneshot
User=dashboard
Group=dashboard
WorkingDirectory=/opt/dashboard
EnvironmentFile=/etc/dashboard/collector.env
ExecStart=/opt/dashboard/venv/bin/python collectors/push_example.py
TimeoutStartSec=600
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
```

```ini
[Unit]
Description=Run the dashboard collector every hour

[Timer]
OnCalendar=*-*-* *:10:00
Persistent=true

[Install]
WantedBy=timers.target
```

`dashboard-backup.service` и `dashboard-backup.timer` (копия базы программой `pg_dump` раз в сутки; как увезти её с сервера и проверить восстановление – в `postgres.md`, раздел 5):

```ini
[Unit]
Description=Business dashboard database backup (pg_dump, a consistent copy while the app runs)
After=postgresql@17-main.service

[Service]
Type=oneshot
User=dashboard
Group=dashboard
# The dashboard's own cluster, even when another PostgreSQL on this server listens on 5432
Environment=PGCLUSTER=17/main
# /var/lib/dashboard/backup is created for this user; copy its content off the server with your own tool
StateDirectory=dashboard dashboard/backup
StateDirectoryMode=0700
UMask=0077
# No password here: over the local socket PostgreSQL lets the system user «dashboard» in as the role «dashboard» (peer).
# Dump to a temporary name and rename only after success, so a failed run never replaces a good copy.
ExecStart=/usr/bin/pg_dump --format=custom --file=/var/lib/dashboard/backup/dashboard.dump.tmp dashboard
ExecStartPost=/bin/mv /var/lib/dashboard/backup/dashboard.dump.tmp /var/lib/dashboard/backup/dashboard.dump
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
```

```ini
[Unit]
Description=Daily dashboard database backup

[Timer]
OnCalendar=*-*-* 03:10:00
Persistent=true

[Install]
WantedBy=timers.target
```

**HTTPS через Caddy.** Caddy сам получает и продлевает сертификат, когда домен смотрит на сервер, а порты 80 и 443 открыты. Установите Caddy по инструкции с его сайта, замените `dashboard.example.com` на свой домен:

```caddyfile
dashboard.example.com {
	encode zstd gzip
	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		Referrer-Policy "no-referrer"
		-Server
	}
	# Collectors run on this machine and call 127.0.0.1:8000 directly, so the public site does not serve /ingest.
	@ingest path /ingest /ingest/*
	respond @ingest 404
	reverse_proxy 127.0.0.1:8000
}
```

```bash
sudo cp deploy/Caddyfile /etc/caddy/Caddyfile      # edit the domain first
sudo caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
```

**Кнопка меню бота** (после того, как адрес открывается):

```bash
sudo -u dashboard bash -c 'set -a; . /etc/dashboard/bot.env; set +a; cd /opt/dashboard && venv/bin/python -m bot.bot set-menu'
```

**Проверка с другого компьютера:**

```bash
curl -s https://<домен>/healthz                                  # {"ok":true}
curl -s -o /dev/null -w '%{http_code}\n' https://<домен>/ingest  # must be 404
curl -s -o /dev/null -w '%{http_code}\n' https://<домен>/api/summary   # must be 401
```

Затем владелец открывает бота с телефона, нажимает «Дашборд» и видит экран. Чужой аккаунт должен получить отказ.

**Обновление:** скопировать код (`rsync` как выше), `cd /opt/dashboard && sudo venv/bin/python -m pip install -r requirements.txt`, затем `sudo systemctl restart dashboard dashboard-bot`. Если менялись файлы `deploy/*.service`, сначала скопируйте их в `/etc/systemd/system/` и выполните `sudo systemctl daemon-reload`. Схема базы обновляется сама при старте.
