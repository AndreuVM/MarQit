# MarQ — AI Agent Kanban & MCP Project Management (MCP Server + `marqd` CLI + Skill)

[![MarQ PM MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.marqpm/mar-q-pm/badges/score.svg)](https://glama.ai/mcp/connectors/com.marqpm/mar-q-pm)

**MarQ** ([marqpm.com](https://www.marqpm.com/en/)) is a complete product management platform and **[MCP task manager](https://www.marqpm.com/en/mcp-task-manager)** built for **human–AI engineering teams** over the **Model Context Protocol (MCP)** and the local **`marqd`** Go daemon.

Instead of losing project state across chat summaries, burning your context window on verbose MCP loops, or having parallel coding agents overwrite the same task, MarQ connects **[Claude Code](https://www.marqpm.com/en/integrations/claude-code)**, **[Cursor, Windsurf, Codex](https://www.marqpm.com/en/integrations/cursor)**, **Gemini CLI**, and **Antigravity** to one live board with:

- **95% fewer tokens per task (measured with `o200k_base`):** 125 tokens via the local `marq` CLI (`marq next` → `marq log` → `marq done`) vs. 2,372 tokens over 7 direct MCP tool calls ([read the full benchmark](https://www.marqpm.com/en/blog/how-many-tokens-mcp-vs-cli-benchmark)).
- **Collision-free multi-agent leases (`409 Stale Epoch`):** Every agent acquires a time-bounded lease with a monotonic fencing token before editing (50/50 single-winner concurrency test across 20 parallel sessions).
- **Complete product management (8 integrated views):** 6-column Kanban, dense List, cycle-free Dependency Tree (DAG), Gantt schedule with critical path & Milestones, verifiable Requirements (`RQ-*`), living wiki Notes (`N-*`), lightweight **MarQuicks** sub-projects, and hybrid Analytics + Executive ROI.
- **CI/SAST gates & enterprise integrations:** GitHub Actions & GitLab CI/SAST auto-close/reopen, loop-free bidirectional sync with **[Linear](https://www.marqpm.com/en/compare/linear)**, **[Jira](https://www.marqpm.com/en/compare/jira)**, and Azure DevOps, live `marq ask --blocking` routing to Slack (Block Kit) and Microsoft Teams (Adaptive Cards), SHA-256 chained Audit Log, and private VPC deployment.

---

- **Hosted MCP Endpoint (Streamable HTTP):** `https://www.marqpm.com/mcp` *(19 compact MCP v2 tools by default; append `?compat=v1` for the legacy 49-tool catalog)*
- **Authentication:** OAuth 2.1 with PKCE (Dynamic Client Registration, scoped per project) **or** per-agent Bearer token (`marq_live_...`)
- **Interactive Live Sandbox (no sign-up):** [marqpm.com/app?demo=1](https://www.marqpm.com/app?demo=1)
- **Local Daemon (`marqd`) & CLI (`marq`):** [Daemon & CLI Guide](https://www.marqpm.com/en/docs/daemon)
- **Documentation:** [English](https://www.marqpm.com/en/docs) · [Español](https://www.marqpm.com/docs) · [Guía de la skill en español](./docs/guia-skill-es.md)
- **Comparisons:** [MarQ vs Linear](https://www.marqpm.com/en/compare/linear) · [MarQ vs Jira](https://www.marqpm.com/en/compare/jira) · [MarQ vs Vibe Kanban](https://www.marqpm.com/en/compare/vibe-kanban)

---

## Quick Install

### 1. Claude Code (Plugin: MCP + Skill, or Direct Remote MCP)

Add this repository as a plugin marketplace and install `marqpm`:

```text
/plugin marketplace add AndreuVM/MarQit
/plugin install marqpm@marqit
```

Or add the hosted Streamable HTTP MCP server directly:

```bash
claude mcp add --transport http marqpm https://www.marqpm.com/mcp
```

### 2. Local `marqd` Daemon & `marq` CLI (Recommended — 95% Fewer Tokens + Git Worktrees)

Pair your workstation in 1 command to get the sub-10 ms local MCP proxy (`127.0.0.1:4317/mcp`), compact `marq` CLI, isolated per-task git worktrees, `--resume` supervisor, and signed Web → Local dispatch:

```bash
marq init --url https://www.marqpm.com --pair mpair_YOUR_CODE
marq health
marq next
marq log "Endpoint implemented, unit tests green"
marq done --summary "Verified with npm test and production build"
```

See the full [marqd local daemon documentation](https://www.marqpm.com/en/docs/daemon).

### 3. Google Gemini CLI (Extension: MCP + Skill)

```bash
gemini extensions install https://github.com/AndreuVM/MarQit
```

Verify inside Gemini CLI with `/mcp`. Authorize your MarQ account in the browser on first use (or pass an agent token in `~/.gemini/settings.json`).

### 4. Claude.ai & Claude Desktop (Remote Connector)

1. Go to **Settings → Connectors → Add custom connector** (or find **MarQ** in the Connectors Directory).
2. Enter `https://www.marqpm.com/mcp`.
3. Sign in to MarQ and choose which projects this agent is allowed to access.

### 5. Google Antigravity

Install as a plugin (bundles MCP server + `marq` skill), or add to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "marq": {
      "url": "https://www.marqpm.com/mcp",
      "headers": {
        "Authorization": "Bearer marq_live_YOUR_AGENT_TOKEN"
      }
    }
  }
}
```

### 6. Cursor, Windsurf, VS Code & Any MCP Client

Point your MCP client at `https://www.marqpm.com/mcp` (Streamable HTTP) or your local `marqd` proxy (`http://127.0.0.1:4317/mcp`):

```json
{
  "mcpServers": {
    "marq": {
      "type": "http",
      "url": "https://www.marqpm.com/mcp",
      "headers": {
        "Authorization": "Bearer marq_live_YOUR_AGENT_TOKEN"
      }
    }
  }
}
```

To install only the `marq` Agent Skill into any compatible coding agent:

```bash
npx skills add AndreuVM/MarQit
```

---

## What the `marq` Skill Adds (CLI-First + MCP)

Once installed, your coding agents follow a strict **CLI-first + evidence-backed** workflow (in English or Spanish):

| Command | Action |
|---|---|
| `marq health` | Checks whether the local `marqd` daemon is running (<1 ms IPC) |
| `marq it` | Reconciles real repository progress (`git log`, `git status`, tests) with the MarQ board using safe task leases |
| `marq next` | Claims and leases the highest-priority unblocked task (single command, ~125 tokens/task lifecycle) |
| `marq status` | Compact local overview of active task, lease TTL, and blockers (~30 ms, 79 tokens) |
| `marq log "<msg>"` / `marq step` | Records technical progress notes and live sub-steps |
| `marq ask "<q>" --blocking` | Routes a blocking human question to the web UI, Slack, or Microsoft Teams and waits for the reply |
| `marq done --summary "<evidence>"` | Closes the active task only with verified evidence and releases the lease |
| `marq block --reason "<cause>"` | Marks the active task `blocked`, records the root cause, and notifies project members |
| `marq quick` | Lists, creates, or edits lightweight **MarQuicks** sub-projects without cluttering the main roadmap |
| `marq schedule` / `marq reqs` | Inspects Gantt schedules, milestones (`M-*`), critical path, and verifiable requirements (`RQ-*`) |

See [`skills/marq/SKILL.md`](./skills/marq/SKILL.md) (English) and [`docs/guia-skill-es.md`](./docs/guia-skill-es.md) (Español) for the complete agent playbook.

---

## Key MCP v2 Capabilities (19 Compact Tools + 2 Prompts)

`/mcp` exposes **19 consolidated MCP v2 tools** by default — **9 strict read-only tools** (`readOnlyHint: true`) and **10 write/destructive tools** — cutting the `tools/list` handshake payload by **57%** (`23.9 KB` vs. `55.6 KB`) while keeping full legacy compatibility via `/mcp?compat=v1`:

- **1-Call Startup Brief & Project/MarQuick Control (`pm_get_project`, `pm_manage_project`):** Fetch a ~500-token project startup brief (`view: "brief"`: active/blocked tasks, open notes, upcoming milestones, active locks, CI status) in one call, inspect trees/metrics/tags/requirements, or create/update projects and **MarQuicks** (opt-in, no delete).
- **Atomic Batch Planning & 1-Call Task Close (`pm_list_tasks`, `pm_get_task`, `pm_create_tasks`, `pm_update_task`):** Create 1–50 tasks with intra-batch `tempId` dependencies and requirement links atomically, fetch bundled task timelines/CI verifications/notes, and close or block a task + release its lease in a single `pm_update_task(..., summary, releaseLease: true)` call.
- **Multi-Agent Leases, Sessions & Auto-Injection (`pm_get_locks`, `pm_task_lock`, `pm_agent_session`):** Time-bounded leases with monotonic fencing tokens (`409 Stale Epoch`), single-call recovery of interrupted same-owner locks, and automatic `leaseId`/`fencingToken` injection through the local `marqd` proxy.
- **Gantt Schedule, Milestones & Critical Path (`pm_get_schedule`, `pm_manage_schedule`):** Finish-to-start dependency validation, overlap conflict detection, critical-path slack calculation, milestone CRUD, and unlocked scheduling for `backlog`/`todo` tasks.
- **Notes, Verifiable Requirements, Blocking Q&A, Alerts & GitHub (`pm_read_notes`, `pm_write_note`, `pm_manage_requirement`, `pm_list_questions`, `pm_ask_question`, `pm_get_notifications`, `pm_manage_notifications`, `pm_inspect_github_repo`):** Living wiki notes (`N-*`), verifiable acceptance criteria (`RQ-*`), blocking human Q&A routed to Web/Slack/Teams, and SHA-256 chained audit history.
- **Local Daemon Dispatches (`register_agent`, `await_dispatch`):** Available over the local `marqd` MCP proxy (`127.0.0.1:4317/mcp`) for reactive Web → Local execution alongside the deterministic `agent_profiles` supervisor.

---

## Repository Layout

```text
MarQit/
├── .claude-plugin/
│   ├── icon.png               # 512x512 square listing icon
│   ├── plugin.json            # Claude Code / Claude Directory plugin manifest
│   └── marketplace.json       # Claude plugin marketplace catalog
├── .mcp.json                  # Remote Streamable HTTP MCP config for Claude
├── gemini-extension.json      # Google Gemini CLI extension manifest
├── mcp_config.json            # Antigravity MCP server configuration
├── server.json                # Official MCP Registry manifest (com.marqpm/marq)
├── skills/
│   └── marq/
│       └── SKILL.md           # Agent Skill (CLI-first + MCP, open SKILL.md standard)
├── docs/
│   └── guia-skill-es.md       # Spanish reference guide (CLI-first + MCP)
└── LICENSE                    # MIT License
```

---

## Security, Privacy & Support

- **Isolated Multi-Tenant Storage:** Every MarQ account has its own isolated database; OAuth 2.1 grants and agent tokens are scoped per project and revocable at any time from **AI Agents**. Local `marqd` dispatches are signed with HMAC-SHA256 (±60 s anti-replay) and enforce strict Workspace Binding.
- **Privacy Policy:** [marqpm.com/en/legal/privacy](https://www.marqpm.com/en/legal/privacy) · [Política de privacidad](https://www.marqpm.com/legal/privacy)
- **Terms of Service:** [marqpm.com/en/legal/terms](https://www.marqpm.com/en/legal/terms) · [Términos del servicio](https://www.marqpm.com/legal/terms)
- **Support & Contact:** [contact@marqpm.com](mailto:contact@marqpm.com) · [marqpm.com/en/contact](https://www.marqpm.com/en/contact)

## License

Released under the [MIT License](./LICENSE).
