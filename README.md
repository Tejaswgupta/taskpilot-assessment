# Software Engineering Take-Home Assessment — TaskPilot

**Role:** Mid-level → Senior Engineer (AI-assisted)
**Time box:** 3–5 hours (hard ceiling 6 hours)
**Submission:** A public git repo or a zip file

> We expect you to **use AI tools** (ChatGPT, Claude, Copilot, Cursor, Codex, etc.). Using them well is part of the job. What we evaluate is **engineering judgment under AI assistance** — not whether you can type code from memory.

---

## 1. The Scenario

You are the third engineer at a small B2B SaaS startup. The platform needs to run **background jobs on behalf of customers** — sending receipts, syncing data to a partner API, regenerating reports, etc. These jobs are:

- Created by other services via an internal HTTP API.
- **Scheduled for the future** (run this in 2 hours).
- **Flaky by nature** (downstream APIs fail; retries are required).
- **Sometimes permanently broken** (need a dead-letter path so a human can investigate).

You will build **TaskPilot** — a small, self-contained service that accepts tasks, executes them on a schedule, retries failures, and surfaces state through an API.

This is real engineering work, not a puzzle. There is no trick algorithm. **Optimize for a system a teammate would be happy to inherit.**

---

## 2. Rules & Constraints

1. **Finish over feature-completeness.** A working, well-explained core beats a sprawling, half-broken "everything." If you cut scope, say so in the README and explain *why*.
2. **Optimize for simplicity and maintainability.** This is a stated, graded requirement. Do not add patterns (repositories, factories, DI frameworks, hexagonal architecture, custom ORMs) unless they earn their keep.
3. **Untrusted input:** The `payload` field is arbitrary JSON submitted by other services. Treat it as untrusted user input.
4. **Authentication:** The API must be protected by **either** rate limiting **or** basic authentication. Pick one. Do not build both, and do not add OAuth/JWT unless you can justify it in one sentence.
5. **Database:** PostgreSQL **or** SQLite. Pick one and justify it. The system must run end-to-end with a single `docker compose up`.
6. **Commit hygiene matters.** Commit incrementally with clear messages. We read git history.
7. **AI usage is allowed and encouraged.** Disclose it in the README (see §8).

---

## 3. Suggested Time Budget

| Block | Suggested time |
|---|---|
| Read spec, sketch design, write README skeleton | 20 min |
| Part 1 — Backend API + tests | 90–120 min |
| Part 2 — Worker + cron + retries + DLQ | 60–90 min |
| Part 3 — Docker + CI | 45–60 min |
| Part 4 — Frontend (bonus) | 30–45 min |
| §7 code review + README writeup | 30 min |

If you're running long: **finish Parts 1–3 solidly before touching Part 4.** A weak Part 4 never hurts a strong backend candidate; a broken Part 1 always does.

---

## 4. Part 1 — Backend API (mandatory)

Build a FastAPI service that manages tasks.

### 4.1 Task model

Each task must persist **at least** these fields:

| Field | Type | Notes |
|---|---|---|
| `id` | UUID or bigint | Your choice; justify. |
| `title` | string | Required, non-empty, reasonable max length. |
| `payload` | JSON | **Untrusted.** Validate shape and size. |
| `scheduled_at` | datetime (UTC) | When the worker may first pick it up. Defaults to now. |
| `status` | enum | One of: `pending`, `running`, `succeeded`, `failed`, `dead` |
| `retry_count` | int | Starts at 0. |
| `created_at` | datetime | Set by server, not client. |

You may add fields if they're load-bearing (e.g. `updated_at`, `last_error`, `idempotency_key`). Don't add fields "just in case."

### 4.2 Endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/tasks` | Create a task. |
| `GET` | `/tasks` | List tasks. Support filtering by `status` and pagination. |
| `GET` | `/tasks/{id}` | Fetch a single task. |
| `PATCH` | `/tasks/{id}/status` | Update status (with allowed transitions — see 4.4). |
| `DELETE` | `/tasks/{id}` | Delete a task. |

### 4.3 Required qualities

- **Schema validation** with Pydantic (request **and** response models). No bare `Request.json()`.
- **Database persistence** with proper migrations or a clearly documented schema setup.
- **Async I/O** wherever the runtime is actually waiting on I/O (DB, network). Do not fake async with `async def` that calls blocking code.
- **Structured exception handling** — a consistent error envelope, no stack traces leaked to clients.
- **Logging middleware** — every request logged with method, path, status, latency, and a request id.
- **Auth or rate limiting** per rule §2.4.
- **Tests** — at least happy path + validation errors + one auth/rate-limit case. Use a real (or test-isolated) database, not a stubbed-out repository that hides SQL bugs.

### 4.4 Open design decisions (you decide and document these)

- **Status transitions.** We do not enumerate them. Decide and document a valid state machine (e.g. `pending → running → succeeded | failed`, `failed → pending` on retry, `failed → dead` after retries exhausted). Invalid transitions must return `409`, not silently succeed.
- **Concurrency.** Two workers / two requests may touch the same task. Decide how you prevent double-execution or double-status-updates and document it.

---

## 5. Part 2 — Background Worker + Cron (mandatory)

Implement a scheduled worker that processes tasks.

### 5.1 Behavior

1. **Every 60 seconds**, select `pending` tasks whose `scheduled_at <= now` and claim them for execution (honoring the concurrency decision from §4.4).
2. **Execute** the task. Execution is *simulated* by a function you write. To make retries testable, use this rule:
   - If `payload` contains `{"force_fail": true}` → the execution fails.
   - Otherwise → it succeeds (you may `await asyncio.sleep(0.5)` to simulate work).
3. **Retry** failed tasks **up to 3 times** (`retry_count` max = 3). Decide the backoff strategy (fixed vs exponential) and **justify it** in the README.
4. **Dead-letter:** when a task has exhausted retries, mark it `dead` (or move to a DLQ table — your choice, justify). It must **not** be retried again automatically.
5. The worker must run **inside the same deployment** (container) as the API, started by the same `docker compose up`.

### 5.2 Implementation freedom

You may use **any one** of: `APScheduler`, FastAPI `BackgroundTasks`, a plain `asyncio` loop, a system `cron` entry, or Celery. Pick the lightest thing that meets the requirement and justify it.

---

## 6. Part 3 — DevOps (mandatory)

### 6.1 Deliverables

- `Dockerfile` (multi-stage, lean final image, non-root user).
- `docker-compose.yml` that brings up the **API + worker + database** with one command and seeds/creates the schema.
- `.env.example` with every variable documented. No secrets committed.
- **GitHub Actions** pipeline (`.github/workflows/*.yml`).

### 6.2 The pipeline must

- **Lint** the code (e.g. `ruff` or `flake8` + `black --check`).
- **Run tests** and fail the build on failure.
- **Build the container image** and (optionally) push to a registry gated behind a secret.
- Be structured "as if deploying to production": separate jobs, caching where it matters, fail-fast on lint.

### 6.3 Production-readiness checklist

- Image size / layer hygiene (no blindly pinned `latest` tags, lean base image).
- Secret handling (`.env` in `.gitignore`, no hardcoded credentials).
- A health check endpoint.
- Graceful shutdown of the worker.
- Configurable via environment variables.

---

## 7. Code Review & Refactor Exercise (mandatory)

Below is a real-looking implementation of a tiny task service. **Identify every problem you can find, then refactor it correctly.**

Put your analysis in `CODE_REVIEW.md` and the fix in `task_service_fixed.py`. Be specific — for each issue, name the category (security, correctness, performance, design, etc.), explain the impact, and show the fix.

```python
# task_service.py — provided for review. DO NOT ship this as-is.

from fastapi import FastAPI, HTTPException, Request
import sqlite3
from typing import List

app = FastAPI()


class AbstractRepositoryFactory:
    """Factory pattern for flexible repository instantiation."""

    def __init__(self):
        # one shared connection for the whole process
        self._conn = sqlite3.connect("tasks.db")

    def create_repository(self):
        return TaskRepository(self._conn)


class TaskRepository:
    def __init__(self, conn):
        self.conn = conn

    def get_all(self):
        return self.conn.execute("SELECT * FROM tasks").fetchall()


class TaskService:
    def __init__(self):
        self.factory = AbstractRepositoryFactory()

    async def create_task(self, title, payload):
        repo = self.factory.create_repository()
        cursor = self.conn.cursor()
        query = f"INSERT INTO tasks (title, payload) VALUES ('{title}', '{payload}')"
        cursor.execute(query)
        self.conn.commit()
        return {"status": "created"}

    async def get_tasks(self):
        repo = self.factory.create_repository()
        tasks = repo.get_all()
        result = []
        for t in tasks:
            # enrich each task with its owner
            user = self.conn.execute(
                f"SELECT * FROM users WHERE id = {t['user_id']}"
            ).fetchone()
            result.append({"task": t, "user": user})
        return result


@app.post("/tasks")
async def create_task(request: Request):
    try:
        data = await request.json()
        service = TaskService()
        return await service.create_task(data["title"], data["payload"])
    except:
        raise HTTPException(status_code=500, detail="Error")


@app.get("/tasks")
async def get_tasks():
    service = TaskService()
    tasks = await service.get_tasks()
    return tasks
```

> This exercise tests whether you can critically read code — including AI-generated code. Take it seriously; it carries significant weight in evaluation.

---

## 8. README Requirements

Your `README.md` must include:

1. **How to run** — one-command startup, expected behavior.
2. **Architecture overview** — one diagram (ASCII is fine) and a short paragraph.
3. **Key decisions**, each with a one-line *why*: DB choice, auth choice, worker choice, backoff choice, concurrency strategy.
4. **What you would change at scale** (10×, 1000× traffic) — be specific, don't just say "add Redis."
5. **AI usage disclosure:**
   - Which parts were AI-assisted.
   - One piece of AI-generated code you **rejected** and *why* (wrong, insecure, over-engineered, or didn't compile).
   - One place AI helped you move faster.

---

## 9. Part 4 — Frontend (optional bonus)

A small **Next.js** dashboard. Cannot lose you points.

- **List tasks** with status badges, paginated.
- **Create task** form (title, payload JSON, scheduled_at).
- **View status updates** (poll or refresh; no websockets needed).
- **TypeScript + TailwindCSS.**
- Handle loading / error / empty states.

We evaluate API integration quality, folder structure, and state-management restraint.

---

## 10. Submission Checklist

- [ ] Public git repo (or zip) with clean incremental history.
- [ ] `docker compose up` brings API + worker + DB up healthy.
- [ ] `README.md` with run instructions, architecture, decisions, scale notes, AI disclosure.
- [ ] `CODE_REVIEW.md` + `task_service_fixed.py` (§7).
- [ ] `.env.example` and `.gitignore` (incl. `.env`, `__pycache__`, `.venv`, `node_modules`).
- [ ] Tests passing.
- [ ] (Bonus) Next.js dashboard.

---

## 11. How You'll Be Evaluated (100 points)

| Category | Points |
|---|---|
| Backend Engineering | 30 |
| DevOps | 20 |
| System Design | 15 |
| Code Quality | 15 |
| AI Usage & Code Review | 20 |

We look for: clean, correct, right-sized code; a working `docker compose up`; tests that would actually fail if the code were wrong; depth in the §7 code review; and the ability to explain and defend your decisions.

Good luck. We'd rather see something small, correct, and well-explained than large and half-working.
