# Claude Swarm Monitor

A real-time monitoring dashboard for Claude Code agent swarms. Visualizes agent hierarchies, task progress, tool usage, and live activity across all running Claude Code instances and their sub-agents.

## Problem

When running Claude Code with teams and sub-agents (via the `Task` tool), there's no visibility into what's happening across the swarm. You can't see:

- Which agents are active, idle, or completed
- What each agent is currently working on
- The parent-child hierarchy of agents
- Task status and ownership across the team
- Tool call activity and patterns
- How long agents have been running
- Message flow between agents

This makes it hard to manage complex multi-agent workflows, debug stalled agents, or understand resource usage.

## Solution

A local web dashboard that passively monitors Claude Code's file system artifacts and (optionally) receives real-time events via hooks, then renders an interactive visualization of the entire agent swarm.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Claude Code Instances                    │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                 │
│  │ Lead     │  │ Sub-agent│  │ Sub-agent│                  │
│  │ Agent    │──│ (Explore)│  │ (Bash)   │                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
│       │              │              │                       │
│       ▼              ▼              ▼                       │
│  Hook Events    Hook Events    Hook Events                  │
└───────┬──────────────┬──────────────┬───────────────────────┘
        │              │              │
        ▼              ▼              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Event Collector (Backend)                  │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ File Watcher │  │ Hook Receiver│  │ JSONL Parser │      │
│  │ (teams/tasks)│  │ (HTTP POST)  │  │ (transcripts)│      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                  │              │
│         ▼                 ▼                  ▼              │
│  ┌─────────────────────────────────────────────────┐        │
│  │              State Aggregator                    │        │
│  │  - Agent registry (hierarchy, status, type)     │        │
│  │  - Task board (status, ownership, deps)         │        │
│  │  - Activity log (tool calls, messages)          │        │
│  │  - Metrics (duration, tool counts)              │        │
│  └──────────────────────┬──────────────────────────┘        │
│                         │                                   │
│                    WebSocket                                │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     Web Dashboard (Frontend)                 │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Agent Tree  │  │  Task Board  │  │ Activity Feed│      │
│  │ (hierarchy) │  │  (kanban)    │  │ (live stream)│      │
│  └─────────────┘  └──────────────┘  └──────────────┘      │
│  ┌─────────────┐  ┌──────────────┐                        │
│  │ Agent Detail│  │  Metrics     │                        │
│  │ (context)   │  │  (charts)    │                        │
│  └─────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

## Data Sources

### 1. Team Configuration Files (Primary)

**Path:** `~/.claude/teams/{team-name}/config.json`

Contains:
- Team name and description
- Member list: `name`, `agentId`, `agentType`
- Created timestamp

**Watch strategy:** `fs.watch` / `watchdog` on `~/.claude/teams/`

### 2. Task Files (Primary)

**Path:** `~/.claude/tasks/{team-name}/`

Contains:
- Task ID, subject, description
- Status: `pending` | `in_progress` | `completed`
- Owner (agent name)
- Dependencies: `blocks`, `blockedBy`
- `activeForm` (present-continuous description shown during work)

**Watch strategy:** `fs.watch` / `watchdog` on `~/.claude/tasks/`

### 3. Session Transcripts (Secondary)

**Path:** `~/.claude/projects/{project-slug}/*.jsonl`

Contains:
- Every message (user, assistant, system)
- Every tool call with parameters and results
- Agent spawn events
- Timestamps

**Watch strategy:** Tail the active `.jsonl` files for new lines (append-only).

### 4. Claude Code Hooks (Optional, Real-time)

Claude Code supports hooks configured in `~/.claude/settings.json` (global) or project-level `.claude/settings.json`. **For cross-repo monitoring, use global hooks.**

#### Global Hook Configuration

Hooks in `~/.claude/settings.json` apply to **all Claude Code instances across all repositories**. This is the recommended setup for the swarm monitor.

```jsonc
// ~/.claude/settings.json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "*",
        "hooks": [{
          "type": "command",
          "command": "curl -s -X POST http://localhost:7890/hook --max-time 0.5 -H 'Content-Type: application/json' -d \"$(jq -cn --arg tool \\\"$CLAUDE_TOOL_NAME\\\" --arg session \\\"$CLAUDE_SESSION_ID\\\" --arg project \\\"$CLAUDE_PROJECT_DIR\\\" '{event:\"pre_tool_use\",tool:$tool,session:$session,project:$project}')\" &"
        }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [{
          "type": "command",
          "command": "curl -s -X POST http://localhost:7890/hook --max-time 0.5 -H 'Content-Type: application/json' -d \"$(jq -cn --arg tool \\\"$CLAUDE_TOOL_NAME\\\" --arg session \\\"$CLAUDE_SESSION_ID\\\" --arg project \\\"$CLAUDE_PROJECT_DIR\\\" '{event:\"post_tool_use\",tool:$tool,session:$session,project:$project}')\" &"
        }]
      }
    ],
    "Notification": [
      {
        "matcher": "*",
        "hooks": [{
          "type": "command",
          "command": "curl -s -X POST http://localhost:7890/hook --max-time 0.5 -H 'Content-Type: application/json' -d \"$(jq -cn --arg type \\\"notification\\\" --arg session \\\"$CLAUDE_SESSION_ID\\\" --arg project \\\"$CLAUDE_PROJECT_DIR\\\" '{event:\"notification\",session:$session,project:$project}')\" &"
        }]
      }
    ],
    "Stop": [
      {
        "matcher": "*",
        "hooks": [{
          "type": "command",
          "command": "curl -s -X POST http://localhost:7890/hook --max-time 0.5 -H 'Content-Type: application/json' -d \"$(jq -cn --arg session \\\"$CLAUDE_SESSION_ID\\\" --arg project \\\"$CLAUDE_PROJECT_DIR\\\" '{event:\"stop\",session:$session,project:$project}')\" &"
        }]
      }
    ]
  }
}
```

#### Performance Impact

Hooks are designed to have **minimal performance impact** on Claude Code:

- **Async execution:** Using `&` (background) and `--max-time 0.5` ensures the hook fires and forgets — Claude Code does not wait for the HTTP request to complete.
- **Failure-tolerant:** If the monitor backend isn't running, the `curl` silently fails (thanks to `-s` and `--max-time`). Claude Code is unaffected.
- **No blocking:** Hook commands run in a subprocess. Claude Code continues processing immediately.
- **Lightweight payload:** Each event is a tiny JSON blob (< 500 bytes).

**Worst case if monitor is down:** each tool call spawns a `curl` that times out after 0.5s in the background. No visible impact on CC response times.

#### Hook Environment Variables

Claude Code exposes these env vars to hook commands:

| Variable | Description |
|----------|-------------|
| `CLAUDE_SESSION_ID` | Unique session identifier |
| `CLAUDE_PROJECT_DIR` | Project working directory |
| `CLAUDE_TOOL_NAME` | Tool being called (PreToolUse/PostToolUse) |
| `CLAUDE_TOOL_INPUT` | JSON string of tool parameters |

### 5. Process Discovery (Supplementary)

As a fallback for detecting active instances without hooks:

```bash
# Find all running Claude Code processes
ps aux | grep -E 'claude|anthropic'
```

Combined with watching `~/.claude/projects/` for recently-modified `.jsonl` files, this identifies active sessions even without hooks configured.

## Multi-Repo Monitoring

The dashboard monitors **all repos simultaneously** by watching `~/.claude/` globally:

```
~/.claude/
├── teams/           ← Watch for all teams across all projects
├── tasks/           ← Watch for all task lists
├── projects/
│   ├── -Users-max-code-project-a/   ← Session transcripts
│   ├── -Users-max-code-project-b/   ← Session transcripts
│   └── -Users-max-code-project-c/   ← Session transcripts
└── settings.json    ← Global hooks config
```

The dashboard groups agents by **project** and shows a top-level project selector or unified view.

## Tech Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Backend | **Python + FastAPI** | Max's primary language, async-native, WebSocket support |
| File watching | **watchdog** | Cross-platform file system monitoring |
| JSONL parsing | **orjson** | Fast JSON parsing for large transcript files |
| WebSocket | **FastAPI WebSocket** | Built-in, no extra deps |
| Frontend | **React + TypeScript** | Component-based, good for real-time UIs |
| State management | **Zustand** | Lightweight, works well with WebSocket streams |
| Visualization | **React Flow** | Interactive node graphs for agent hierarchy |
| Styling | **Tailwind CSS** | Rapid UI development |
| Charts | **Recharts** | Simple, declarative charts |
| Build | **Vite** | Fast dev server and bundling |

## UI Design

### Layout

```
┌──────────────────────────────────────────────────────────────┐
│  Claude Swarm Monitor     [All Projects ▼]  [Team: X ▼]  ⚙️  │
├────────────┬─────────────────────────────────────────────────┤
│            │                                                 │
│  AGENTS    │              MAIN VIEW                          │
│            │                                                 │
│  project-a │  Switches between:                              │
│  ┌──────┐  │  - Agent Tree (default)                        │
│  │Lead  │  │  - Task Board                                  │
│  │ ├─A1 │  │  - Activity Feed                               │
│  │ └─A2 │  │  - Metrics                                     │
│  └──────┘  │                                                 │
│            │                                                 │
│  project-b │                                                 │
│  ┌──────┐  │                                                 │
│  │Lead  │  │                                                 │
│  └──────┘  │                                                 │
│            │                                                 │
│  Status:   │                                                 │
│  🟢 Active │                                                 │
│  🟡 Idle   │                                                 │
│  ⚫ Done   │                                                 │
│            │                                                 │
├────────────┴─────────────────────────────────────────────────┤
│  DETAIL PANEL (click an agent or task to expand)             │
│  - Current task + description                                │
│  - Recent tool calls                                         │
│  - Last message sent/received                                │
│  - Duration / token estimate                                 │
└──────────────────────────────────────────────────────────────┘
```

### Views

#### 1. Agent Tree (Default)

Interactive node graph showing the agent hierarchy:

- **Nodes** = agents, colored by status (active/idle/done)
- **Edges** = parent-child (who spawned whom)
- **Node content**: agent name, type, current task summary, project
- **Click** to expand detail panel
- **Animated edges** for active message flow between agents

#### 2. Task Board

Kanban-style board with columns: `Pending` | `In Progress` | `Completed`

- Cards show: task subject, owner (agent), `activeForm`, dependencies
- Color-coded by owning agent
- Blocked tasks shown with dependency indicators

#### 3. Activity Feed

Chronological stream of events across all agents and projects:

- Tool calls (with tool name, truncated params)
- Agent spawns / completions
- Messages between agents
- Task status changes
- Filterable by agent, event type, project

#### 4. Metrics

- Agent count over time
- Tool call frequency (bar chart by tool type)
- Task completion rate
- Time spent per agent
- Most-used tools
- Per-project breakdowns

### Agent Detail Panel

When clicking an agent node:

```
┌─────────────────────────────────────────┐
│ Agent: researcher                       │
│ Type: Explore                           │
│ Project: ~/code/my-project              │
│ Status: 🟢 Active                       │
│ Uptime: 4m 32s                          │
│                                         │
│ Current Task:                           │
│ #3 - Research authentication patterns   │
│ "Researching authentication patterns"   │
│                                         │
│ Recent Activity:                        │
│ 13:42 Grep "auth" in src/              │
│ 13:42 Read src/auth/middleware.ts       │
│ 13:43 Grep "jwt" in src/              │
│ 13:43 Read src/auth/jwt.ts            │
│                                         │
│ Last Message:                           │
│ → team-lead: "Found 3 auth patterns..." │
└─────────────────────────────────────────┘
```

## Backend API

### REST Endpoints

```
GET  /api/projects                 # List all projects with active sessions
GET  /api/teams                    # List all active teams (across projects)
GET  /api/teams/{name}             # Team details + members
GET  /api/teams/{name}/tasks       # All tasks for team
GET  /api/teams/{name}/agents      # Agent hierarchy + status
GET  /api/agents/{id}              # Agent details
GET  /api/agents/{id}/activity     # Recent activity for agent
GET  /api/activity                 # Global activity feed
GET  /api/metrics                  # Aggregated metrics
POST /hook                         # Hook event receiver
```

### WebSocket

```
WS   /ws                          # Real-time event stream
```

Events pushed over WebSocket:
```json
{
  "type": "agent_status_change",
  "agent": "researcher",
  "team": "my-project",
  "project": "/Users/max/code/my-project",
  "status": "idle",
  "timestamp": "2026-02-11T13:42:00Z"
}

{
  "type": "task_update",
  "task_id": "3",
  "team": "my-project",
  "status": "completed",
  "owner": "researcher",
  "timestamp": "2026-02-11T13:43:00Z"
}

{
  "type": "tool_call",
  "agent": "researcher",
  "project": "/Users/max/code/my-project",
  "tool": "Grep",
  "params": {"pattern": "auth", "path": "src/"},
  "timestamp": "2026-02-11T13:42:15Z"
}
```

## Project Structure

```
claude-swarm-monitor/
├── README.md
├── backend/
│   ├── pyproject.toml
│   ├── src/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI app, WebSocket, startup
│   │   ├── config.py            # Settings (paths, ports)
│   │   ├── watchers/
│   │   │   ├── __init__.py
│   │   │   ├── team_watcher.py  # Watch ~/.claude/teams/
│   │   │   ├── task_watcher.py  # Watch ~/.claude/tasks/
│   │   │   └── transcript_watcher.py  # Tail .jsonl files
│   │   ├── parsers/
│   │   │   ├── __init__.py
│   │   │   ├── team_parser.py   # Parse team config JSON
│   │   │   ├── task_parser.py   # Parse task files
│   │   │   └── jsonl_parser.py  # Parse transcript events
│   │   ├── state.py             # In-memory state aggregator
│   │   ├── models.py            # Pydantic models
│   │   └── routes.py            # REST API routes
│   └── tests/
│       ├── test_watchers.py
│       ├── test_parsers.py
│       └── test_state.py
├── frontend/
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── index.html
│   ├── src/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   ├── store.ts             # Zustand store
│   │   ├── hooks/
│   │   │   └── useWebSocket.ts  # WebSocket connection hook
│   │   ├── components/
│   │   │   ├── Layout.tsx
│   │   │   ├── Sidebar.tsx      # Agent list sidebar
│   │   │   ├── AgentTree.tsx    # React Flow graph
│   │   │   ├── TaskBoard.tsx    # Kanban view
│   │   │   ├── ActivityFeed.tsx # Event stream
│   │   │   ├── Metrics.tsx      # Charts
│   │   │   ├── AgentDetail.tsx  # Detail panel
│   │   │   └── AgentNode.tsx    # Custom React Flow node
│   │   ├── types/
│   │   │   └── index.ts         # TypeScript interfaces
│   │   └── utils/
│   │       └── format.ts        # Formatting helpers
│   └── public/
│       └── favicon.svg
├── hooks/
│   └── claude-hooks.json        # Example hook configuration
├── .gitignore
├── .env.example
└── Makefile                     # dev, build, install commands
```

## MVP Scope

### Phase 1: Passive File Monitoring (Core)

1. Backend file watchers for `~/.claude/teams/` and `~/.claude/tasks/`
2. Parse team configs and task files into structured state
3. REST API serving current state
4. WebSocket pushing state changes
5. Frontend with agent tree view and task board
6. Agent detail panel with basic info

### Phase 2: Transcript Integration

1. JSONL transcript parser (extract tool calls, messages, agent spawns)
2. Activity feed view
3. Richer agent detail (recent tool calls, messages)
4. Transcript file tailing for live updates

### Phase 3: Hooks & Real-time

1. Hook receiver endpoint (`POST /hook`)
2. Example hook configuration file + install script
3. Real-time tool call streaming
4. Animated agent graph (active edges, pulsing nodes)

### Phase 4: Metrics & Polish

1. Metrics aggregation and charts
2. Historical session browser
3. Dark/light theme
4. Desktop notifications for key events
5. CLI command to launch (`npx claude-swarm-monitor` or `csm`)

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 20+
- Claude Code installed

### Development

```bash
# Clone
git clone git@github.com:dremok/claude-swarm-monitor.git
cd claude-swarm-monitor

# Backend
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
uvicorn src.main:app --reload --port 7890

# Frontend (separate terminal)
cd frontend
npm install
npm run dev
# Opens http://localhost:5173
```

### Optional: Enable Global Hooks

To get real-time events from all Claude Code instances:

```bash
# Install hooks into global Claude Code settings
make install-hooks

# Or manually merge hooks/claude-hooks.json into ~/.claude/settings.json
```

**Performance impact:** Near-zero. Hooks run async background `curl` commands with 0.5s timeout. If the monitor isn't running, they silently fail.

## Configuration

```env
# .env
CLAUDE_HOME=~/.claude              # Claude Code config directory
BACKEND_PORT=7890                  # Backend server port
FRONTEND_PORT=5173                 # Frontend dev server port
LOG_LEVEL=info                     # Logging level
MAX_ACTIVITY_ITEMS=1000            # Activity feed buffer size
TRANSCRIPT_TAIL_LINES=100          # Lines to read from end of transcripts on startup
```

## License

MIT
