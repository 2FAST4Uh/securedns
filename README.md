# SecureDNS 2.3

SecureDNS is a Flask-based URL security analyzer with an **Archival Forensic Dossier** interface (IBM Plex Serif, IBM Plex Sans, and IBM Plex Mono). It supports:
- Local development with SQLite (`securedns.db`).
- Hosted deployment on **Vercel** (serverless Python) or **Render** / **Docker**.
- Persistent storage with **Supabase PostgreSQL**.
- User registration/login, per-user scan history, analytics dashboard, and downloadable PDF reports.
- DNS/TLS/HTTP inspection, URL heuristics, redirect checks (never followed automatically), and optional URLhaus lookups.

**Live deployment (Vercel):** https://securedns-blue.vercel.app

## 1. Requirements

- Python 3.11 or newer (Python 3.12 recommended).
- A Supabase project and its PostgreSQL **Session Pooler** connection URI for persistent hosted storage.
- Optional: a [URLhaus](https://urlhaus.abuse.ch/) Auth-Key for exact-URL threat-intelligence lookups.

## 2. Configure Supabase

1. Open your Supabase project.
2. Choose **Connect → Direct → Connection string**.
3. Select **URI**. For hosted runtimes that need IPv4, use the **Session pooler** URI.
4. Copy the URI. It should resemble:

   `postgresql://postgres.PROJECT_REF:PASSWORD@POOLER_HOST:5432/postgres`

5. Replace the password placeholder in your `.env` (local) or hosting environment variables. If the password contains URL-reserved characters, percent-encode them.
6. Do not share or commit the URI.

The application creates its `users` and `scans` tables and index automatically on startup when `DATABASE_URL` is configured. It uses TLS (`sslmode=require`) if no SSL mode is already present.

## 3. Run locally

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `.env` and set:

```env
SECRET_KEY=your-long-random-secret
DATABASE_URL=postgresql://postgres.PROJECT_REF:PASSWORD@POOLER_HOST:5432/postgres
COOKIE_SECURE=0
```

To generate a Flask secret:

```powershell
py -c "import secrets; print(secrets.token_hex(32))"
```

Start:

```powershell
python app.py
```

Open http://127.0.0.1:5000

If `DATABASE_URL` is blank, the application uses local SQLite (`securedns.db`). If it is set, it uses Supabase PostgreSQL.

## 4. Optional: migrate existing SQLite users and scans

For safety, database files and `.env` secrets are not committed to Git. To transfer existing local accounts and scan history to Supabase:

1. Keep your `securedns.db` in the project root (or set `DATABASE_PATH`).
2. Configure `DATABASE_URL` in `.env`.
3. Install requirements.
4. Run:

```powershell
python migrate_sqlite_to_supabase.py
```

Run this once against an empty/new Supabase database. It preserves user IDs, password hashes, scan IDs, and scan records. Back up the SQLite database first.

## 5. Deploy on Vercel

This repository includes `api/index.py` (WSGI entrypoint) and `vercel.json` (`@vercel/python` routing).

1. Connect GitHub in Vercel **Account Settings → Authentication** and import `2FAST4Uh/securedns`.
2. Configure environment variables in Vercel **Project Settings → Environment Variables**:

| Variable | Value |
|---|---|
| `SECRET_KEY` | A long random hex value (`python -c "import secrets; print(secrets.token_hex(32))"`) |
| `DATABASE_URL` | Supabase Session Pooler URI (**required for persistent data** — without it, Vercel uses ephemeral `/tmp/securedns.db` which resets on cold starts) |
| `COOKIE_SECURE` | `1` |
| `URLHAUS_AUTH_KEY` | Optional URLhaus Auth-Key; omit/leave unset to disable |

3. Deploy and verify `/health` returns `{"app": "SecureDNS", "status": "ok", "version": "2.3-supabase"}`.

## 6. Deploy on Render

### Create the Render service

1. Sign in at https://render.com.
2. Select **New → Blueprint** and connect the GitHub repository containing `render.yaml`, or create a Web Service manually.
3. For a manual Web Service, use:
   - Runtime: Python
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn --workers 1 --threads 4 --timeout 30 --bind 0.0.0.0:$PORT app:app`
4. Configure environment variables:

| Variable | Value |
|---|---|
| `SECRET_KEY` | Generate a long random value (or use Render's generated value from the Blueprint) |
| `DATABASE_URL` | Supabase Session Pooler URI |
| `COOKIE_SECURE` | `1` |
| `URLHAUS_AUTH_KEY` | Optional URLhaus Auth-Key; omit/leave unset to disable |

5. Deploy. Check Render logs and open `/health`; it should return a JSON status response.
6. Register a test account and verify scanning, dashboard, scan history, and PDF download.

**Cost note:** `render.yaml` currently selects the `starter` plan. Check Render's current pricing before creating the service. You can change the plan in Render if appropriate.

## 7. Optional URLhaus integration

Set `URLHAUS_AUTH_KEY` in Vercel, Render, or `.env` to enable URLhaus lookups. Leave it unset to disable the external lookup. The scanner remains functional without this key.

## 8. Docker (optional)

```bash
docker build -t securedns .
docker run --env-file .env -p 10000:10000 securedns
```

## 9. Important security notes before public launch

This is an academic project, not a fully audited production security service. A public URL scanner can be abused as an SSRF/network-probing proxy. Before opening it to untrusted users, conduct a security review and add/verify:
- Robust SSRF protection, including DNS rebinding checks at connection time and redirect destination validation.
- Strict outbound network egress controls.
- Shared rate limiting (the current in-process limiter is not shared between multiple workers or serverless instances).
- Monitoring, abuse reporting, and operational limits.
- Secure secret management and database backups.
- A production security review of authentication, session handling, and dependency versions.

Do not claim that a low-risk result proves a website is safe. URLhaus no-match results also do not prove safety.

## 10. Tests

```bash
python -m unittest tests.py -v
```

The included tests are offline smoke tests for URL validation, basic heuristics, IP classification, and the health endpoint. They do not validate remote TLS behavior or live Supabase connectivity.

## 11. Supabase keys

This Flask backend connects directly to PostgreSQL using `DATABASE_URL`. It does **not** require the Supabase publishable/anon key or service-role key. Do not put a service-role key in browser code. The `URLHAUS_AUTH_KEY` is unrelated and only enables the optional URLhaus service.
