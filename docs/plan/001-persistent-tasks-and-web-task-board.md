---
plan_id: 001-persistent-tasks-and-web-task-board
spec: 001-persistent-tasks-and-web-task-board
feature: Tasks survive restarts in a Postgres database, and the web task board lists and creates them
gitops_app: ika100-demo/taskboard32-gitops
status: completed
repos:
- id: taskboard32-gitops
  shape: gitops-app
  summary: Postgres database for the Task API and the Task API URL for the web UI
  acs:
  - AC-001.1
  - AC-001.3
  order: before-merge
  gitops:
  - resource: postgres
    type: database
  - uses: postgres
    component: taskboard32-api
  - env:
      TASK_API_URL: http://taskboard32-api
    component: taskboard32-web
  depends_on: []
  done: true
- id: taskboard32-api
  shape: service-python
  summary: Keep tasks in Postgres
  acs:
  - AC-001.1
  - AC-001.2
  - AC-001.4
  - AC-001.5
  - AC-001.6
  criteria:
  - Given tasks were created with POST /tasks, when the service is restarted against the same database
    (same DATABASE_URL), then GET /tasks answers 200 with every one of them, each with the same id, title,
    due_date and created_at as returned on creation, ordered oldest first (system AC-001.1) (replaces
    AC-001.8)
  - Given the database holds no task, when a client sends GET /tasks, then the response is 200 with the
    empty JSON array [] (system AC-001.4) (replaces AC-001.4)
  - 'Given the database is reachable, when a client sends POST /tasks with {"title": "Write report", "due_date":
    "2026-12-24"}, then the response is 201 with the created task and the next GET /tasks, also from another
    instance of the service on the same database, contains it with the same fields (system AC-001.5)'
  - 'Given the database cannot be reached, when a client sends POST /tasks with a valid body or GET /tasks,
    then the response is 503 with the JSON body {"detail": "Task storage is unavailable"} within 5 seconds,
    and once the database is reachable again GET /tasks contains no task from that POST (system AC-001.2)'
  - Given the database cannot be reached, also when the service starts, when /ready and /health are called,
    then /ready answers 503 and /health answers 200, the process keeps running, and /ready answers 200
    again without a restart as soon as the database is reachable (system AC-001.2)
  - Given a POST /tasks whose title is missing, empty, only whitespace or longer than 200 characters after
    trimming, when it is sent, then the response is 422 with a detail item whose loc is ["body", "title"],
    whose type is missing, string_too_short or string_too_long as the contract rules name, and whose msg
    is a non-empty text, and no task is stored in the database (system AC-001.6)
  arguments: |
    Connection comes from DATABASE_URL (the gitops entry provides it and PG* from the Secret taskboard32-postgres-app).
    Create the table idempotently at startup; a startup without a reachable database must not crash the process.
    Order by a server-side insertion sequence (created_at, then a serial) so "oldest first" is stable across restarts.
    Tests run against a real Postgres (testcontainers or a devbox service), not a mock.
  depends_on: []
  done: true
- id: taskboard32-web
  shape: web-nextjs
  summary: Task board on the home page
  acs:
  - AC-001.3
  - AC-001.4
  - AC-001.5
  - AC-001.6
  - AC-001.7
  - AC-001.8
  criteria:
  - Given GET /tasks on the Task API answers 200 with tasks, when a person opens /, then the page lists
    every task in the order the API returned them, each with its title and its due_date as YYYY-MM-DD,
    or the text "No due date" when due_date is null, and the starter page content is gone (system AC-001.3)
  - Given GET /tasks answers 200 with [], when a person opens /, then the page shows the text "No tasks
    yet" and the form with a title field, an optional due date field and a submit button (system AC-001.4)
  - 'Given the task board is open, when a person enters the title "Write report" and the due date 2026-12-24
    and submits, then the web server sends POST /tasks with {"title": "Write report", "due_date": "2026-12-24"}
    to TASK_API_URL, and on 201 the returned task appears in the list without a page reload and the form
    is cleared (system AC-001.5)'
  - 'Given the task board is open, when a person submits a title with an empty due date field, then POST
    /tasks is sent with "due_date": null and the new task shows "No due date" (system AC-001.5)'
  - Given the task board is open, when a person submits an empty or whitespace-only title or one longer
    than 200 characters after trimming, then the page shows a message at the title field, keeps the entered
    title and due date, and sends no POST /tasks (system AC-001.6)
  - Given POST /tasks answers 422 with detail items, when the response arrives, then the page shows the
    msg of each item at the field its loc ends with (title or due_date), keeps the entered values and
    adds no task to the list (system AC-001.6)
  - Given the Task API is unreachable, does not answer within 5 seconds, or answers GET /tasks with any
    status other than 200, when a person opens /, then the page shows "Tasks could not be loaded. Please
    try again later." instead of the list, and /api/health and /api/ready still answer 200 (system AC-001.7)
  - Given the Task API is unreachable, does not answer within 5 seconds, or answers POST /tasks with any
    status other than 201 or 422, when a person submits a valid task, then the page shows "The task could
    not be saved. Please try again." and keeps the entered title and due date in the form (system AC-001.8)
  arguments: |
    TASK_API_URL is cluster-internal and server-only (never NEXT_PUBLIC_*): the page loads tasks on the server per request
    (dynamic rendering, no build-time fetch), and the form submits through a server action or an app route that calls the API.
    Document TASK_API_URL in docs/env-vars.md (local default http://localhost:8080).
  depends_on: []
  done: true
gitops_pin: []
---

## Decomposition

Three entries, no dependencies between the component repos: the contract below fixes the API both sides build against (the API keeps its endpoints, fields and validation, assumption A2), so the API and the web UI are built in parallel. The gitops entry runs before the component PRs merge, so the database and its connection Secret exist when the new API image reaches dev. No new repo is needed and no shared library: the two repos share no code, only the HTTP contract.

## taskboard32-gitops — Postgres database for the Task API and the Task API URL for the web UI

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.3 · **Depends on:** []

Declares the system's first resource, `postgres` (type `database`, defaults: version 17, one replica, 1Gi storage), one per environment a using component runs in (assumption A6; today only dev). `uses: postgres` gives `taskboard32-api` the variables `DATABASE_URL`, `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` from the Secret `taskboard32-postgres-app`; that persistence carries AC-001.1. `TASK_API_URL: http://taskboard32-api` (the API's Service, port 80) lets the web UI reach the API inside the cluster, which every board criterion needs; AC-001.3 stands for them. Both components are already exposed; no exposure or replica change. <!-- pragma: allowlist secret -->

## taskboard32-api — Keep tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.4, AC-001.5, AC-001.6 · **Depends on:** []

Replaces the in-memory store with Postgres, without changing endpoints, fields, ordering or validation (A2). Owns persistence across restarts (AC-001.1), the 503 and readiness behaviour on a database outage with `/health` staying 200 (AC-001.2, A4), the empty list from an empty database (AC-001.4), the server half of creating a task (AC-001.5) and the 422 the board shows (AC-001.6). Its spec 001 criteria AC-001.8 (tasks lost on restart) and AC-001.4 ("no task created since the service started", no longer true once tasks survive a restart) are replaced; the other criteria of spec 001 stay valid and now hold against the database.

## taskboard32-web — Task board on the home page

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

Replaces the starter page at `/` with the task board (A1): the list, the empty state, the form with its own title check before sending plus the API's 422 at the field (A3), and the two error texts (A8). It calls the API only from its server, because the API URL is cluster-internal.

## Contract

Provider: `taskboard32-api`. Consumer: `taskboard32-web`, from its server, at the base URL `TASK_API_URL` (dev: `http://taskboard32-api`). No authentication. JSON in and out (`Content-Type: application/json`).

**Task** object: `id` string (UUID), `title` string (trimmed, 1 to 200 characters), `due_date` string `YYYY-MM-DD` or `null`, `created_at` string, ISO 8601 UTC timestamp. Values are identical on creation, in every later list and after any restart.

| Call | Request | Responses |
|---|---|---|
| `GET /tasks` | none | `200` JSON array of every Task, oldest first (by creation), no pagination; `[]` when none exists. `503` `{"detail": "Task storage is unavailable"}` when the database cannot be reached. |
| `POST /tasks` | `{"title": string, "due_date": "YYYY-MM-DD" or null}`; `due_date` may be omitted (= `null`); unknown fields are ignored; past dates are accepted (A5) | `201` the created Task. `422` validation error (see Errors). `503` `{"detail": "Task storage is unavailable"}` when the database cannot be reached; no task is created. |
| `GET /health` | none | `200` `{"status": "ok"}` whenever the process runs, database or not. |
| `GET /ready` | none | `200` when the database answers a check within 500 ms, else `503`; answers within 1 s (the Kubernetes probe timeout). |

The web UI's own probes `/api/health` and `/api/ready` never call the Task API. No events.

### Rules

```yaml
rules:
  - id: missing
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard32-api
    consumers: [taskboard32-web]
  - id: string_too_short
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard32-api
    consumers: [taskboard32-web]
  - id: string_too_long
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard32-api
    consumers: [taskboard32-web]
```

The rule ids are the `type` values FastAPI/pydantic already put into each 422 item, so the API's error body stays exactly as today: a missing `title` answers `type: missing`, an empty one `string_too_short`, one over 200 characters `string_too_long`. Lengths count after trimming leading and trailing whitespace on both sides, so a whitespace-only title is `string_too_short`. A `title` that is not a string also answers 422 at `title`. `due_date` must be a real calendar date `YYYY-MM-DD` or `null` (else 422 at `due_date`, `type: value_error`); no rule kind expresses that format, the web UI's date input only produces valid dates.

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "The task could not be saved. Please try again."
```

A 422 body is `{"detail": [{"loc": ["body", "title"], "msg": "String should have at least 1 character", "type": "string_too_short", ...}]}`. The field is the last element of `loc` (the web UI also accepts `loc` given as the plain field name, as its contract test sends it), and the board shows each item's `msg` at that field. The 503 body is `{"detail": "Task storage is unavailable"}`.

Any other response of `POST /tasks` (503, 5xx, any status other than 201 and 422, a body that is not JSON, a connection error or a timeout) shows the form message "The task could not be saved. Please try again." and keeps the entered values (AC-001.8). Any response of `GET /tasks` other than 200 with a JSON array, a connection error or a timeout shows "Tasks could not be loaded. Please try again later." instead of the list (AC-001.7). The web UI logs status and path of such a response, never the request body.

### Timeouts

- Web server to `GET /tasks`: 5 s total; no retry; on timeout, connection error or unlisted answer the page renders the load error text and still answers the page request with 200.
- Web server to `POST /tasks`: 5 s total; never retried (a retry could create the task twice); on timeout the save error text is shown, values kept.
- API to Postgres: connect timeout 3 s, statement timeout 4 s, so `POST /tasks` and `GET /tasks` answer 503 within 5 s when the database is down or slow; the connection pool reconnects by itself when the database is back, without a restart.
- API `/ready` database check: 500 ms; `/health` never touches the database.

## gitops-app PR

The entry PR declares `postgres`, wires it into `taskboard32-api` and sets `TASK_API_URL` on `taskboard32-web`, before either component PR merges (`order: before-merge`), so the new API image starts with `DATABASE_URL` set. `gitops_pin` is empty: both components run only in dev, whose pin the platform's dev deploy writes after each merge; staging and prod have no instance of either component, so there is nothing to pin there.

After Argo reconciles dev, verify: the CloudNativePG cluster `taskboard32-postgres` is healthy and the Secret `taskboard32-postgres-app` exists; the `taskboard32-api` pod has `DATABASE_URL` and is ready (`/ready` 200); the `taskboard32-web` pod has `TASK_API_URL=http://taskboard32-api`; then the smoke tests of both repos pass (a task created through `http://taskboard32-api.taskboard32-dev.localhost/tasks` is still listed after `kubectl rollout restart deployment/taskboard32-api`, and `http://taskboard32-web.taskboard32-dev.localhost/` lists it). <!-- pragma: allowlist secret -->
