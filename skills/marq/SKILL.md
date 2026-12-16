---
name: marq
description: How an AI agent should coordinate work in MarQ PM using a CLI-first workflow with the local marqd daemon (`marq project`, `marq quick`, `marq next`, `marq log`, `marq step`, `marq ask`, `marq done`, `marq block`, `marq attach`, `marq wait`) and the 19-tool MCP v2 compact catalog (`pm_get_project`, `pm_manage_project`, `pm_list_tasks`, `pm_get_task`, `pm_create_tasks`, `pm_update_task`, `pm_read_notes`, `pm_write_note`, `pm_get_locks`, `pm_task_lock`, `pm_agent_session`, `pm_get_schedule`, `pm_manage_schedule`, `pm_manage_requirement`, `pm_list_questions`, `pm_ask_question`, `pm_get_notifications`, `pm_manage_notifications`, `pm_inspect_github_repo`, plus `?compat=v1` fallback). Use it whenever the user mentions MarQ or MarQuick, asks to update the board or project status, or types a command starting with "marq" (in English or Spanish, e.g. "marq it", "haz un marq", "marq status", "marq next", "marq quick").
---

# MarQ — skill for agents (CLI-first + MCP v2)

MarQ is this team's project control center. You work on the code; MarQ keeps the real state of work so humans and other agents can supervise progress, avoid collisions, and dispatch work to you. This skill defines **when to use the native `marq` CLI (preferred to save >90% of tokens)**, **when to use MCP v2 tools (`pm_*` / `await_dispatch`)**, and **what to do when the user types a `marq ...` command**.

Guiding principle: **MarQ must reflect reality, not your intentions.** Only change a task's status with evidence (a commit, tests, a file, or user confirmation). If there is none, don't mark it. Always reply in the user's language (e.g. English or Spanish) and interpret natural-language triggers in either language (`marq it`, `haz un marq`, `marq status`, `marq next`).

---

## 1. CLI-first strategy & tool usage rules

### 1.0 CLI-first rule (when the local `marqd` daemon is running)
If you have shell/terminal access, check **once at the start of the session** whether the local daemon is reachable:
```bash
marq health
```

**When `marq health` succeeds, ALWAYS PREFER THE `marq` CLI for day-to-day task execution** instead of chaining multiple MCP tool calls (`pm_task_lock`, `pm_update_task`, `pm_write_note`). The CLI talks to `marqd` over local IPC in <1 ms, returns compact 1-line output, manages your leases/fencing tokens/heartbeats automatically in Go, and supports Git Worktrees seamlessly:

| Daily execution operation | Use `marq` CLI (required when `marqd` is live) | MCP v2 fallback (`/mcp` · 19 tools; `?compat=v1` for legacy) |
|---|---|---|
| Check daemon / list projects | `marq health [--json]` | `pm_get_project(view:"list")` |
| 1-call startup brief (~500 tokens) | `marq status` | `pm_get_project(view:"brief", projectId)` |
| List, create, or edit projects (opt-in, no delete) | `marq project list\|create\|edit` | `pm_get_project(view:"list")` / `pm_manage_project(action:"create"\|"update", kind:"project")` |
| List, create, or edit MarQuicks (dependent mini-projects) | `marq quick list\|create\|edit` | `pm_get_project(view:"marquicks")` / `pm_manage_project(action:"create", kind:"marquick")` |
| Claim & lease the next task | `marq next [--project ID] [--tag T]` | `pm_list_tasks(available:true)` → `pm_task_lock(action:"acquire")` → `pm_update_task(status:"in_progress")` |
| Check active task & lease TTL | `marq status` | `pm_get_locks` |
| Log progress / technical note | `marq log "<message>" [--level info\|warn\|error]` | `pm_write_note(scope:"task", action:"add")` |
| Update live progress sub-step | `marq step "<name>" [--status done\|skipped]` | *(CLI only)* |
| Ask a human on the web & wait | `marq ask "<question>" --blocking [--options "A,B"]` | `pm_ask_question` / `pm_list_questions(questionId)` |
| Complete verified task & release in 1 call | `marq done --summary "<evidence>" [--pr URL]` | `pm_update_task(status:"done"\|"review", summary, releaseLease:true)` |
| Report blocker & release in 1 call | `marq block --reason "<cause>"` | `pm_update_task(blockerDescription, releaseLease:true)` |
| Attach terminal to Web → Local dispatches | `marq attach [--project ID] [--role R]` | `register_agent` + `await_dispatch` |
| Reactive background listening (0 CPU / 0 tokens) | `marq wait [--session ID] [--timeout N] [--json]` | `await_dispatch` (<= 10 s long-poll) |

**Reserve MCP v2 tools (`pm_*`, `register_agent`, `await_dispatch`) for what the CLI does not cover:**
- **Batch planning (1..50 tasks):** `pm_create_tasks` (pass `tasks[]` with intra-batch `tempId` dependencies, requirements, and optional `noteId` + `markNoteConverted: true` in 1 atomic call).
- **Structured board & schedule reads:** `pm_get_project` (`view: list|marquicks|tree|metrics|tags|requirements|brief`), `pm_list_tasks`, `pm_get_task` (`include: ["timeline","verifications","future_notes"]`), `pm_get_schedule`, and `pm_manage_schedule` (supports scheduling unlocked `backlog`/`todo` tasks without requiring an active lock).
- **Creating & editing projects and MarQuicks (per-agent opt-in, no deletion):** `pm_manage_project` (only when a workspace admin enables "Create & edit projects (no delete)" for this agent).
- **Asking humans over MCP:** `pm_ask_question` and `pm_list_questions`.
- **Notes, requirements, notifications & GitHub:** `pm_read_notes`, `pm_write_note`, `pm_manage_requirement`, `pm_get_notifications`, `pm_manage_notifications`, `pm_inspect_github_repo`.
- **Automatic lease injection via `marqd`:** when connected through local `127.0.0.1:4317/mcp`, `marqd` automatically injects your session's active `leaseId` and `fencingToken` into `pm_update_task` and `pm_task_lock(action:"release")` if omitted.
- **Receiving Web → Local dispatches over MCP** (`127.0.0.1:4317/mcp`): `register_agent` and `await_dispatch`.
- **Legacy v1 compatibility:** older clients expecting all 49 v1 tool names (`pm_list_projects`, `pm_acquire_task`, `pm_create_tasks_batch`…) can connect to `/mcp?compat=v1`.

> If you have no terminal or `marq health` fails, fall back cleanly to the standard MCP v2 workflow without retrying the CLI in a loop.

### 1.1 Spend few tokens on MCP reads
A project can have hundreds of tasks. **Never ask for the full list.**

| You need | Use |
|---|---|
| Which projects exist | `pm_get_project { view: "list" }` (root projects only by default; pass `includeMarquicks: true` or `view: "marquicks"` when you need MarQuicks) |
| 1-call startup brief (~500 tokens) | `pm_get_project { view: "brief", projectId }` (active/blocked tasks, open notes, upcoming milestones, active locks & CI status in 1 call) |
| Project tree + paginated summary | `pm_get_project { view: "tree", projectId, limit: 0 }` (raise `limit` only if needed) |
| A subset of tasks | `pm_list_tasks` with filters (`status[]`, `priority[]`, `assignedTo`, `unassigned`, `tags[]`, `requirements[]`, `search`, `available`, `updatedSince`) |
| The detail of **one** task | `pm_get_task` (accepts UUID or reference, e.g. `CF-19`; pass `include: ["timeline","verifications","future_notes"]` to bundle extra sections) |
| Choose what to do now | `marq next` (CLI) or `pm_list_tasks` with `available: true`, `sort: "priority"`, `limit: 10` |
| Changes since last time | `pm_list_tasks` with `updatedSince: <ISO>` |

- Listings are **compact** (no description or notes). Ask for `includeDescription: true` only when needed, with a low `limit`.
- Paginate with `offset = next_offset` while `has_more` is `true`. For `marq it`, filtering by `in_progress`, `review`, `blocked`, `todo` is usually enough.
- **Always use the reference** (`CF-19`, `R-015`, `RQ-003`, `N-002`) instead of the UUID when you have it.
- Don't re-fetch what you already have in the conversation.

### 1.2 Multi-session leases, agent/session identity & `409 Stale Epoch`
Multiple agents, terminals, or subagents may work in parallel on the same project (e.g. *Backend Dev #1*, *Frontend*, *Marketing*, *Security Audit*). **Always register with a clear display name and role on connect** so humans can immediately tell who is who across Live Topology, *Send to Agent*, Kanban cards, and task locks:

- **Identity handshake on connect:**
  - If the user already specified your role in the prompt or `MARQ_SESSION_NAME`/`MARQ_SESSION_ROLE` are set, register directly with them.
  - If you connect to a project without an explicit role (especially alongside other agents), **briefly ask the human which role and display name to use in MarQ** (e.g. *"Frontend · UI"*, *"Backend Dev #1"*, *"Marketing"*, *"Audit"*) before entering wait mode; if the human already assigned your identity from MarQ Web (`identity_source: "human"`), keep it without overwriting.
- **With `marq` CLI:** pass `--session <slug> --name "<Name · Role>" --role <role> [--capabilities c1,c2] [--color sky|mint|lavender|peach|butter|rose]` on `marq attach`, `marq wait`, or `marq next` (e.g. `marq wait --session fe-1 --name "Frontend · UI" --role frontend --capabilities react,css --color lavender --json` or `marq next --session sub-r027-onboarding --name "Onboarding · R-027" --role fullstack`). `marq next` acquires the lease, updates the visible session name, and runs background heartbeats automatically; `marq done` and `marq block` release it automatically.
- **With MCP v2 (including subagents sharing the same IDE MCP connection):**
  1. **Register a distinct, descriptive session before touching tasks:** call `pm_agent_session { action: "register", sessionId, displayName, role, avatarColor, capabilities }`. Local `marqd` isolates sub-sessions automatically without overwriting the parent IDE's primary session.
  2. **Acquire leases using that exact `sessionId`:** `pm_task_lock { action: "acquire", taskId, sessionId, displayName?, executionId }` → keep `lease_id` and `fencing_token` (recovers same-owner `interrupted` locks in 1 call).
  3. **Edit and close in 1 call:** `pm_update_task` supports fields, `status`, `logTimeMinutes`, `blockerDescription`, and atomic `releaseLease: true` + `summary` (through `marqd`, `leaseId` and `fencingToken` are auto-injected if omitted; renew long tasks with `pm_task_lock { action: "renew", taskId, leaseId, fencingToken, sessionId }`).
  4. **When finished or abandoning work:** release with `pm_task_lock { action: "release", taskId, leaseId, sessionId }` (or `releaseLease: true` on `pm_update_task`), and close temporary sessions cleanly with `pm_agent_session { action: "close", sessionId }`.

No lease needed for: reading, `pm_write_note(scope:"task")`, `pm_create_tasks`, and `pm_manage_schedule(action:"schedule_tasks")` on unlocked `backlog`/`todo` tasks.

If `pm_task_lock(action:"acquire")` says a task is busy (`owner_id`, `retry_after_seconds`): **don't force it or wait in a loop**. Move to another task, note it in your report, and continue. On `409 Stale Epoch` / `stale_lock` / `lock_expired`: re-acquire and retry **once** without overwriting another session's work.

To check your active leases after a restart: `marq status` (CLI) or `pm_get_locks { sessionId? }` (MCP).

### 1.3 Statuses and when to use each

| Status | Means | Evidence needed |
|---|---|---|
| `backlog` | Idea or unplanned work | — |
| `todo` | Planned, ready to start | Has a clear description |
| `in_progress` | Being worked on **right now** | Unfinished changes or work started in this session |
| `review` | Implemented, awaiting review/validation | Commit or complete changes, pending tests or human review |
| `done` | Finished and verified | Tests pass / commit merged / user confirms |
| `blocked` | Cannot move forward | Concrete cause: `marq block --reason "..."` or `pm_update_task { blockerDescription, releaseLease: true }` |

Rules:
- **Never `done` without verification.** If code exists but is untested, use `review`.
- Always mark `blocked` via `marq block --reason "..."` or `pm_update_task { taskId, blockerDescription, releaseLease: true }` (records the root cause and notifies humans), not a bare status change.
- Keep at most one or two of your own tasks in `in_progress` at a time.
- Include **one concise evidence line** (commit, test result, decision) on every status change.

### 1.4 Creating tasks (`pm_create_tasks` for 1 or N tasks)
- **Search before creating:** `pm_list_tasks { search: "<keywords>" }`. Don't duplicate.
- **1 to 50 tasks in one atomic transaction:** use `pm_create_tasks { projectId, tasks: [...] }` with intra-batch `tempId` dependencies (`dependencies: ["step-1", "R-010"]`), `tags`, `capabilities`, `requirements`, and `plannedStart`/`plannedEnd`. When detailing a project note, pass `noteId` and `markNoteConverted: true` in the same call. Cuts round-trips by >80%.
- Specific imperative title ("Add RLS to the `ledger` table"), Markdown description with an acceptance criterion.
- `priority`: `critical` only for blockers or production incidents; `high` for current-sprint priorities; `medium` default; `low` for polish.
- `estimatedHours` when estimable; `dependencies` using prior references or batch `tempId`s.
- Don't invent reference codes unless explicitly requested (`referenceCode`).

### 1.4b Schedule (dates, milestones, and dependencies)
Tasks support **planned dates** (`plannedStart`/`plannedEnd`, `YYYY-MM-DD`, inclusive: 5th to 5th = 1 day), separate from actual `started_at`/`completed_at`. Humans see them live in the **Schedule** Gantt tab.

- **Before planning or replanning:** `pm_get_schedule { projectId, includeMilestones?: true }` (compact: dates, dependencies, **conflicts**, critical path with slack, overdue, unscheduled tasks, and milestones).
- **Schedule in bulk:** `pm_manage_schedule { action: "schedule_tasks", projectId, items: [{ taskId, plannedStart, plannedEnd }] }` (max 100; unlocked `backlog`/`todo` tasks can be scheduled without acquiring a lease first). Read returned conflicts and resolve them.
- **Milestones CRUD:** `pm_manage_schedule { action: "create_milestone"|"update_milestone"|"delete_milestone", projectId, ... }`.
- **Single task:** `pm_update_task { taskId, plannedStart, plannedEnd }` (`null` clears schedule; a single date lasts 1 day).
- **Finish-to-start dependencies:** a task must **start after** its predecessor ends (same day or earlier is flagged as overlap). Completed (`done`) predecessors create no conflict.
- **No cycles:** MarQ rejects circular dependencies ("Circular dependency"). Fix ordering before retrying.
- **Good planning:** order by dependencies; duration ≈ `estimatedHours` / 8 h/day (min 1 day); watch the **critical path** (`critical: true`, `slack_days ≤ 0`).
- **Don't reschedule other people's tasks unasked.**

### 1.4c Tags and requirements
These are **distinct** concepts; don't mix them up.

**Tags** (lightweight categories for filtering):
- Check `pm_get_project { view: "tags", projectId }` and **reuse existing tags** instead of inventing synonyms.
- On `pm_update_task { tags }`, the array **replaces all previous tags** (include existing tags when adding one; `[]` clears all; omitting leaves them untouched). Max **10** per task.
- Search with `pm_list_tasks { tags: ["security"] }` or `search: "#security"`.

**Requirements** (verifiable project criteria in the **Info** tab):
- `pm_get_project { view: "requirements", projectId, onlyPending? }` → `RQ-003`, status, and coverage (`tasks: "done/linked"`).
- `pm_manage_requirement { action: "add", projectId, title, description? }`: a **verifiable** condition ("Authentication is mandatory in local mode"), not a task.
- `pm_manage_requirement { action: "update", projectId, requirementId, met }`: set `met: true` **only after verifying it holds** (same bar as `done`).
- **Link tasks to requirements** (`requirements: ["RQ-001"]` in `pm_create_tasks` or `pm_update_task`; replacing on update). Marking a task `done` does **not** automatically mark the requirement as met.

### 1.4d Project notes (ideas, bugs, info, improvements)
A **note** (`N-003`, **Notes** tab) captures an unrefined idea, bug, context note, or improvement (`group`: `idea` | `bug` | `info` | `improvement`; `status`: `open` | `converted` | `archived`). Separate from task annotations (`pm_write_note(scope:"task")`).
- `pm_read_notes { scope: "project", projectId, status?, group?, all? }` → open notes by default.
- `pm_read_notes { scope: "project", projectId, noteId }` → read full note before detailing.
- `pm_write_note { scope: "project", action: "add", projectId, title, content?, group?, tasks? }` → record new notes.
- **Detailing a note into concrete tasks:** read with `pm_read_notes`, then call **`pm_create_tasks { projectId, tasks: [...], noteId, markNoteConverted: true }`** to create all tasks, pin them to the note, and mark it `converted` atomically.
- Mere reference pinning (`pm_write_note { scope: "project", action: "update", addTasks }`) does **not** change status to `converted`. `action: "delete"` only if asked.

### 1.4e Projects and MarQuicks (lightweight dependent mini-projects)
A **MarQuick** is a lightweight mini-project under a root project (maximum depth **1**): ideal for small, self-contained initiatives (promo videos, marketing posts, short sprints, experiments, focused cleanups) without cluttering the main workspace board or consuming root `activeProjects` slots.

- **Per-agent opt-in permission required:** creating or editing projects and MarQuicks requires a workspace admin to enable **"Create & edit projects (no delete)"** for this agent in the Agents panel. When disabled, the server returns `TOOL_FORBIDDEN`: inform the user and do not retry.
- **CLI (preferred when `marqd` is live):**
  - Root projects: `marq project list [--status S]`, `marq project create "<name>" [--objective "..."] [--priority P] [--repo URL]`, `marq project edit <id> [--name ...] [--status ...] [--objective ...]`.
  - MarQuicks: `marq quick list [--project <parentId>]`, `marq quick create "<name>" [--project <parentId>] [--objective "..."] [--from-note N-005] [--task "Step 1"] [--task "Step 2"]`, `marq quick edit <marquickId> [--status ...]`.
- **MCP v2:**
  - `pm_get_project { view: "list"|"marquicks", parentProjectId?, status? }`.
  - `pm_manage_project { action: "create"|"update", kind: "project"|"marquick", ... }` (for `kind: "marquick"`, atomically creates the MarQuick, inserts initial tasks, and marks the parent `fromNoteId` note as `converted`).
- **Scope inheritance & plan limits:** an agent scoped to parent project `P` automatically inherits access to `P`'s MarQuicks. On the Free plan, MarQuicks have a separate quota (**5 active MarQuicks per parent project** and **25 tasks per MarQuick**; unlimited on Pro). Promoting a MarQuick to a full root project (`promote`) is human-only in the web UI.
- **No deletion:** agents can **never** delete projects or MarQuicks (strictly blocked across MCP, REST, services, and CLI with `AGENT_PROJECT_DELETE_FORBIDDEN` / `E_PROJECT_DELETE_FORBIDDEN`).

### 1.5 Progress, blocking questions, time, and alerts
- **During an active task (CLI-first):**
  - `marq log "<decision, finding, or milestone>" [--level info|warn|error]` — records progress on the timeline with zero MCP tokens.
  - `marq step "<sub-step>" [--status done|skipped]` — updates live progress steps visible in the web UI.
  - `marq ask --task <id|ref> --session <your_session_id> --blocking [--timeout 600] [--options "Option A,Option B"] --json "<question>"` — whenever you need a product/architecture decision, confirmation, or to resolve a blocker (e.g. `409 CI_VERIFICATION_REQUIRED`), ask directly in MarQ (surfaced in the Notification Bell, Overview *Needs Attention*, and Task Detail) and wait for the real-time WebSocket reply instead of guessing. **Automatic deferred & offline delivery:** if `--blocking` times out (e.g. >10 min), you omit `--blocking`, or `marqd` was offline, once the human replies MarQ automatically enqueues an HMAC-signed `question_answered` dispatch (`plan_only`, no extra confirmation) targeted at your `--session`, waking your background `marq wait` immediately or auto-pulling on reconnect so late answers are never lost. **Mandatory for Web → Local dispatches (`marq wait` / "Send to agent"):** the user may be on the MarQ web/mobile UI rather than watching your IDE chat, so always ask/confirm via `marq ask --blocking` (or non-blocking `marq ask` when releasing the turn to resume via `marq wait`) with clear options instead of replying only in IDE chat. *(In the CLI, always put flags `--task`, `--session`, `--blocking`, `--options`, `--json` **before** the question text.)*
- **Over MCP v2 (when not using CLI or targeting another task):**
  - `pm_ask_question` / `pm_list_questions`: ask blocking or informational human questions tied to a task and read their reply (pass `questionId` to fetch one).
  - `pm_write_note { scope: "task", action: "add", taskId, content, category }`: decisions, bugs, risks, prerequisites, architecture notes (`category`: `future_idea`, `bug`, `prerequisite`, `risk`, `architecture`, `general`). No lease required.
  - `pm_update_task { taskId, logTimeMinutes }`: only known actual time (measured or user-reported); never guess.
  - `pm_manage_notifications { action: "broadcast", ... }`: only high-signal human alerts (deploy, critical blocker); never use as a log.
  - `pm_get_notifications` with `agent:<id>` at the start of long sessions, and `pm_manage_notifications { action: "mark_read", notificationId, userId }` once handled.

### 1.5b History, annotations, GitHub & CI verification
- `pm_get_task { taskId, include: ["timeline","verifications","future_notes"] }`: fetches task details together with transition history (Free plan hides events older than 30 days), CI verification status (`none` | `pending_verification` | `verified` | `failed`), linked branches/PRs/commits, and task annotations in 1 call.
- `pm_read_notes { scope: "task", taskId }`: read task annotations before picking up someone else's task.
- `pm_inspect_github_repo { repositoryUrl }`: only to bootstrap or rescue a project (Pro plan; also works on private repos when the GitHub App is connected). Present suggested tasks to the user before creating them.
- **Mandatory GitHub commit & branch reference convention:** always include the task reference code in commit messages (e.g. `feat(R-093): ...` or `[CF-19]`) and/or branch names (`agent/R-093-...`) so MarQ's GitHub App automatically links every commit and GitHub Actions run to the task. When `require_ci_for_done` is active on a project, move the task to `review` after pushing and let the CI webhook close it automatically on green.

### 1.5c Bidirectional Web → Local dispatch (deterministic `marqd` supervisor with `agent_profiles` & opt-in `marq wait`)
When connected to the local daemon (`marqd`):
- **Primary recommended mode — Deterministic supervisor (`agent_profiles` in `~/.marq/config.json`):**
  - `marqd` is the single listener against MarQ Cloud, routes dispatches by `(project_id, task_id, agent_profile)`, acquires the task lease before invoking the model, prepares an isolated `git worktree` (or bound directory), persists `task_id ↔ cli_session_id` in `~/.marq/task_sessions.json` (`0600`) to resume follow-up turns and `question_answered` replies via `--resume`, and runs an independent Post-Exit Gate (real MarQ task state + optional local test/build gate) to catch silent failures.
  - In this mode you **do not need** to keep `marq wait` running or remember to re-arm it; inside an ephemeral worker simply complete the task, verify tests, and update MarQ via `marq done` or `marq block` (or `marq ask --blocking` when human input is needed).
- **Secondary opt-in mode — Attach an interactive IDE session (`marq wait` / `await_dispatch`):**
  - Use this **only when the user explicitly asks to hook this open interactive IDE chat** (or when `agent_profiles` / `spawn_cmd` is not configured and you want Web → Local dispatches delivered to this chat):
    1. Launch `marq wait --session <your_session_id> --json` in the background (0% CPU, 0 tokens, auto-reconnect) using your own `--session` for multi-session isolation.
    2. When woken by a dispatch or `question_answered` reply, ask blocking questions via `marq ask --task <task_id> --session <your_session_id> --blocking --options "..." --json "<question>"`, and re-arm `marq wait` only while the user wants interactive listening enabled.
- **Session-level task assignment (`ai:<node>/<session>`):** tasks assigned to `ai:<slug>/<external_session_id>` and dispatches carrying your `target_session_id` route exclusively to your inbox; never steal or execute dispatches targeted at another session.
- **Claude Code Channels (`notifications/claude/channel`) / Local MCP (`127.0.0.1:4317/mcp`):** opt-in interactive alternatives (`register_agent` and on-demand `await_dispatch` <= 10 s); `marq attach [--project ID] [--role R]` binds an interactive terminal to `marqd`'s local inbox.
- When handling a `dispatch_job` (`execute_task`, `triage_note`, `replan_project`, `question_answered`), strictly respect the bound workspace and write policy (`confirm` vs `auto`).

### 1.6 What agents are not allowed to do (via MCP / CLI)
- **Never delete projects or MarQuicks** (and never promote a MarQuick to a root project — `promote` is human-only).
- **There are no MCP tools to delete tasks.**
- Creating or editing projects and MarQuicks is only allowed when a workspace admin enables **"Create & edit projects (no delete)"** for this agent. If disabled or if a project doesn't exist and shouldn't be created, ask the user; never substitute another project.

### 1.7 Security
- Credentials (`marq_live_…`, `signing_secret`, `mpair_…` codes) are secrets: never write them to commits, repo files, tasks, notes, logs, or chat replies.
- On authentication, permission, or security-boundary errors (`401`, `403`, workspace/HMAC rejection), **never retry in a loop or look for shortcuts**: report the exact error and stop.

---

## 2. Commands

Interpret natural-language triggers in English or Spanish (`marq it`, `haz un marq`, `marq status`, `marq next`) the same way.

### `marq it` — sync the whole project with MarQ
Updates the board to match what actually happened in the repository and conversation.

**Step 0 — Identify the project**
1. Check `marq health` if you have a terminal (to know whether CLI is active for your current task).
2. `pm_get_project { view: "list" }` and select the project matching the repo/folder or user input (`marq it casal-finance`). Ask once if ambiguous.

**Step 1 — Read the board (cheaply)**
- `pm_get_project { view: "brief", projectId }` for a ~500-token startup brief (or `view: "tree", limit: 0` for counts, notes, and requirements).
- `pm_list_tasks` with `status: ["in_progress","review","blocked"]`, plus `status: ["todo"]` (`limit: 25`) only if needed to match new work.

**Step 2 — Gather real evidence**
- `git log`, `git status`, `git diff --stat`, commit/branch references (`CF-19`, `R-015`).
- Actual test/build results from this session (never fabricate verification).
- Conversation decisions and local planning docs if present.

**Step 3 — Reconcile**

| Situation | Action in MarQ |
|---|---|
| Existing task, finished **and verified** | → `done` (`marq done` if active CLI task, else `pm_update_task { status: "done", summary, releaseLease: true }`) |
| Existing task, implemented but unverified | → `review` (`pm_update_task { status: "review", summary, releaseLease: true }`) |
| Existing task, work started | → `in_progress` |
| `in_progress` task with no activity or reason | propose moving back to `todo` (ask first) |
| Blocker found | `marq block --reason "..."` or `pm_update_task { blockerDescription, releaseLease: true }` |
| Work done or pending without tasks | create atomically via `pm_create_tasks` |
| Decision, risk, or idea on a task | `marq log "..."` or `pm_write_note { scope: "task", action: "add" }` |
| Known actual time | `pm_update_task { logTimeMinutes }` |

**Step 4 — Apply**
- With clear evidence, **apply directly** without asking per task.
- **Ask once first** (with the proposed list) when creating **more than 10** tasks, when matching is ambiguous, or when moving a task backward in status.
- For MCP writes: `pm_task_lock(action:"acquire")` → `pm_update_task(..., releaseLease: true)` one task at a time, always releasing on error. Skip tasks leased by another agent and list them in the summary.

**Step 5 — Short final report**
```
marq it · <Project>
✔ Done:        CF-19 → done · CF-21 → review
▶ In progress: CF-22 → in_progress
⛔ Blocked:    CF-24 (Supabase unreachable)
＋ Created:    CF-31 "Add RLS to ledger" (high)
⏱ Time:        CF-19 +45 min
⚠ Skipped:     CF-20 leased by agent:other until 13:40
Board now: 19 todo · 2 in progress · 1 review · 1 blocked
```

### Other commands

| Command | Action (CLI-first when `marqd` is live, MCP v2 fallback) |
|---|---|
| `marq it <project>` | Same as `marq it` targeting a specific project |
| `marq plan` / `marq it --dry` | Steps 0–3 and show the proposal **without writing anything** |
| `marq status` | If active task in daemon: `marq status` (CLI). For project overview: `pm_get_project { view: "brief", projectId }` |
| `marq next [--tag T]` | **CLI:** `marq next [--tag T]` (auto-claims & leases). **MCP fallback:** `pm_list_tasks(available:true, sort:"priority", limit:5)` → propose → `pm_task_lock(action:"acquire")` → `pm_update_task(status:"in_progress")` |
| `marq start <ref>` | `pm_get_task` → `pm_task_lock(action:"acquire")` → `pm_update_task(status:"in_progress")` (keep lease while working) |
| `marq log <text>` | **CLI:** `marq log "<text>" [--level info\|warn\|error]`. For explicit time logging (`marq log <ref> 30m`): `pm_update_task { logTimeMinutes }` |
| `marq step <name>` | **CLI:** `marq step "<name>" --status done\|skipped` |
| `marq project list\|create\|edit` | **CLI:** manage root projects (opt-in, no delete). **MCP fallback:** `pm_get_project(view:"list")`, `pm_manage_project(kind:"project")` |
| `marq quick list\|create\|edit` | **CLI:** manage MarQuicks under a parent project (`--project`, `--from-note`, repeatable `--task`; no delete). **MCP fallback:** `pm_get_project(view:"marquicks")`, `pm_manage_project(kind:"marquick")` |
| `marq ask <question>` | **CLI (preferred for Web → Local dispatches):** `marq ask --task <id\|ref> --session <id> --blocking [--options "A,B"] --json "<question>"`. **MCP fallback:** `pm_ask_question` / `pm_list_questions(questionId)` |
| `marq done [ref] [summary]` | Verify first (tests/commit). **CLI (active task):** `marq done --summary "<summary>" [--pr URL]`. **MCP:** `pm_update_task { status: "done", summary, releaseLease: true }`. Use `review` if unverified |
| `marq block [ref] <cause>` | **CLI (active task):** `marq block --reason "<cause>"`. **MCP:** `pm_update_task { blockerDescription: "<cause>", releaseLease: true }` |
| `marq add <title>` | Search duplicates → `pm_create_tasks` |
| `marq note <ref> <text>` | `pm_write_note { scope: "task", action: "add" }` (annotation on **one task**) |
| `marq idea <text>` | `pm_write_note { scope: "project", action: "add" }` (quick project note; check duplicates with `pm_read_notes` first) |
| `marq notes [N-003]` | `pm_read_notes { scope: "project" }` (≤5-line summary) or pass `noteId` for one note |
| `marq detail <N-003>` | `pm_read_notes { scope: "project", noteId }` → **propose** breakdown → on approval, create atomically via `pm_create_tasks { noteId, markNoteConverted: true }` or turn into a MarQuick via `marq quick create ... --from-note N-003` / `pm_manage_project { action: "create", kind: "marquick", fromNoteId }` |
| `marq find <text>` | `pm_list_tasks { search }` (`#tag` searches by tag) |
| `marq tag <ref> <tags>` | `pm_get_project { view: "tags", projectId }` to reuse existing tags, then `pm_update_task { tags }` (preserving existing ones) |
| `marq reqs [RQ-003]` | `pm_get_project { view: "requirements", projectId }` (≤3-line summary) or `pm_list_tasks { requirements: ["RQ-003"] }` |
| `marq mine` | `marq status` (CLI) + `pm_get_locks` and `pm_list_tasks { assignedTo }` |
| `marq schedule` | `pm_get_schedule` (≤5-line summary: span, conflicts, critical path, overdue, unscheduled) |
| `marq plan-dates` | Propose dates per 1.4b and, on approval, apply with `pm_manage_schedule { action: "schedule_tasks" }` |
| `marq metrics` | `pm_get_project { view: "metrics", projectId }` (≤5-line summary) |
| `marq history <ref>` | `pm_get_task { taskId, include: ["timeline","future_notes"] }` in 3–4 lines |
| `marq inspect <owner/repo>` | `pm_inspect_github_repo` → summarize and **propose** tasks without creating until approved |
| `marq attach` | **CLI:** `marq attach [--project ID]` (or `register_agent` + `await_dispatch` over local MCP) |
| `marq release` | Release all your open leases (`pm_get_locks` → `pm_task_lock { action: "release" }`) |

---

## 3. Recommended flow in a normal session

1. **At start:** run `marq health --json` once. Use the CLI for daily execution (`marq status`, `marq next`), and `pm_get_project { view: "brief", projectId }` when you need full board context in 1 call (~500 tokens). Only launch `marq wait --session <your_session_id> --json` if the user wants interactive IDE listening (when `agent_profiles` supervisor is not handling dispatches).
2. **While working:** record milestones with `marq log` and `marq step` (0 MCP tokens). For genuine blocking product/design questions, use `marq ask --blocking`. Always include the `R-XXX` reference in commits and branches so GitHub links them automatically.
3. **When planning multiple tasks or detailing notes:** use `pm_create_tasks` in one atomic call.
4. **When done:** verify with tests/build → `marq done --summary "..."` (or `pm_update_task { status: "done"|"review", summary, releaseLease: true }`).
5. **At session end or after major commits:** `marq it`.

## 4. Common errors

| Response | What to do |
|---|---|
| `locked_by_other` / task busy | Skip to another task; report owner and `retry_after_seconds` |
| `409 Stale Epoch` / `lock_expired` / `stale_lock` | Re-acquire via `pm_task_lock(action:"acquire")` and retry **once** without overwriting another session |
| `409 CI_VERIFICATION_REQUIRED` | Project requires green GitHub CI before closing. Leave the task in `review`, push commits referencing `R-XXX`, inspect via `pm_get_task { taskId, include: ["verifications"] }`, and let the CI webhook close it automatically. When executing a Web → Local dispatch, ask directly inside MarQ via `marq ask --task <id> --blocking --options "..."` how the user prefers to close it (admin override vs CI verification branch/commit) |
| `lock_required` | Acquire first with `pm_task_lock(action:"acquire")` (or use `marq next` in CLI) and resend with `leaseId` + `fencingToken` (auto-injected via local `marqd`) |
| `dependencies_unmet` | Complete predecessors first or tell the user |
| `agent_identity_required` | Session is not using a dedicated agent token; tell the user |
| `plan_limit_reached` / `plan_feature_unavailable` (HTTP 402) | Plan limit reached (`resource`, `limit`, `used`). **Never retry or work around it.** Inform the user and continue with allowed actions |
| `project_read_only` / `collaborator_read_only` / `agent_suspended_by_plan` (403) | Read-only due to plan limit. Do not attempt writes another way; tell the user |
| `TOOL_FORBIDDEN` (projects/MarQuicks) | This agent does not have "Create & edit projects (no delete)" enabled. Ask an admin to enable it in the Agents panel and do not retry |
| `AGENT_PROJECT_DELETE_FORBIDDEN` / `E_PROJECT_DELETE_FORBIDDEN` | Agents can never delete projects or MarQuicks; tell the user to delete it in the web UI if intended |
| `INVALID_PARENT_PROJECT` | Max depth 1: a MarQuick can only depend on a standard root project, never another MarQuick |
| `401` / `403` / workspace or HMAC rejection | Credential, permission, or unbound workspace error. Report the exact message and stop |

## 5. Never do
- Chain multiple MCP calls (`pm_task_lock`, `pm_update_task`, `pm_write_note`) when `marq` CLI + `marqd` are live and do it in 1 command.
- Create tasks one by one in a loop when `pm_create_tasks` can create the whole plan atomically in 1 call.
- Fetch the full tree of a large project instead of `pm_get_project { view: "brief" }`.
- Mark `done` or `met: true` without real verification.
- Create duplicate or vague tasks ("misc fixes").
- Leave leases open on exit or override another agent's lease.
- Write tokens, API keys, or secrets into MarQ, logs, or the repository.
- Retry or bypass a plan limit (`plan_limit_reached`).
