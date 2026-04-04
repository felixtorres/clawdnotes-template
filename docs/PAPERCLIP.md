---
type: resource
tags: [automation, orchestration, ai-agents, reference]
---

# Paperclip Integration Guide

Use [Paperclip](https://github.com/paperclipai/paperclip) as a multi-agent orchestration layer for your vault and project repos.

## TL;DR

Paperclip coordinates multiple AI agents across your repos. You set goals, a CEO agent breaks them into tasks, and per-repo agents execute autonomously. Your vault stays the knowledge hub; Paperclip is the work execution layer.

---

## Architecture

```
You (Board Operator — Paperclip UI at localhost:3100)
  └── CEO Agent (claude_local)
       │   cwd: your vault root
       │   Reads project notes for cross-project context
       │   Decomposes goals → tasks → assigns to agents
       │
       ├── Project A Dev (claude_local)
       │     cwd: ~/Workspace/project-a
       │     Wakes on assignment, does the work, updates status
       │
       ├── Project B Dev (claude_local)
       │     cwd: ~/Workspace/project-b
       │
       └── ... (one agent per active repo)
```

**Two systems, clean separation:**

| System | Responsibility |
|--------|---------------|
| **Vault + Clawdbot/OpenClaw** | Knowledge management — daily notes, research, project tracking, inbox processing, sync |
| **Paperclip** | Work execution — goal decomposition, task routing, agent coordination, budget tracking |

---

## Prerequisites

- Node.js 20+
- pnpm 9.15+ (`npm install -g pnpm`)
- Claude Code CLI installed and authenticated
- Your vault set up with project folders in `2-Projects/`

---

## Setup

### 1. Install Paperclip

```bash
npx paperclipai onboard --yes
```

This gives you:
- Local server at `http://127.0.0.1:3100`
- Embedded PostgreSQL (zero config)
- React dashboard UI
- Automatic database backups

### 2. Create Your Company

Open `http://127.0.0.1:3100` and create a company. Set a high-level goal that describes what you're working toward.

### 3. Create the CEO Agent

In the Paperclip UI, create your first agent:

| Setting | Value |
|---------|-------|
| **Name** | CEO |
| **Adapter** | `claude_local` |
| **Working directory** | Your vault root (e.g. `~/Documents/my-vault`) |
| **Heartbeat timer** | 1800s (30 min) |
| **Wake on assignment** | Yes |
| **Timeout** | 600s (10 min) |

The CEO lives in the vault so it can read `2-Projects/*/README.md` and `tasks.md` for context before delegating work.

**CEO prompt template example:**
```
You are the CEO of a personal development workshop. Your job is to break down
company goals into concrete tasks and assign them to the right project agents.

Before delegating, read the relevant project README and tasks.md in 2-Projects/
to understand current state. Only assign work that moves toward the company goal.

Assign engineering tasks to the project-specific dev agent. If no agent exists
for a project, request to hire one.
```

### 4. Create Project Agents

For each active project repo, create a dev agent:

| Setting | Value |
|---------|-------|
| **Name** | `<project>-dev` (e.g. `my-app-dev`) |
| **Adapter** | `claude_local` |
| **Working directory** | The project repo path |
| **Heartbeat timer** | Disabled (0) |
| **Wake on assignment** | Yes |
| **Timeout** | 900s (15 min) |
| **Budget** | Set a monthly cap |

Create a corresponding Paperclip project with workspace config pointing to the repo.

**Project agent AGENTS.md example** (place in the project repo):
```markdown
## Git Workflow
- Always work on feature branches (never main)
- Commit with descriptive messages
- Push and create PRs via `gh pr create`
- Merge PRs if CI passes via `gh pr merge --auto`
- Co-author: Co-Authored-By: Paperclip <noreply@paperclip.ing>

## Before Starting Work
- Read README.md for project context
- Run tests to confirm baseline passes
- Check git status for clean working tree
```

### 5. Set Goals and Let It Run

1. Set a company goal in the dashboard (e.g. "Ship feature X for project-a")
2. CEO wakes on heartbeat, proposes a strategy
3. You approve the strategy
4. CEO creates tasks, assigns to the right project agent
5. Project agent wakes, does the work, commits, pushes, creates PR
6. Monitor progress in the dashboard

---

## How It Works

### Heartbeat Model

Agents don't run continuously. They wake in **heartbeats** — short execution windows:

1. **Timer** — scheduled interval (CEO every 30 min)
2. **Assignment** — new task assigned to the agent
3. **Mention** — @-mentioned in an issue comment
4. **Manual** — you click "Invoke" in the UI

Each heartbeat: agent checks assignments → picks a task → checks it out → does the work → updates status → exits.

### Delegation Flow

```
You set a company goal
  → CEO wakes on heartbeat
  → CEO proposes strategy (approval required)
  → You approve
  → CEO breaks goals into tasks, assigns to agents
  → Agents wake on assignment
  → Agents execute, commit, push, PR
  → CEO monitors progress on next heartbeat
```

### Governance

- **CEO strategy** requires your approval
- **Hiring new agents** requires your approval
- **Budget caps** per agent prevent runaway spending
- **Audit trail** — every mutation logged
- You can **pause or terminate** any agent from the dashboard

---

## Agent Autonomy Levels

Configure per-agent based on your risk tolerance:

| Level | What the agent can do | Good for |
|-------|----------------------|----------|
| **Supervised** | Code, commit locally — stops before push | High-stakes repos |
| **Semi-autonomous** | Commit, push to feature branches, create PRs — you merge | Moderate risk |
| **Full autonomous** | Commit, push, create PRs, auto-merge if CI passes | Low-stakes or well-tested repos |

Set autonomy via the agent's `AGENTS.md` instructions in its working directory.

---

## Running Paperclip as a Service

To keep Paperclip running in the background:

```bash
# Option 1: systemd user service
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/paperclip.service << 'EOF'
[Unit]
Description=Paperclip AI Orchestrator

[Service]
ExecStart=/usr/bin/npx paperclipai run
Restart=on-failure

[Install]
WantedBy=default.target
EOF

systemctl --user enable --now paperclip
```

```bash
# Option 2: Just run it in a terminal
npx paperclipai run
```

---

## Key Concepts

| Concept | What it means |
|---------|--------------|
| **Company** | Top-level org — has a goal, agents, budget |
| **Agent** | An AI worker (Claude Code, Codex, etc.) with a role and cwd |
| **Issue** | A unit of work with status lifecycle: `backlog → todo → in_progress → in_review → done` |
| **Heartbeat** | A short execution window for an agent |
| **Routine** | A recurring scheduled task (like cron but with run logs and budget tracking) |
| **Checkout** | Atomic task claim — only one agent can own a task at a time |

---

## Integration with Vault Automation

Paperclip and your vault automation (Clawdbot/OpenClaw) serve different purposes:

- **Vault automation** handles knowledge management: daily notes, inbox processing, sync, weekly review
- **Paperclip** handles work execution: goal decomposition, task routing, multi-agent coordination

They can coexist cleanly. The CEO agent's cwd is the vault, so it can read project notes for context. But vault maintenance stays with your existing cron-based automation.

**Optional bridge (advanced):** Create a Paperclip routine that syncs issue status back to vault `tasks.md` files nightly. This keeps the vault as your single source of truth while Paperclip drives execution.

---

## Useful Commands

```bash
# Start the server
npx paperclipai run

# Health check
curl http://127.0.0.1:3100/api/health

# List companies
curl http://127.0.0.1:3100/api/companies

# Trigger a manual heartbeat
npx paperclipai heartbeat run --agent-id <agent-id>

# Run diagnostics
npx paperclipai doctor

# Reconfigure
npx paperclipai configure
```

---

## Further Reading

- [Paperclip GitHub](https://github.com/paperclipai/paperclip)
- [Core Concepts](https://github.com/paperclipai/paperclip/blob/master/docs/start/core-concepts.md)
- [Agent Runtime Guide](https://github.com/paperclipai/paperclip/blob/master/docs/agents-runtime.md)
- [Delegation Guide](https://github.com/paperclipai/paperclip/blob/master/docs/guides/board-operator/delegation.md)
