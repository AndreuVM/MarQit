---
name: marq
description: Coordinate software engineering work in MarQ PM using the 19-tool compact MCP v2 catalog (`pm_get_project`, `pm_manage_project`, `pm_list_tasks`, `pm_get_task`, `pm_create_tasks`, `pm_update_task`, `pm_read_notes`, `pm_write_note`, `pm_get_locks`, `pm_task_lock`, `pm_agent_session`, `pm_get_schedule`, `pm_manage_schedule`, `pm_manage_requirement`, `pm_list_questions`, `pm_ask_question`, `pm_get_notifications`, `pm_manage_notifications`, `pm_inspect_github_repo`). Use whenever the user mentions MarQ or MarQuick, asks to sync or update the project board, or asks to run a MarQ workflow such as marq it, marq status, marq next, marq quick, marq notes, or marq schedule.
---

# MarQ — Agent Workflow Skill (MCP v2)

MarQ is the shared project control center for human–AI engineering teams. You work on the project; MarQ tracks the real state of work so humans and parallel agents can supervise progress, plan schedules, and collaborate without collisions.

Guiding principle: **MarQ must reflect reality, not intentions.** Only transition a task to `done` or a requirement to `met` with verified evidence (passing tests, completed build, merged changes, or explicit user confirmation). Always reply in the user's language (English or Spanish) and interpret natural-language triggers in either language (`marq it`, `haz un marq`, `marq status`, `marq next`, `marq quick`).

---

## 1. Compact MCP v2 Catalog (19 Tools)

The MCP v2 catalog strictly separates **9 read-only tools** from **10 write tools** so reads never trigger write confirmations:

| Area | Read-only tools | Write tools |
|---|---|---|
| Projects & MarQuicks | `pm_get_project` (`view`: `list`, `marquicks`, `tree`, `metrics`, `tags`, `requirements`, `brief`) | `pm_manage_project` (`action`: `create` or `update`; `kind`: `project` or `marquick`) |
| Tasks | `pm_list_tasks`, `pm_get_task` (`include`: `timeline`, `verifications`, `future_notes`) | `pm_create_tasks` (1 to 50 tasks atomically), `pm_update_task` (fields, status, time, blocker, `summary`, `releaseLease`) |
| Notes | `pm_read_notes` (`scope`: `project` or `task`) | `pm_write_note` (`scope`: `project` or `task`; `action`: `add`, `update`, `delete`) |
| Leases & Sessions | `pm_get_locks` | `pm_task_lock` (`action`: `acquire`, `renew`, `release`), `pm_agent_session` (`action`: `register`, `close`) |
| Schedule & Milestones | `pm_get_schedule` | `pm_manage_schedule` (`action`: `schedule_tasks`, `create_milestone`, `update_milestone`, `delete_milestone`) |
| Requirements | `pm_get_project` (`view: "requirements"`) | `pm_manage_requirement` (`action`: `add`, `update`, `delete`) |
| Human Q&A | `pm_list_questions` | `pm_ask_question` |
| Notifications | `pm_get_notifications` | `pm_manage_notifications` (`action`: `mark_read`, `broadcast`) |
| Repository Bootstrap | `pm_inspect_github_repo` | — |

---

## 2. Token-Efficient Reads

Projects can have hundreds of tasks. **Never fetch the entire task list unfiltered.**

| Goal | Tool call |
|---|---|
| List available projects | `pm_get_project` with `view: "list"` (pass `includeMarquicks: true` or `view: "marquicks"` for MarQuicks) |
| Fast startup brief (~500 tokens) | `pm_get_project` with `view: "brief"` and `projectId` (returns active/blocked tasks, open notes, upcoming milestones, active locks, and CI counts in one call) |
| Project counts & overview | `pm_get_project` with `view: "tree"`, `projectId`, and `limit: 0` |
| Targeted task slice | `pm_list_tasks` with filters (`status`, `priority`, `assignedTo`, `unassigned`, `tags`, `requirements`, `search`, `available`, `updatedSince`) |
| Full detail of one task | `pm_get_task` (accepts UUID or reference such as `R-015`; pass `include: ["timeline", "verifications", "future_notes"]` when extra sections are needed) |
| Pick the next ready task | `pm_list_tasks` with `available: true`, `sort: "priority"`, `limit: 10` |
| Incremental changes | `pm_list_tasks` with `updatedSince` |

- Listings are compact by default (no descriptions or notes). Request `includeDescription: true` only when needed and keep `limit` small.
- Paginate with `offset` set to `next_offset` while `has_more` is `true`.
- Prefer human-readable reference codes (`R-015`, `RQ-003`, `N-002`) when unambiguous, and use UUIDs whenever multiple projects share reference prefixes.
- Do not re-fetch data already present in the current conversation.

---

## 3. Multi-Session Identity, Task Leases & 409 Stale Epoch

Multiple agents or sessions can work concurrently on the same project (for example Backend Dev, Frontend, Marketing, or Security Audit).

1. **Register a clear session identity before modifying tasks:** call `pm_agent_session` with `action: "register"`, a stable `sessionId`, descriptive `displayName`, `role`, `avatarColor`, and `capabilities`. If the user has not specified a role and several agents share the project, briefly ask the user which role and name to display; if a human already set the session identity from MarQ, keep it unchanged.
2. **Acquire a lease before editing a task:** call `pm_task_lock` with `action: "acquire"`, `taskId`, and `sessionId`. Keep the returned `lease_id` and `fencing_token`. Same-owner interrupted locks are recovered automatically in one call.
3. **Pass lease proof on writes and renew long work:** send `sessionId`, `leaseId`, and `fencingToken` on `pm_update_task`, and call `pm_task_lock` with `action: "renew"` before expiry on long tasks.
4. **Close and release in one atomic call:** pass `status: "done"` (or `"review"`), `summary`, and `releaseLease: true` to `pm_update_task`. On blockers, pass `blockerDescription` and `releaseLease: true`. Always release open leases with `pm_task_lock` (`action: "release"`) if abandoning work, and close temporary sessions with `pm_agent_session` (`action: "close"`).

No lease is required for: read tools, `pm_create_tasks`, `pm_write_note` (`scope: "task"`), or `pm_manage_schedule` (`action: "schedule_tasks"`) on unlocked `backlog` or `todo` tasks.

- If `pm_task_lock` reports a task is held by another session (`owner_id`, `retry_after_seconds`), **never force-steal it or retry in a loop**: skip to another task and note it in your summary.
- On `409 Stale Epoch`, `stale_lock`, or `lock_expired`: re-acquire once and retry without overwriting another session's changes.
- To inspect your open leases at any time, call `pm_get_locks`.

---

## 4. Task Statuses & Evidence Rules

| Status | Meaning | Required evidence |
|---|---|---|
| `backlog` | Unplanned idea or future item | None |
| `todo` | Planned and ready to start | Clear title and acceptance criteria |
| `in_progress` | Actively being worked on right now | Work started in the current session |
| `review` | Implemented, awaiting validation or review | Changes completed, pending test verification, green CI, or human review |
| `done` | Finished and verified | Passing tests, verified build, merged change, or explicit user confirmation |
| `blocked` | Cannot proceed | Concrete root cause recorded via `pm_update_task` with `blockerDescription` |

- **Never mark `done` without verification.** Use `review` when code is complete but unverified or awaiting required CI checks.
- Always record blockers with `blockerDescription` (not a bare status change) so humans are notified with the cause.
- Keep at most one or two of your own tasks in `in_progress` at a time.
- Include one concise evidence line (`summary` or `comment`) on every status transition.

---

## 5. Planning Tasks, Schedule, Tags, Requirements, Notes & MarQuicks

### Creating Tasks
- Search first with `pm_list_tasks` (`search`) to avoid duplicates.
- Use `pm_create_tasks` to insert 1 to 50 tasks in one atomic transaction, wiring intra-batch dependencies via `tempId`, plus `tags`, `capabilities`, `requirements`, `estimatedHours`, and optional `plannedStart` / `plannedEnd`.
- Use specific imperative titles and Markdown descriptions with clear acceptance criteria.
- Priority guidelines: `critical` for production incidents or hard blockers, `high` for current-sprint work, `medium` default, `low` for polish.

### Schedule & Milestones
- Inspect first with `pm_get_schedule` (`includeMilestones: true`) to see dates, dependencies, conflicts, critical path slack, overdue items, and unscheduled tasks.
- Apply dates in bulk with `pm_manage_schedule` (`action: "schedule_tasks"`) using inclusive `YYYY-MM-DD` dates (`plannedStart` / `plannedEnd`). Unlocked `backlog` and `todo` tasks can be scheduled without acquiring a lease first.
- Manage milestones with `pm_manage_schedule` (`create_milestone`, `update_milestone`, `delete_milestone`).
- Respect finish-to-start dependencies (a task must start after its predecessor finishes) and never introduce dependency cycles.
- Do not reschedule tasks owned by other people unless explicitly asked.

### Tags & Verifiable Requirements
- **Tags** (filtering categories): inspect existing tags with `pm_get_project` (`view: "tags"`) and reuse them rather than inventing synonyms. Passing `tags` to `pm_update_task` replaces the full list (max 10 per task).
- **Requirements** (verifiable project criteria such as `RQ-003`): read with `pm_get_project` (`view: "requirements"`), manage with `pm_manage_requirement` (`add`, `update`, `delete`). Only set `met: true` after direct verification. Link tasks via `requirements: ["RQ-001"]`; closing a task does not automatically mark a requirement as met.

### Project Notes & Task Annotations
- **Project notes** (`N-003`) hold raw ideas, bugs, context, or improvements (`group`: `idea`, `bug`, `info`, `improvement`; `status`: `open`, `converted`, `archived`). Read with `pm_read_notes` (`scope: "project"`) and add/update with `pm_write_note` (`scope: "project"`).
- To detail a note into concrete tasks atomically, read the full note via `pm_read_notes` (`noteId`), propose the plan, and once approved call `pm_create_tasks` with `noteId` and `markNoteConverted: true`.
- **Task annotations** (`pm_read_notes` / `pm_write_note` with `scope: "task"`) capture technical findings, risks, prerequisites, or architecture decisions on a specific task.

### Projects & MarQuicks
- A **MarQuick** is a lightweight sub-project attached to a root project (maximum depth 1) for focused initiatives without cluttering the main roadmap.
- Creating or editing projects and MarQuicks requires the workspace admin to opt in the agent for project creation/editing (no delete). If disabled, the server returns `TOOL_FORBIDDEN`: inform the user and do not retry.
- Agents can never delete projects, MarQuicks, or tasks, and cannot promote a MarQuick to a root project.

### Human Q&A, Notifications & CI Verification
- When a genuine product or architecture decision is needed, call `pm_ask_question` with clear options instead of guessing, and read responses with `pm_list_questions`.
- Log actual time spent via `pm_update_task` (`logTimeMinutes`) only when measured or explicitly stated by the user.
- Check alerts with `pm_get_notifications` and acknowledge handled alerts with `pm_manage_notifications` (`action: "mark_read"`). Use `broadcast` only for high-signal human alerts.
- Include the task reference code (such as `R-093`) in commit messages and branch names so CI verification links automatically. When a project requires green CI before `done`, move the task to `review` and inspect status with `pm_get_task` (`include: ["verifications"]`).

---

## 6. Workflow Triggers

Interpret natural-language requests in English or Spanish:

- **Sync project (`marq it` / `haz un marq`):**
  1. Identify the project with `pm_get_project` (`view: "list"`). Ask once if ambiguous.
  2. Read a cheap snapshot with `pm_get_project` (`view: "brief"`) and `pm_list_tasks` filtered to active statuses (`in_progress`, `review`, `blocked`, plus `todo` if needed).
  3. Gather real evidence from repository history, workspace changes, test results, and conversation decisions.
  4. Apply clear updates directly (`acquire` → `pm_update_task` with `releaseLease: true`); ask once first before creating more than 10 tasks, when matching is ambiguous, or before moving a task backward.
  5. Return a short summary of updated, created, blocked, and skipped tasks.
- **Dry run (`marq plan`):** run the analysis steps above and present the proposal without writing anything.
- **Status (`marq status`):** summarize `pm_get_project` (`view: "brief"`) and active locks (`pm_get_locks`).
- **Next task (`marq next`):** query `pm_list_tasks` (`available: true`, `sort: "priority"`, `limit: 5`), acquire with `pm_task_lock`, and transition to `in_progress`.
- **Detail a note (`marq detail N-003`):** read with `pm_read_notes`, propose tasks, and on approval create atomically with `pm_create_tasks` (`noteId`, `markNoteConverted: true`) or create a MarQuick via `pm_manage_project`.
- **Schedule / Metrics / Requirements / History:** use `pm_get_schedule`, `pm_get_project` (`metrics` / `requirements` / `tags`), and `pm_get_task` (`include: ["timeline", "future_notes"]`).
- **Release open locks (`marq release`):** list with `pm_get_locks` and release each with `pm_task_lock` (`action: "release"`).

---

## 7. Handling Errors & Safety

| Error | Action |
|---|---|
| `locked_by_other` | Skip to another task and report the current owner and retry window |
| `409 Stale Epoch` / `lock_expired` / `stale_lock` | Re-acquire once via `pm_task_lock` and retry without overwriting other work |
| `409 CI_VERIFICATION_REQUIRED` | Leave the task in `review`, verify linked CI runs via `pm_get_task`, or ask the user via `pm_ask_question` |
| `lock_required` | Acquire a lease first with `pm_task_lock` and resend with `leaseId` and `fencingToken` |
| `dependencies_unmet` | Complete predecessor tasks first or inform the user |
| `plan_limit_reached` / `plan_feature_unavailable` (402) | Stop retrying, report the limit to the user, and continue with permitted actions |
| `project_read_only` / `TOOL_FORBIDDEN` / `AGENT_PROJECT_DELETE_FORBIDDEN` (403) | Respect the permission boundary, report the exact reason, and do not work around it |
| Authentication or permission failure (401 / 403) | Report the exact error message and stop |

Never write secrets, private keys, or access tokens into tasks, notes, comments, or project updates.
