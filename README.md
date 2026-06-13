# se-pipeline-cli

Command-line client for the [se-pipeline](https://github.com/drakvai-sudo/se-pipeline) AI software engineering backend. Submit tasks, stream live agent output, and execute tools locally on your machine.

The CLI communicates with the se-pipeline API server over HTTP. The server (FastAPI + Celery + PostgreSQL) must be running before any CLI commands will work — see [se-pipeline-setup](https://github.com/drakvai-sudo/se-pipeline-setup) to start it.

---

## Prerequisites

- The se-pipeline server running locally (via se-pipeline-setup)
- No Python required to *run* the installed binary

To *build* the binary yourself:
- Python 3.12 or 3.11 — `build.bat` / `build.sh` can install this for you automatically
- Git

---

## Installation

### Via se-pipeline-setup (end users)

The [se-pipeline-setup](https://github.com/drakvai-sudo/se-pipeline-setup) installer handles everything: starts the server stack and downloads the pre-built CLI binary from GitHub Releases in one step.

```
# Windows — double-click
setup.bat

# macOS / Linux
./setup.sh
```

### Manual build (developers)

Clone this repo and run the build script. It compiles the binary into a temp folder, installs it to `~/.local/bin/`, then wipes the temp folder. The script offers to install Python 3.12 automatically if it is not found.

```bash
# Windows — double-click or run from PowerShell
build.bat

# macOS / Linux
chmod +x build.sh && ./build.sh
```

---

## Configuration

```bash
se-pipeline config set api_url http://your-server:8000   # override API URL
se-pipeline config list                                   # view current config
```

Default API URL: `http://localhost:8000`. Also reads `SE_PIPELINE_API_URL` from the environment.

---

## Commands

### Interactive session (default)

Running with no arguments opens an interactive prompt. The session maintains context across turns.

```bash
se-pipeline
```

---

### `run` — Submit a task and stream output live

Submits a task to the pipeline and streams all agent events to the terminal in real time. Blocks until the pipeline completes or errors.

```bash
se-pipeline run "add input validation to the login form"
se-pipeline run "write unit tests for api/auth.py"
se-pipeline run "refactor the payment module" --project /path/to/project
```

| Option | Description |
|---|---|
| `--project`, `-p` | Override the project root (default: auto-detected from CWD) |

---

### `start` — Submit a task without streaming

Submits a task and returns the thread ID immediately. Use `watch` or `logs` to follow progress.

```bash
se-pipeline start "migrate the database schema"
# → thread_id: abc-123
```

---

### `watch` — Attach to a running task and stream its events

```bash
se-pipeline watch abc-123
se-pipeline watch --last
```

---

### `status` — Check pipeline status

```bash
se-pipeline status abc-123
se-pipeline status --last
```

---

### `logs` — View agent logs

```bash
se-pipeline logs abc-123
se-pipeline logs --last
se-pipeline logs --last --tail 50
```

---

### `history` — List all run history

Reads from `~/.config/se-pipeline/history.json`.

```bash
se-pipeline history
se-pipeline history --limit 20
```

---

### `diff` — View code changes produced by a run

```bash
se-pipeline diff abc-123
se-pipeline diff --last
```

---

### `index` — Trigger RAG indexing of the current project

Run this after adding new files or making significant refactors so the server's retrieval index stays current.

```bash
se-pipeline index
se-pipeline index --project /path/to/project
```

---

### `init` — Scaffold se-pipeline configuration in the current project

Generates a `se-pipeline/` directory with a backlog template and context files, then optionally enhances them via the AI backend.

```bash
se-pipeline init
```

---

### `orchestrate` — Run a full sprint from a backlog file

Reads tasks from a markdown backlog, batches them by dependency order, and runs them sequentially through the full pipeline.

```bash
se-pipeline orchestrate
se-pipeline orchestrate --backlog se-pipeline/backlog.md
se-pipeline orchestrate --backlog se-pipeline/backlog.md --dry-run
```

| Option | Description |
|---|---|
| `--backlog` | Path to the backlog markdown file (default: `se-pipeline/backlog.md`) |
| `--dry-run` | Print resolved task batches without running anything |

---

### `agent` — Dispatch a single named agent directly

Sends a task to one specific agent, bypassing the full pipeline.

```bash
se-pipeline agent coder_agent --task "fix the null pointer in auth.py"
se-pipeline agent requirements_agent --task "parse this feature spec"
```

Available agents: `requirements_agent`, `standards_agent`, `coder_agent`

---

### `agents` — List available agents

```bash
se-pipeline agents
```

---

### `task` — Manage backlog tasks

```bash
se-pipeline task list                         # list all tasks
se-pipeline task list --status pending        # filter by status
se-pipeline task show <task-id>               # show task detail
se-pipeline task done <task-id>               # mark a task complete
se-pipeline task add "description of task"    # append a new task
```

---

### `config` — View and update configuration

```bash
se-pipeline config list
se-pipeline config set api_url http://localhost:8000
se-pipeline config set GROQ_API_KEY sk-...
se-pipeline config remove DEEPSEEK_API_KEY
```

---

## How It Works

The server's AI agent pauses when it needs to execute a tool and sends a `paused_for_client` SSE event. The CLI executes the tool locally on your machine (file reads/writes, git operations, subprocesses) and POSTs the result back. The agent resumes with the real output from your environment — never inside a container.

```
CLI                                     Server
 │                                         │
 ├─ POST /v1/agent/run ──────────────────► │
 │                                         │
 │ ◄── SSE: paused_for_client ─────────── │  {tool_name, tool_args, interrupt_id}
 │                                         │
 ├─ execute tool locally                   │
 │                                         │
 ├─ POST /v1/agent/resume ───────────────► │  {result}
 │                                         │
 │ ◄── SSE: continues ─────────────────── │
```

---

## Releasing (authorized developers only)

Releases are gated by a `RELEASE_KEY` environment variable that must be set on the developer's machine. Set it once in your shell profile:

```bash
# PowerShell profile
$env:RELEASE_KEY = "your-secret"

# bash / zsh
export RELEASE_KEY="your-secret"
```

Then run the release script from the repo root. It reads the current version from `pyproject.toml`, increments the minor version, confirms before making any changes, then commits, tags, and pushes:

```bash
# Windows
release.bat

# macOS / Linux
./release.sh
```

Pushing the tag triggers GitHub Actions, which builds binaries for all four platforms (Windows, Linux, macOS x86_64, macOS arm64) and publishes them as assets to the public [se-pipeline-releases](https://github.com/drakvai-sudo/se-pipeline-releases/releases) repo automatically. End users download from there — this source repo can remain private.

---

## Development

```bash
# Install in editable mode with dev dependencies
pip install -e ".[dev]"

# Run all tests
pytest tests/ -v --tb=short

# Run unit tests only
pytest tests/unit/ -v --tb=short

# Run integration tests (requires real filesystem + git)
pytest tests/integration/ -v --tb=short

# Run a single test file
pytest tests/unit/engine/test_router_token_sync.py -v --tb=short

# Type check
mypy . --ignore-missing-imports

# Lint and format (run manually — never run automatically)
ruff check . --fix
ruff format .
```

See `CLAUDE.md` for full architecture documentation and coding standards.
