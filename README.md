# ReachInbox Email Scheduler

Full-stack email job scheduler. Users sign in with Google, upload a recipient list, and schedule emails that are delivered by BullMQ workers with per-sender pacing and hourly rate limits. Slack is notified when a sender hits its hourly limit. Search runs on Elasticsearch; PostgreSQL is the source of truth.

## Verification status

| Area | Status |
| --- | --- |
| Rate limiter, pacing, worker, retries, reconciliation, restart persistence, concurrency | Tested against real Redis and BullMQ (26 tests). The database was an in-memory stand-in. |
| Sessions, token encryption, search query tenant filter, Slack message and dedupe key | Unit tested (9 tests). |
| Frontend: recipient parsing, CSV upload, compose validation, double-submit guard | Tested (17 tests). Typecheck and production build pass. |
| Prisma repository, routes, outbox publisher, Slack service | Written, not yet run. Needs `prisma generate` and a database. |
| Google OAuth, Slack OAuth | Implemented, not live-tested. Needs your credentials. |
| Elasticsearch indexing and search | Implemented, not run against a real cluster. |
| Ethereal SMTP delivery | Implemented, not run end to end. |
| Docker Compose | Written, not started. |
| Figma fidelity | Built from three screenshots, not from the Figma file itself. |

Run the checks in "Testing" before relying on any row marked not yet run.

## Stack

Backend: Node.js, TypeScript, Express, BullMQ, Redis, PostgreSQL, Prisma, Nodemailer, Elasticsearch, Bull Board, Zod.
Frontend: React, TypeScript, Vite, Tailwind CSS, React Router, Axios, React Hook Form, Zod, Lucide.

## Architecture

```
Browser (React)
   |  /api (cookie session)
   v
API server (Express) ---> PostgreSQL (emails, senders, events, outbox)
   |  enqueue delayed job (jobId = email_<uuid>)
   v
Redis <--- BullMQ workers (separate process, N concurrent)
   |            |-- rate limiter (Lua, per sender per hour)
   |            |-- pacer (Lua, per sender spacing)
   |            '-- Nodemailer -> SMTP (Ethereal in dev)
   |
Outbox publisher (worker process) ---> Elasticsearch
Slack incoming webhook <--- rate-limit events
```

The API and worker are separate entry points: `src/server.ts` and `src/workers/main.ts`.

## Folder structure

```
backend/src
  config/ domain/ integrations/(google, slack, elasticsearch)
  middleware/ queues/ repositories/ routes/ services/
  validators/ workers/ utils/ app.ts server.ts
backend/prisma/schema.prisma
backend/tests
frontend/src
  components/ contexts/ hooks/ layouts/ pages/ services/ types/ utils/
```

## Database overview

`User`, `Sender` (encrypted SMTP password, hourly limit, minimum interval, active flag), `Email` (status, retry count, job id, idempotency key, next eligible time, preview URL), `EmailEvent`, `SlackIntegration` (encrypted token and webhook), `NotificationEvent` (unique dedupe key), `OutboxEvent` (pending index updates). `Email.idempotencyKey` and `Email.jobId` are unique. Indexes cover `(userId, status, scheduledAt)` and `(senderId, status)`.

## Setup

Prerequisites: Node 20+, Docker.

```
docker compose up -d
cp .env.example backend/.env
cd backend
npm install
npx prisma migrate dev --name init
npx prisma generate
npm run dev          # API on :4000
npm run worker       # worker, in a second terminal
cd ../frontend
npm install
npm run dev          # UI on :5173
```

Generate secrets:

```
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"   # ENCRYPTION_KEY (64 hex chars)
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"   # SESSION_SECRET
```

### Environment variables

See `.env.example`. Required for real use: `DATABASE_URL`, `REDIS_HOST`, `REDIS_PORT`, `ELASTICSEARCH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`, `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, `SLACK_CALLBACK_URL`, `SESSION_SECRET`, `ENCRYPTION_KEY`, `FRONTEND_URL`, `BACKEND_URL`, `ADMIN_EMAILS`. Tuning: `WORKER_CONCURRENCY`, `MIN_DELAY_BETWEEN_EMAILS_MS`, `MAX_EMAILS_PER_HOUR_PER_SENDER`, `MAX_SEND_ATTEMPTS`, `RETRY_BACKOFF_MS`, `STALE_PROCESSING_MS`.

`MAX_EMAILS_PER_HOUR_PER_SENDER` and `MIN_DELAY_BETWEEN_EMAILS_MS` are defaults for new senders. Each sender's own values are what the worker enforces.

### Google OAuth

Create an OAuth client (Web application) in Google Cloud Console. Authorized redirect URI: `http://localhost:4000/api/auth/google/callback`. Put the client id and secret in `.env`. Set `ADMIN_EMAILS` to your address to access the queue dashboard.

### Slack OAuth

Create a Slack app with the redirect URL set to your callback. Slack requires HTTPS, so use a tunnel (for example ngrok) and set `SLACK_CALLBACK_URL=https://<tunnel>/api/slack/callback`. Scopes requested: `incoming-webhook`, `chat:write`. During authorization the user picks a channel; notifications are posted to that channel's incoming webhook. The OAuth `state` is a signed, 10-minute token bound to the user, so the callback works on the tunnel domain without a cookie.

### Ethereal

In the compose screen choose Add sender, then Create an Ethereal test sender. This calls Ethereal's account API and stores the credentials encrypted. Each sent email stores its preview URL; open it from the Sent tab.

### Elasticsearch

`docker compose up -d` starts a single-node cluster with security disabled (development only). The worker creates the `emails` index at startup.

### Queue dashboard

`http://localhost:4000/admin/queues`, visible only to signed-in admins. Stats also at `GET /api/queue/stats`.

## API

All responses are `{ success, data }` or `{ success: false, error: { code, message } }`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET, POST | `/api/auth/google` | Start Google sign-in |
| GET | `/api/auth/google/callback` | OAuth callback |
| GET | `/api/auth/me` | Current user |
| POST | `/api/auth/logout` | Sign out |
| POST | `/api/emails/schedule` | Schedule a batch |
| GET | `/api/emails/scheduled`, `/sent`, `/failed` | Paginated lists (`page`, `pageSize`, `q`) |
| GET | `/api/emails/counts` | Sidebar counts |
| GET | `/api/emails/:id` | Details and history |
| POST | `/api/emails/:id/cancel` | Cancel if still pending |
| GET, POST | `/api/senders` | List, create |
| POST | `/api/senders/ethereal` | Create a test sender |
| PATCH, DELETE | `/api/senders/:id` | Update, delete |
| GET | `/api/search/emails` | Elasticsearch search (`q`, `status`, `from`, `to`) |
| GET | `/api/slack/connect`, `/callback`, `/status` | Slack OAuth |
| DELETE | `/api/slack/disconnect` | Disconnect Slack |
| GET | `/api/queue/stats` | Queue counts (admin) |
| GET | `/api/health` | Redis and database check |

## How scheduling works

1. `POST /api/emails/schedule` validates input and creates one `Email` row per unique recipient in a transaction (status `PENDING`). Each row's `idempotencyKey` is `userId:batchKey:recipient`, so resubmitting the same batch creates nothing new.
2. A BullMQ delayed job is added with the deterministic id `email_<uuid>`. Adding an existing id is a no-op. The row is then marked `SCHEDULED`.
3. Workers pick up due jobs. No cron or in-memory timers are used for scheduling.

### Restart persistence

Jobs live in Redis (run it with `appendonly yes`, as in the compose file). At worker startup, `reconcile` compares non-terminal database rows to the queue: rows with no live job are re-enqueued; rows already queued are left alone; sent, failed and cancelled rows are never recreated. A row stuck in `PROCESSING` longer than `STALE_PROCESSING_MS` is treated as a crashed send and requeued.

### Delivery guarantees

Delivery is at least once, not exactly once. Duplicates are prevented in normal operation by the unique job id, the unique idempotency key, an atomic `SCHEDULED/RETRYING -> PROCESSING` claim, and BullMQ's job lock. If a worker crashes after the SMTP server accepts a message but before `SENT` is recorded, the email is requeued after the stale window and sent again. Each message carries a stable `Message-ID` (`<emailId@reachinbox.local>`) so downstream systems can detect that case, but SMTP itself offers no guarantee.

### Concurrency and minimum delay

`WORKER_CONCURRENCY` sets how many jobs one worker runs at once; run more worker processes to scale. The minimum delay is enforced in Redis, not in each worker: a Lua script hands out send slots per sender, each at least the sender's interval after the previous one. A job whose slot is in the future is moved back to the delayed set instead of sleeping, so it does not hold a concurrency slot. The effective interval is the larger of the sender's minimum and the batch's delay.

### Hourly rate limiting

Per sender and clock hour, Redis keeps a set of email ids that hold a slot (`rl:<sender>:<hourStart>`). A Lua script atomically: returns granted if the email already holds a slot; denies if the set is at the limit; otherwise adds the email. Because the slot is keyed by email id, a retry in the same hour reuses its slot. Denied jobs are moved to the delayed set for the start of the next hour, the email's `nextEligibleAt` is saved and shown in the UI, and nothing is dropped. A permanently failed email releases its slot. The effective limit is the smaller of the sender's limit and the batch's hourly limit.

Example, limit 3, five emails at 10:15: emails 1 to 3 are sent, emails 4 and 5 are delayed to 11:00 and sent then. A Slack alert is sent once for that sender and hour.

### Slack notifications

When a job is rate limited, the worker calls the Slack service. It creates a `NotificationEvent` with a unique key (sender plus window) and posts to the stored webhook only if that insert succeeds, so repeated denials in one hour send one message. If posting fails, the event is removed so a later attempt can retry. If Slack is not connected, nothing is sent and processing continues. Tokens are encrypted at rest and never logged.

### Elasticsearch

Status changes write an `OutboxEvent` in the same transaction as the email update. The worker's outbox publisher indexes pending events and retries failures up to 10 times. All search queries include a `userId` filter. The Scheduled and Sent tabs use Elasticsearch when a search term is entered and fall back to PostgreSQL if it is unavailable.

### Handling 1,000+ emails at the same time

Creating 1,000 jobs is one transaction plus 1,000 queue adds. Due jobs are consumed in order by `WORKER_CONCURRENCY` slots per worker. Pacing spreads sends across time per sender, and the hourly limit caps each sender per hour. Jobs over either limit go back to the delayed set rather than blocking workers, so the backlog drains steadily and the queue stays responsive. Example: 1,000 emails, limit 200 per hour, 2 s spacing, one sender: about 200 are sent in the first hour (about 6.7 minutes of spacing), and the rest follow in the next four hours.

## Testing

```
cd backend && npm run typecheck && npm test      # needs Redis on localhost:6379
cd frontend && npm run typecheck && npm test && npm run build
```

Backend tests use Redis database 15 and flush it. Do not point them at a Redis you care about.

## Known limitations

- The rows marked not yet run in the status table have not been executed.
- Pacing slots are claimed before sending, so an email held for pacing across an hour boundary counts against the earlier hour.
- A retry that lands in a later hour takes a new slot in that hour.
- The outbox publisher polls every second with a plain timer loop (not cron).
- The rich-text editor uses `document.execCommand`, which is deprecated but widely supported.
- Elasticsearch runs without security in the compose file. Do not expose it.
- Email bodies are user-authored HTML and are rendered inside a sandboxed iframe in the dashboard.
- The Figma file could not be opened directly; the layout follows the three exported frames.
- Login with email and password (shown in the Figma login frame) is not implemented. Google sign-in only.
