# 📋 Лабораторна робота №8 — інструкція для Матвія (друга половина, 50 %)

Привіт, Матвій! Першу половину ЛР8 (контейнеризація застосунку) вже зроблено.
Твоя частина — **production-інфраструктура**: Nginx як reverse proxy,
автоматичні резервні копії SQLite, логування та troubleshooting.

Мета — разом вийти на **високий рівень (10–12 балів)**.

---

## 0. Що вже готово (не переробляй)

| Файл | Що робить |
| :--- | :--- |
| `Dockerfile` | багатоетапна збірка: `builder` (venv) → `runtime` (`python:3.12-slim`), non-root uid 1001 |
| `.dockerignore` | не тягне в образ `.venv`, тести, БД, `.env`, звіти |
| `requirements.txt` / `requirements-dev.txt` | prod / prod + pytest |
| `app.py` | конфіг з env, `GET /health` (перевіряє SQLite), `ProxyFix` при `TRUST_PROXY=1` |
| `compose.yaml` | сервіс `app`, volume `shop-data`, healthcheck, `restart: unless-stopped`, ротація логів |
| `compose.override.yaml` | dev: `flask run --debug` + bind mount коду |
| `compose.prod.yaml` | prod: Gunicorn, `restart: always`, `read_only`, логи 20 МБ × 5 |
| `.env.example` | шаблон змінних середовища |
| `DOCKER.md` | документація Частини 1 (архітектура, env, команди, базовий troubleshooting) |

Перевір, що база працює (Docker Desktop має бути запущений):

```powershell
docker compose up --build
# http://localhost:5000/  → сайт
# http://localhost:5000/health → {"status":"ok",...}
docker compose ps        # app має бути (healthy)
docker compose down
```

> Якщо на твоєму ПК Docker ще не встановлено — постав Docker Desktop і
> увімкни WSL 2 (інсталятор запропонує сам).

---

## 1. Nginx як reverse proxy

### 1.1. Створи `nginx/default.conf`

```nginx
upstream flask_app {
    server app:5000;
    keepalive 32;
}

server {
    listen 80;
    server_name _;
    server_tokens off;

    client_max_body_size 8m;

    access_log /var/log/nginx/access.log;
    error_log  /var/log/nginx/error.log warn;

    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml image/svg+xml;
    gzip_min_length 1024;

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location /health {
        proxy_pass http://flask_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://flask_app;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection        "";

        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
        proxy_send_timeout    60s;
        proxy_buffering       on;
    }
}
```

### 1.2. Додай сервіс у `compose.prod.yaml`

Допиши в секцію `services:` (поряд з `app`):

```yaml
  nginx:
    image: nginx:1.27-alpine
    container_name: outerwear-shop-nginx
    restart: always
    depends_on:
      app:
        condition: service_healthy
    ports:
      - "${NGINX_PORT:-8080}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

І зміни в сервісі `app`:

```yaml
      TRUST_PROXY: ${TRUST_PROXY:-1}
```

(щоб Flask бачив справжню IP-адресу клієнта з `X-Forwarded-For`).

### 1.3. (Рекомендовано) закрий прямий доступ до app

Щоб у production застосунок був доступний лише через Nginx, заміни `ports`
сервісу `app` на локальний:

```yaml
    ports: !override
      - "127.0.0.1:${APP_PORT:-5000}:5000"
```

`!override` підтримується Docker Compose **2.24.4+**. Перевір версію:
`docker compose version`. Якщо версія старіша — просто не роби цей пункт
(для лаби достатньо, щоб Nginx працював на 8080).

### 1.4. Перевірка

```powershell
docker compose -f compose.yaml -f compose.prod.yaml up -d --build
docker compose -f compose.yaml -f compose.prod.yaml ps     # app healthy, nginx healthy
curl.exe -I http://localhost:8080/                        # 200 OK + заголовки безпеки
curl.exe http://localhost:8080/health                     # {"status":"ok",...}
curl.exe http://localhost:8080/api/v1/products | Select-Object -First 1
docker compose -f compose.yaml -f compose.prod.yaml logs nginx
```

**Скріншоти для звіту:** `docker compose ps`, відповідь `curl -I` з
`X-Frame-Options`, сторінка сайту на `http://localhost:8080/`.

---

## 2. Backup стратегія для SQLite

### 2.1. Навіщо окремий скрипт

Копіювати `db.sqlite` звичайним `cp` на працюючій базі **небезпечно** — можна
отримати пошкоджений файл. Використовуй online backup API Python
(`sqlite3.Connection.backup()`), як у ручній команді з `DOCKER.md`.

### 2.2. Створи `scripts/backup.py`

```python
#!/usr/bin/env python3
"""Резервне копіювання SQLite через online backup API + gzip + retention."""
import argparse
import gzip
import shutil
import sqlite3
import sys
import tempfile
import time
from datetime import datetime, timezone
from pathlib import Path


def make_backup(source: Path, dest_dir: Path, keep: int) -> Path:
    if not source.exists():
        sys.exit(f"[backup] database not found: {source}")

    dest_dir.mkdir(parents=True, exist_ok=True)
    stamp = datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%S")
    final_path = dest_dir / f"db-{stamp}.sqlite.gz"

    with tempfile.NamedTemporaryFile(
        suffix=".sqlite", dir=dest_dir, delete=False
    ) as tmp:
        tmp_path = Path(tmp.name)

    try:
        src = sqlite3.connect(f"file:{source}?mode=ro", uri=True, timeout=10)
        dst = sqlite3.connect(tmp_path, timeout=10)
        try:
            src.backup(dst)
            dst.commit()
            check = dst.execute("PRAGMA integrity_check;").fetchone()[0]
            if check != "ok":
                sys.exit(f"[backup] integrity check failed: {check}")
        finally:
            dst.close()
            src.close()

        with tmp_path.open("rb") as fin, gzip.open(final_path, "wb") as fout:
            shutil.copyfileobj(fin, fout)
    finally:
        tmp_path.unlink(missing_ok=True)

    backups = sorted(dest_dir.glob("db-*.sqlite.gz"))
    if keep > 0:
        for old in backups[:-keep]:
            old.unlink()
            print(f"[backup] removed old backup: {old.name}")

    print(f"[backup] created: {final_path} ({final_path.stat().st_size} bytes)")
    return final_path


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--source", default="/data/db.sqlite")
    parser.add_argument("--dest", default="/backups")
    parser.add_argument("--keep", type=int, default=14,
                        help="скільки останніх копій зберігати (0 — усі)")
    parser.add_argument("--loop", type=int, default=0,
                        help="інтервал у секундах; 0 — один запуск")
    args = parser.parse_args()

    while True:
        make_backup(Path(args.source), Path(args.dest), args.keep)
        if args.loop <= 0:
            break
        time.sleep(args.loop)


if __name__ == "__main__":
    main()
```

### 2.3. Створи `scripts/restore.py`

```python
#!/usr/bin/env python3
"""Відновлення БД з gzip-копії з перевіркою цілісності."""
import argparse
import gzip
import shutil
import sqlite3
import sys
import tempfile
from pathlib import Path


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--backup", required=True,
                        help="шлях до db-YYYYmmdd-HHMMSS.sqlite.gz")
    parser.add_argument("--target", default="/data/db.sqlite")
    args = parser.parse_args()

    backup = Path(args.backup)
    target = Path(args.target)
    if not backup.exists():
        sys.exit(f"[restore] backup not found: {backup}")

    target.parent.mkdir(parents=True, exist_ok=True)

    with tempfile.NamedTemporaryFile(
        suffix=".sqlite", dir=target.parent, delete=False
    ) as tmp:
        tmp_path = Path(tmp.name)

    try:
        with gzip.open(backup, "rb") as fin, tmp_path.open("wb") as fout:
            shutil.copyfileobj(fin, fout)

        conn = sqlite3.connect(tmp_path)
        try:
            check = conn.execute("PRAGMA integrity_check;").fetchone()[0]
        finally:
            conn.close()
        if check != "ok":
            sys.exit(f"[restore] integrity check failed: {check}")

        if target.exists():
            safety = target.with_name(target.name + ".before-restore")
            shutil.copy2(target, safety)
            print(f"[restore] safety copy: {safety}")

        shutil.copy2(tmp_path, target)
        print(f"[restore] restored {backup.name} -> {target}")
    finally:
        tmp_path.unlink(missing_ok=True)


if __name__ == "__main__":
    main()
```

### 2.4. Додай сервіс `backup` у `compose.prod.yaml`

```yaml
  backup:
    image: outerwear-shop:${IMAGE_TAG:-latest}
    container_name: outerwear-shop-backup
    restart: unless-stopped
    depends_on:
      app:
        condition: service_healthy
    user: "0:0"                # maintenance-задача; потрібен запис у bind mount ./backups
    entrypoint: ["python", "/app/scripts/backup.py"]
    command: ["--source", "/data/db.sqlite", "--dest", "/backups", "--keep", "14", "--loop", "86400"]
    volumes:
      - shop-data:/data
      - ./backups:/backups
    logging:
      driver: json-file
      options:
        max-size: "5m"
        max-file: "2"
```

Що це дає:

- перша копія створюється одразу після старту, далі — раз на добу (`86400` с);
- у `./backups` лежать стиснені `db-*.sqlite.gz`;
- зберігаються останні **14** копій, старші видаляються автоматично;
- `user: "0:0"` потрібен, бо bind mount `./backups` на Linux належить
  хостовому користувачу, а не uid 1001.

Додай `backups/` у `.gitignore` — **уже додано**, нічого робити не треба.

### 2.5. Ручний backup і restore

```powershell
# Позаплановий backup (одноразово)
docker compose -f compose.yaml -f compose.prod.yaml run --rm backup python /app/scripts/backup.py --source /data/db.sqlite --dest /backups --keep 14

# Подивитися копії
Get-ChildItem backups | Sort-Object LastWriteTime -Descending | Select-Object -First 5

# Відновлення: спочатку зупинити застосунок!
docker compose -f compose.yaml -f compose.prod.yaml stop app
docker compose -f compose.yaml -f compose.prod.yaml run --rm backup python /app/scripts/restore.py --backup /backups/db-РРРРММДД-ГГХХСС.sqlite.gz --target /data/db.sqlite
docker compose -f compose.yaml -f compose.prod.yaml start app
```

**Перевірка restore на практиці (обов'язково для звіту):**

1. `docker compose ... exec app python -c "import sqlite3; print(sqlite3.connect('/app/data/db.sqlite').execute('SELECT COUNT(*) FROM feedbacks').fetchone())"`
2. Додай відгук через сайт (кнопка «Залишити відгук»).
3. Зроби backup, потім `docker compose ... down -v` (дані знищено).
4. Підніми стек заново, віднові БД з копії, перезапусти `app`.
5. Переконайся, що відгук на місці.

**Скріншоти:** список `backups/`, лог `docker compose logs backup`,
результат відновлення.

### 2.6. Розклад на хості (альтернатива `--loop`)

Якщо викладач запитає «як запускати backup у реальному житті» — покажи
Windows Task Scheduler або cron:

```powershell
# Windows: завдання раз на добу о 03:00
schtasks /Create /SC DAILY /ST 03:00 /TN "OuterwearShopBackup" /TR "docker compose -f C:\path\to\lab7\compose.yaml -f C:\path\to\lab7\compose.prod.yaml run --rm backup"
```

```bash
# Linux/macOS: crontab -e
0 3 * * * cd /srv/lab7 && docker compose -f compose.yaml -f compose.prod.yaml run --rm backup
```

---

## 3. Логування

1. Перевір, що логи застосунку пишуться в stdout:
   ```powershell
   docker compose -f compose.yaml -f compose.prod.yaml logs -f app
   ```
2. Перевір логи Nginx (access/error) — вони вже налаштовані в `default.conf`.
3. Покажи ротацію: `docker inspect outerwear-shop-app --format "{{json .HostConfig.LogConfig}}"`.
4. Додай у `DOCKER.md` короткий підрозділ «Логи Nginx» з командами.

---

## 4. Документація (обов'язково)

Допиши в `DOCKER.md`:

- у розділ **1. Архітектура** — прибери пунктир у Nginx (тепер він реальний)
  і додай backup-сервіс;
- новий розділ **«Nginx reverse proxy»**: порт 8080, схема `Client → Nginx → app`,
  навіщо `TRUST_PROXY`;
- новий розділ **«Резервне копіювання та відновлення»**: розклад, retention 14,
  команди backup/restore, попередження «спочатку зупини app»;
- розшир **Troubleshooting**:

| Проблема | Рішення |
| :--- | :--- |
| `502 Bad Gateway` | app не healthy: `docker compose ps`, `logs app` |
| `413 Request Entity Too Large` | збільш `client_max_body_size` у `nginx/default.conf` |
| Nginx не стартує | `docker compose logs nginx` (синтаксис конфігу) |
| Backup падає з `Permission denied` | перевір `user: "0:0"` і права на `./backups` |
| Restore не бачить БД | спочатку `stop app`, потім restore, потім `start app` |
| `!override` не працює | онови Docker Compose до 2.24.4+ або прибери цей блок |

- у розділ **11. Перевірка** додай пункти Nginx/backup/restore.

---

## 5. Звіт (окремий файл)

Створи `lab-reports/lab08-Матвій.md` за зразком `lab07-Олександр.md`:

```markdown
# Звіт з лабораторної роботи №8
**Тема:** Контейнеризація проєкту
**Студент:** Мазурик Матвій Сергійович
**Група:** Іпз-22
**Форма виконання:** Командна (Частина 2 — 50%)
*(Робилось з Участю ШІ)*
```

Обов'язкові розділи:

1. Мета роботи.
2. Особистий внесок (50 %): Nginx, backup/restore, логування, troubleshooting.
3. Архітектура production-стеку (mermaid: Client → Nginx → app → volume,
   backup → backups).
4. Опис `nginx/default.conf` (таблиця директив: `upstream`, `proxy_pass`,
   `X-Forwarded-*`, gzip, security headers).
5. Backup стратегія: чому `sqlite3.backup()`, а не `cp`; retention; розклад;
   процедура restore.
6. Результати перевірки (скріншоти: `ps`, `curl -I`, логи, backups, restore).
7. Висновки.

---

## 6. Чекліст здачі

- [ ] `docker compose up --build` працює (dev, порт 5000)
- [ ] `docker compose -f compose.yaml -f compose.prod.yaml up -d --build` працює
- [ ] `docker compose ps`: `app` і `nginx` — `healthy`, `backup` — `Up`
- [ ] Сайт відкривається через Nginx: `http://localhost:8080/`
- [ ] Swagger UI через Nginx: `http://localhost:8080/apidocs/`
- [ ] `curl -I http://localhost:8080/` містить заголовки безпеки
- [ ] `./backups` наповнюється `db-*.sqlite.gz`, старі копії видаляються
- [ ] Restore перевірено на реальних даних
- [ ] `DOCKER.md` доповнено (Nginx, backup, troubleshooting)
- [ ] `lab-reports/lab08-Матвій.md` готовий зі скріншотами
- [ ] Нічого не закомічено з `.env`, `*.sqlite`, `backups/`

---

## 7. Питання на захисті — підготуй відповіді

1. **Навіщо Nginx перед Flask?** TLS-термінація, кешування, стиснення,
   обмеження розміру запиту, приховування Gunicorn, єдина точка входу.
2. **Що таке `X-Forwarded-For` і навіщо `ProxyFix`?** Інакше Flask бачить IP
   Nginx, а не клієнта; `ProxyFix` довіряє заголовкам лише від відомого проксі.
3. **Чому для SQLite не можна робити `cp`?** Файл може бути в момент запису;
   online backup API робить консистентний знімок з урахуванням журналу.
4. **Чому retention 14, а не «зберігати все»?** Контроль місця на диску;
   14 добових копій покривають типове вікно відновлення.
5. **Чому backup-сервіс працює від root?** Лише для запису в bind mount
   `./backups` на Linux; сам застосунок працює від uid 1001.
6. **Що буде при `docker compose down -v`?** Видалиться volume `shop-data`
   разом з БД; саме тому потрібні зовнішні backup-файли.
7. **Як перевірити, що контейнер здоровий?** `docker compose ps`,
   `docker inspect ... .State.Health`, endpoint `/health`.

---

## 8. Порядок роботи (щоб не зламати базову частину)

1. Спочатку переконайся, що dev-запуск працює.
2. Додай Nginx + `TRUST_PROXY`, перевір на prod-команді.
3. Додай backup-скрипт, сервіс і перевір одну копію вручну.
4. Перевір restore на тестових даних.
5. Доповни `DOCKER.md`, напиши звіт, зроби скріншоти.
6. Коміт: `docker: add nginx reverse proxy and sqlite backups` (окремим комітом
   від моєї частини).

Якщо щось не сходиться — спитай, не переписуй базові файли навмання 🙂
