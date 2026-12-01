---
spec_id: 001-persistent-tasks-and-web-task-board
title: Persistent tasks and web task board
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks and web task board

## Problem

The Task API keeps tasks only in its memory: every restart or redeploy of the API loses all tasks, so nobody can rely on it to record work. People also have no way to use the system except by calling the API directly; the Task board web UI still shows only its starter page. This spec makes tasks survive restarts by keeping them in a Postgres database, a new resource of the system, and lets people see and create tasks in the web UI.

## Stories

As a person tracking work, I want the tasks I create to still be there after the system restarts or is redeployed, so that I can rely on the task list.
**Repos:** taskboard32-api, taskboard32-gitops

As a person tracking work, I want to see all tasks on the task board in my browser, so that I know what is planned and when it is due without calling the API.
**Repos:** taskboard32-web, taskboard32-api, taskboard32-gitops

As a person tracking work, I want to create a task with a title and an optional due date from the task board, so that I can record work without calling the API.
**Repos:** taskboard32-web, taskboard32-api

## Acceptance criteria

- **AC-001.1** Given a task was created with `POST /tasks` on the Task API, when the API is restarted or redeployed, then `GET /tasks` still returns that task with the same `id`, `title`, `due_date` and `created_at`, ordered oldest first among all tasks.
- **AC-001.2** Given the database cannot be reached, when a client sends `POST /tasks` or `GET /tasks`, then the response is `503` with a JSON error body, no task is created, and the API's readiness check `/ready` answers `503` until the database is reachable again.
- **AC-001.3** Given tasks exist, when a person opens the task board (the web UI's home page `/`), then the page lists every task returned by the API, oldest first, each showing its title and its due date as `YYYY-MM-DD`, or the text "No due date" when it has none.
- **AC-001.4** Given no task exists, when a person opens the task board, then the page shows the text "No tasks yet" and the form to create a task.
- **AC-001.5** Given the task board is open, when a person enters the title "Write report" and the due date 2026-12-24 in the form and submits it, then the task appears in the list with that title and due date without the person reloading the page, the form is cleared, and `GET /tasks` on the API returns the task.
- **AC-001.6** Given the task board is open, when a person submits the form with an empty or whitespace-only title, or a title longer than 200 characters, then the page shows a message at the title field, keeps the entered values, and no task is created.
- **AC-001.7** Given the Task API is unreachable or answers with an error, when a person opens the task board, then the page shows "Tasks could not be loaded. Please try again later." instead of the list, and the web UI's own health check `/api/health` still answers `200`.
- **AC-001.8** Given the Task API is unreachable or answers with an error other than a validation error, when a person submits a valid task from the form, then the page shows "The task could not be saved. Please try again." and keeps the entered title and due date in the form.

## Non-goals

- Reading, editing, completing or deleting a single task, in the API or the web UI.
- Users, sign-in and ownership of tasks: anyone who can reach the web UI or the API may see and create all tasks without signing in; sign-in follows in a later spec.
- Filtering, search, sorting options and pagination of the task list.
- Database backups and restore; a later spec may set them up.
- Moving the tasks held in the API's memory at the moment of the switch into the database; they are lost as on any restart today.
- Changing the task fields or the API's validation rules (title 1 to 200 characters after trimming, `due_date` as `YYYY-MM-DD` or `null`); they stay as the API defines them today.

## Assumptions

- **A1** The task board is the web UI's home page `/` and replaces the starter page (other option: a separate page `/tasks` linked from the home page; affects AC-001.3, AC-001.4, AC-001.7).
- **A2** The API keeps its current endpoints, fields, ordering and validation; only the storage changes (other option: a new versioned API; affects AC-001.1, AC-001.5, AC-001.6).
- **A3** The web UI checks the title rules (1 to 200 characters after trimming) before sending, and also shows the API's `422` validation error at the matching field (other option: rely on the API's check only; affects AC-001.6).
- **A4** A database outage answers `503` with a JSON error body and makes the API not ready, while its liveness check `/health` stays `200` so it is not restarted in a loop (other option: `500`; affects AC-001.2).
- **A5** The due date field is optional and accepts any calendar date, past dates included, as the API does today (other option: reject past dates; affects AC-001.5).
- **A6** One Postgres database per environment, a new resource of the system, holds the tasks in every environment the system runs in (other option: keep memory storage in some environments; affects AC-001.1).
- **A7** The task board shows all tasks without a limit (other option: show the newest 100; affects AC-001.3).
- **A8** Page texts are in English, worded as in AC-001.4, AC-001.7 and AC-001.8 (other option: other wording; affects AC-001.4, AC-001.7, AC-001.8).

## Open questions

- ~~With tasks now kept permanently and a web UI to create them, may anyone who can reach the web UI or the API see and create all tasks without signing in? (suggested: yes, as already decided for the in-memory API; sign-in follows in a later spec; affects AC-001.3, AC-001.5)~~ Answered 2026-12-01: yes, anyone who can reach the web UI or the API may see and create all tasks without signing in; folded into Non-goals.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-01 created
- 2026-12-01 priority P1 proposed: P1: normal bug or feature
- 2026-12-01 amended: access question answered (no sign-in, anyone who can reach the web UI or the API may see and create all tasks), folded into Non-goals
- 2026-12-01 approved
- 2026-12-01 building
- 2026-12-01 done
