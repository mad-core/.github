<div align="center">

# mad — **M**ulti **A**gent **D**evelop

### Your server runs coding agents while you do something else. You direct them from Claude.

</div>

`mad` is self-hosted infrastructure for autonomous coding agents:

- 🎯 **Delegate real work** — from Claude Code on your PC, over MCP: sessions bound to a GitHub repo, a prioritized task queue, work schedules. Then you walk away.
- 🤖 **Agents on your server** — Claude Code today, plus an `opencode` provider, each run executing inside an isolated Docker container.
- 📡 **Watch every line, live** — the agent's full output streams back as `agent.output` Server-Sent Events.
- ⏳ **Outlast rate limits** — hit your Claude Pro/Max usage window and mad waits for the reset, then resumes the exact same conversation.
- 🚢 **Run a fleet** — each mad is an isolated container with its own GitHub identity and its own Claude account.

<div align="center">

[![mad-cli on PyPI](https://img.shields.io/pypi/v/mad-cli?label=mad-cli&logo=pypi&logoColor=white)](https://pypi.org/project/mad-cli/)
[![mad-edge on PyPI](https://img.shields.io/pypi/v/mad-edge?label=mad-edge&logo=pypi&logoColor=white)](https://pypi.org/project/mad-edge/)
[![Python](https://img.shields.io/pypi/pyversions/mad-edge?logo=python&logoColor=white)](https://pypi.org/project/mad-edge/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/mad-core/mad-edge/blob/main/LICENSE)

</div>

## Get a mad running

**1 · On your server** (Docker + Compose v2, Python ≥ 3.11) — install [`mad-cli` from PyPI](https://pypi.org/project/mad-cli/):

```bash
pip install mad-cli
mad install     # guided setup: checks Docker, asks for name/port/tokens, starts the container
mad status      # confirm it's healthy   (also: mad list, mad logs)
```

**2 · On your PC** (same network) — plug it into Claude Code:

```bash
claude mcp add --transport http mad http://<server-ip>:8080/mcp
```

**3 · Delegate.** Ask Claude to create a session on your repo, enqueue tasks, and set a work schedule — your mad takes it from there.

The flow, end to end:

1. 🖥️ **Claude Code (your PC)** — sends sessions, tasks and schedules over MCP
2. 🛰️ **mad (your server)** — queues them and launches each run
3. 📦 **Docker sandbox** — every run isolated in its own container
4. 🤖 **Coding agent** — does the work; every line streams back live as `agent.output` SSE

Want more mads on one server? Each is an isolated Compose project with its own GitHub identity and its own Claude account:

```bash
mad install --name staging --port 8081
```

Prefer the bare runtime, no container? Install [`mad-edge` from PyPI](https://pypi.org/project/mad-edge/):

```bash
pip install mad-edge
mad-edge serve      # HTTP + SSE API on 0.0.0.0:8000
```

> Status: `0.x` — early, deliberately small in scope, MIT licensed.

## How this org works

**mad-core is AI-first.** Every repo here is written and maintained by Claude Code agents, with humans steering direction and reviewing every merge.

| Repo | What it is |
|---|---|
| [**`mad-edge`**](https://github.com/mad-core/mad-edge) | The runtime: sessions, task queue, scheduling, `agent.output` SSE stream, rate-limit wait-and-resume. Providers: Claude Code, opencode. |
| [**`mad-cli`**](https://github.com/mad-core/mad-cli) | Operator CLI (`mad`): guided install, container lifecycle, keys, updates. |
| [**`.github`**](https://github.com/mad-core/.github) | Org community files and shared reusable GitHub Actions workflows. |

<div align="center">

**That's mad! Software, built by agents.**

</div>
