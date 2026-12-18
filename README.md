# APIS Secret Santa 2026: End-to-End Event Management System

A web application that runs the whole office Secret Santa for the APIS India Limited Head Office.

- **Employees** join with their employee ID and see the colleague they are buying for, revealed privately.
- **HR** runs everything from one portal: the employee list, registration, a rule-checked draw, approval, release, reminder emails, and reports.

Nobody, including HR, has to see who is buying for whom unless they choose to, and every such view is logged.

## Demo video

**[Watch the full product demo (12 min 39 s, MP4, 66 MB)](docs/media/APIS-Secret-Santa-2026-demo-hinglish.mp4)**

The video walks through one complete event with 20 made-up colleagues, from HR signing in to the gift exchange and feedback. It has a Hinglish voice-over and English captions on screen.

It was recorded automatically by a Playwright script (`frontend/demo/demo.spec.ts`) in GitHub Actions, so it always shows the code as it is. Everyone shown is made up.

The voice-over was made with [Piper](https://github.com/OHF-Voice/piper1-gpl) text to speech, using the Hindi voice "priyamvada" (licence CC BY-NC-SA 4.0, non-commercial).

## How an event works

```text
DRAFT -> APPROVED -> REGISTRATION_OPEN -> REGISTRATION_CLOSED -> PARTICIPANTS_APPROVED
      -> ASSIGNMENTS_GENERATED -> ASSIGNMENTS_RELEASED -> EVENT_COMPLETED -> ARCHIVED
```

1. **HR sets up the event:** budget, dates, rules, and the employee list imported from Excel.
2. **Registration opens.** HR shares a link or QR poster. Each employee enters their employee ID, confirms their details and email, adds gift hints, and confirms by email.
3. **HR closes registration and approves the participant list.**
4. **The draw.** The system makes one single cycle in which everyone gives exactly one gift and gets exactly one. It honours the rules: no self-match, no "do not pair" couples, and optionally no same-department matches. A second HR admin reviews and approves the draw without seeing who has whom.
5. **Release.** Each person gets one private email and can open their "Golden Gift" page to see their match, hints, things to avoid, and the budget.
6. **Before the exchange.** Anonymous chat between Santa and recipient, gift progress, an appreciation wall, and automatic reminders.
7. **After the exchange.** Feedback, an HR summary, and then archive.

## Features

### For employees

- Join in four short steps with the employee ID. The lookup shows only a first name and a masked email.
- Confirmation by email link. No password to remember: sign-in is by an emailed link.
- A personal page with a countdown, wishes and hints, a gift photo, and "gift ready" tracking.
- The Golden Gift reveal: an animated reveal of your match. "Skip the animation" is always available, and reduced-motion settings are respected.
- Anonymous Santa chat, and the appreciation wall.
- Calendar file (`.ics`) for the exchange date.
- Works on phones; animations pause in background tabs.

### For HR

- **Roles:** Super Admin, HR Admin, HR Viewer. Viewers can never see assignments.
- **Employee master import from Excel:** preview before saving, duplicate codes rejected, missing emails listed.
- **Eligibility rule:** "only people in the HR list may join".
- **Registrations and participants:** approve, withdraw, re-match a leaver without disturbing anyone else.
- **Draw with feasibility check, do-not-pair rules and second-admin approval.**
- **Email centre:** queued, retried with limits, never sent twice. An interrupted assignment email is never resent unless HR chooses to.
- **Automation:** scheduled reminders and campaigns.
- **Insights and operations:** a dashboard and a lifecycle bar showing the next HR step.
- **Audit log** of every sensitive action, including each view of the assignment list.

### Security and reliability

- HR login uses Argon2 password hashes, lockout after repeated failures, HttpOnly SameSite session cookies (Secure in production), and a CSRF check on every change.
- No cross-site API access, and rate limiting on public endpoints.
- Security headers: CSP, HSTS, X-Frame-Options DENY, nosniff, no-referrer.
- Database constraints: one registration per person per event, and one Santa and one recipient per person per draw.
- Concurrent "generate" or "release" clicks are safe: one wins, and the others get a clear 409 message.
- Gift photos are checked by file content (JPEG, PNG, WebP), with a 1.2 MB cap.
- Secrets live only in environment variables, never in the repository.

## Technology

| Part | Built with |
|---|---|
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, Alembic migrations, Pydantic Settings, Argon2 |
| Database | SQLite (internal server) or PostgreSQL through pg8000 (hosted) |
| Email | Gmail API (OAuth, send-only), SMTP, or a local "outbox" folder for development |
| Background work | A worker thread in the same process: email queue, reminders, scheduled steps |
| Frontend | React 19, TypeScript, Vite 6, Tailwind CSS 4, Motion, React Router |
| Tests | pytest (backend), Playwright (browser end to end) |
| Delivery | GitHub Actions CI, Docker image, release bundle for an internal server |

## Project layout

```text
backend/
  app/
    api/v1/            API routes: public, portal (employee), events, employees, registrations,
                       assignments, emails, chat, wall, reports, operations, auth
    services/          allocation (the draw), eligibility, employee import, event flow,
                       automation, email providers, audit
    core/              settings, security, rate limiting
    email_templates/   HTML and text emails
    worker.py          background email and automation worker
  alembic/             database migrations
  scripts/             backup_db.py, health_alert.py
  tests/               pytest suite
frontend/
  src/employee/        join, personal page, Golden Gift, chat, wall
  src/admin/           HR portal
  e2e/                 Playwright end-to-end test
  demo/                scripted demo recording and voice-over
deploy/                systemd, nginx and Windows Task Scheduler files
docs/                  deployment guide, audits, release reports, demo video
Dockerfile             builds the website and runs the API in one image
```

## Run it locally

You need Python 3.12 or newer, [uv](https://docs.astral.sh/uv/) (or pip), and Node.js 22.

### 1. Backend (port 8765)

```bash
cd backend
uv sync
cp ../.env.example ../.env        # then fill in what you need; the defaults work for local use
uv run python -m alembic upgrade head
uv run python -m uvicorn app.main:app --port 8765 --reload
```

The default database is `backend/dev.db` (SQLite). Emails are written as files to `backend/outbox/` instead of being sent. Set `BOOTSTRAP_ADMIN_EMAIL`, `BOOTSTRAP_ADMIN_NAME` and `BOOTSTRAP_ADMIN_PASSWORD` in `.env` to create the first Super Admin on start.

### 2. Frontend (port 5173)

```bash
cd frontend
npm ci
npm run dev
```

Open:

- <http://localhost:5173/register>: employees join
- <http://localhost:5173/santa>: employee page
- <http://localhost:5173/admin>: HR portal

### 3. Tests

```bash
cd backend && uv run python -m pytest
cd frontend && npx playwright install chromium && npm run e2e
```

## Configuration

All settings are environment variables; see [`.env.example`](.env.example) and [`deploy/santa.env.example`](deploy/santa.env.example).

| Variable | Purpose |
|---|---|
| `ENVIRONMENT` | `development`, `production` or `test` |
| `DATABASE_URL` | `sqlite:///...` or `postgresql://...` |
| `PUBLIC_BASE_URL` | The address employees open. Must not be localhost in production. |
| `BOOTSTRAP_ADMIN_*` | First Super Admin, created only when no admin exists |
| `CRON_SECRET` | Shared secret for the internal scheduler tick |
| `EMAIL_PROVIDER` | `outbox`, `smtp` or `gmail` |
| `EMAIL_FROM_ADDRESS`, `EMAIL_FROM_NAME`, `EMAIL_REPLY_TO` | Sender details |
| `EMAIL_REDIRECT_TO` | Testing safety: sends every email to this one address instead |
| `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`, `GMAIL_REFRESH_TOKEN` | Gmail API sender |
| `SMTP_*` | SMTP sender |
| `ALERT_EMAILS` | Who gets health and failed-email alerts |

## Deployment

- **Internal server (recommended for production):** Nginx with HTTPS in front of one app process, SQLite on local disk, a daily verified backup, and a health alert every 2 minutes. Step-by-step guides for Linux and Windows Server are in [`docs/DEPLOY-INTERNAL.md`](docs/DEPLOY-INTERNAL.md).
- **Docker:** `docker build -t apis-santa .` then run it with the environment variables above. The container runs the migrations and then starts the server on port 10000.
- **CI:** every push runs the backend tests, a frontend type check and build, the Playwright end-to-end test, a Docker build, and a dependency scan (pip-audit, npm audit). Each run publishes a release bundle artifact.

## Documentation

- [`docs/DEPLOY-INTERNAL.md`](docs/DEPLOY-INTERNAL.md): deploying on the internal server
- [`docs/audit/`](docs/audit/): production-readiness audit and risk register
- [`docs/RELEASE-REPORT.md`](docs/RELEASE-REPORT.md): what was tested and how
- [`docs/HOSTING-DECISION.md`](docs/HOSTING-DECISION.md): hosting options compared

## Privacy

- Employee lists are never stored in the repository: `*.xlsx`, `*.csv` and the `data/` folder are git-ignored.
- Tests and the demo use made-up people only.
- Assignment data stays in the application database and is shown only to the person it concerns. An HR view of the full list is restricted by role and written to the audit log.

---

Built for APIS India Limited, Head Office, 2026.
