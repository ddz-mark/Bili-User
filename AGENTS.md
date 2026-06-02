# AGENTS.md

## Project overview

**Bili-User** is a flat Python 3 project with two CLI web scrapers (circa 2018):

- `bilibili_user.py` — fetches Bilibili user profiles via the public API and stores them in MySQL (`bili_user.User`).
- `downLoad.py` — scrapes Qiushibaike hot posts and prints author + text to stdout (legacy; the site often blocks or resets connections from cloud environments).

There is no web server, frontend, test suite, or linter configuration.

## Local development

### Prerequisites

- Python 3.12+ with `python3-venv`
- MySQL server with credentials matching `sqlconnect.py` (`root` / `123456`, database `bili_user`)

### Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
sudo service mysql start
sudo mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '123456'; CREATE DATABASE IF NOT EXISTS bili_user; FLUSH PRIVILEGES;"
```

### Run

```bash
source .venv/bin/activate
python bilibili_user.py   # long-running; scrapes ~14k user IDs
python downLoad.py        # may fail if Qiushibaike blocks the request
```

### Verify MySQL data

```bash
sudo mysql -uroot -p123456 -e "USE bili_user; SELECT COUNT(*) FROM User; SELECT Mid, Name, Fans FROM User LIMIT 5;"
```

## Cursor Cloud specific instructions

- **MySQL is a system service**, not managed by the update script. Start it before running `bilibili_user.py`: `sudo service mysql start`. The database and `User` table are created automatically by `sqlconnect.py` on first connect.
- **No lint or test commands** exist in this repo. Use `python -m py_compile *.py` for a quick syntax check.
- **`bilibili_user.py` is long-running** (~14,000 API calls with a 1-thread pool). For smoke tests, run with `timeout 30 python bilibili_user.py` or fetch a single user via the Bilibili API and call `MysqlConnect.insertdb()`.
- **`downLoad.py` depends on an external site** (`qiushibaike.com`) that frequently resets connections from cloud VMs. A connection error there is an upstream/site issue, not a local setup problem. The Bilibili scraper is the reliable end-to-end demo path.
- **Activate the venv** (`source .venv/bin/activate`) before running scripts; dependencies install into `.venv` via `pip install -r requirements.txt`.
