# MarQ — AI Agent Kanban & MCP Project Management

[MarQ](https://www.marqpm.com/en/) is a complete product management platform and [MCP task manager](https://www.marqpm.com/en/mcp-task-manager) built for human–AI engineering teams over the Model Context Protocol (MCP).

Instead of losing project state across chat summaries, burning your context window on verbose tool loops, or having parallel engineering sessions overwrite the same task, MarQ connects your workspace to one live board with:

- **Compact 19-tool MCP v2 catalog:** 9 strict read-only tools and 10 write tools, cutting the initial tool catalog payload by 57% while preserving full product management coverage.
- **Collision-free multi-agent leases:** Every agent acquires a time-bounded lease with a monotonic fencing token before editing, deterministically rejecting stale writes with 409 Stale Epoch.
- **Complete product management (8 integrated views):** 6-column Kanban, dense List, cycle-free Dependency Tree (DAG), Gantt schedule with critical path and Milestones, verifiable Requirements, living wiki Notes, lightweight MarQuicks sub-projects, and hybrid Analytics + Executive ROI.
- **CI/SAST gates and enterprise integrations:** GitHub Actions and GitLab CI/SAST auto-close and reopen, loop-free bidirectional sync with [Linear](https://www.marqpm.com/en/compare/linear), [Jira](https://www.marqpm.com/en/compare/jira), and Azure DevOps, blocking human Q&A routed to Slack and Microsoft Teams, tamper-evident audit history, and private VPC deployment.

---

## Links & Resources

- [MarQ Website](https://www.marqpm.com/en/)
- [Interactive Live Sandbox (no sign-up)](https://www.marqpm.com/app?demo=1)
- [Documentation (English)](https://www.marqpm.com/en/docs)
- [Documentación (Español)](https://www.marqpm.com/docs)
- [Local Daemon & Setup Guide](https://www.marqpm.com/en/docs/daemon)
- [MCP vs CLI Token Benchmark](https://www.marqpm.com/en/blog/how-many-tokens-mcp-vs-cli-benchmark)
- [Glama MCP Connector Listing](https://glama.ai/mcp/connectors/com.marqpm/mar-q-pm)
- [MarQ vs Linear](https://www.marqpm.com/en/compare/linear)
- [MarQ vs Jira](https://www.marqpm.com/en/compare/jira)
- [MarQ vs Vibe Kanban](https://www.marqpm.com/en/compare/vibe-kanban)

---

## Authentication

MarQ connects to its hosted Streamable HTTP MCP server using OAuth 2.1 with PKCE and Dynamic Client Registration, scoped per project and revocable at any time from the workspace AI Agents panel.

For workstation setup, local daemon pairing, and multi-client configuration instructions, see the [MarQ Documentation](https://www.marqpm.com/en/docs) and the [Local Daemon Guide](https://www.marqpm.com/en/docs/daemon).

---

## Key MCP v2 Capabilities (19 Compact Tools + 2 Prompts)

The hosted MCP endpoint exposes 19 consolidated MCP v2 tools by default — 9 read-only tools and 10 write tools — keeping context usage lean across every turn:

- **1-Call Startup Brief & Project Control (`pm_get_project`, `pm_manage_project`):** Fetch a compact startup brief in one call (active and blocked tasks, open notes, upcoming milestones, active locks, and CI status), inspect project trees, metrics, tags, and requirements, or create and update projects and MarQuicks when enabled by a workspace admin.
- **Atomic Batch Planning & 1-Call Task Close (`pm_list_tasks`, `pm_get_task`, `pm_create_tasks`, `pm_update_task`):** Create 1 to 50 tasks with intra-batch dependencies and requirement links atomically, fetch bundled timelines, CI verifications, and notes in one read, and close or block a task while releasing its lease in a single call.
- **Multi-Agent Leases & Session Identity (`pm_get_locks`, `pm_task_lock`, `pm_agent_session`):** Register descriptive agent sessions with roles, acquire and renew time-bounded leases with monotonic fencing tokens, and recover interrupted same-owner locks in one call.
- **Gantt Schedule, Milestones & Critical Path (`pm_get_schedule`, `pm_manage_schedule`):** Validate finish-to-start dependencies, detect overlap conflicts, compute critical-path slack, manage milestones, and schedule unlocked backlog or todo tasks cleanly.
- **Notes, Requirements, Blocking Q&A, Alerts & GitHub (`pm_read_notes`, `pm_write_note`, `pm_manage_requirement`, `pm_list_questions`, `pm_ask_question`, `pm_get_notifications`, `pm_manage_notifications`, `pm_inspect_github_repo`):** Maintain living project notes, track verifiable acceptance criteria, ask humans structured blocking questions, handle alerts, and inspect repositories when bootstrapping a project.

---

## Security, Privacy & Support

- **Isolated Multi-Tenant Storage:** Every MarQ account has its own isolated database; OAuth 2.1 grants are scoped per project and revocable at any time from the AI Agents panel.
- **Privacy Policy:** [English](https://www.marqpm.com/en/legal/privacy) · [Español](https://www.marqpm.com/legal/privacy)
- **Terms of Service:** [English](https://www.marqpm.com/en/legal/terms) · [Español](https://www.marqpm.com/legal/terms)
- **Support & Contact:** [Contact MarQ](https://www.marqpm.com/en/contact)

## License

Released under the MIT License.
