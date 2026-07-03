<div align="center">

# mad-core

### That's mad! Software, built by agents.

**An AI-first organization.** Every repo here is developed and maintained by AI coding agents (Claude Code), with humans steering direction and reviewing the work.

[![mad on PyPI](https://img.shields.io/pypi/v/mad-bros?label=mad-bros&logo=pypi&logoColor=white)](https://pypi.org/project/mad-bros/)
[![Python](https://img.shields.io/pypi/pyversions/mad-bros?logo=python&logoColor=white)](https://pypi.org/project/mad-bros/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/mad-core/mad/blob/main/LICENSE)

</div>

---

## Meet [`mad`](https://github.com/mad-core/mad) — **M**ulti **A**gent **D**evelop

Self-hosted infrastructure for **delegating and scheduling** development work to coding agents. Install it with `pip` (`mad-bros`) or Docker, then drive it over an HTTP API and MCP: `mad` provisions an isolated workspace, clones your repo, and runs an agent against it — while streaming every event back to you.

- **Queue dependent work, across repos** — chain tasks as a DAG with `depends_on`, including cross-repo handoff: a later step checks out the branch or commit an earlier step produced.
- **Run on your schedule** — restrict work to the hours and days you choose (e.g. `1am–6am` work windows).
- **Survive the token window** — on a rate-limit, `mad` waits for the window to reset and then resumes, reusing already-paid Claude Pro/Max capacity.
- **Opens a PR with the result** — after every run it attempts to open a pull request, so the work lands where you review it.
- **Full event log** — every success and failure streams over HTTP, SSE, and MCP.
- **Bring your own agent, isolated** — it uses Claude Code, Codex, or `opencode`; run multiple isolated instances, each with its own credentials and event stream.
- **Core is infrastructure; orchestration ships on top** — the core just launches the agent and reports what it does. It does **not** run the agent's loop, parse tool calls, or execute tools — that belongs to the agent's own harness. The queue, scheduling, and PR handling are a shipping layer built on that infrastructure.

> Status: early days — `0.x`. The HTTP + SSE surface is stable enough to build clients against; scope is deliberately small and honest about it.

### Try it

```bash
pip install mad-bros     # distribution: mad-bros · console script: mad
mad serve                # HTTP + SSE API on 0.0.0.0:8000
```

Then create a session (provisions a workspace, clones a repo), send it a prompt, and stream the results:

```bash
curl -N http://localhost:8000/v1/events/stream   # live agent.output events
```

---

## How we build

`mad-core` is **AI-first**: the day-to-day writing and maintenance of these repositories is done by AI coding agents (Claude Code), working from issues and conventions checked into each repo. Humans set the direction, define the guardrails, and review every change before it merges. The tooling below exists to make that model repeatable and safe.

---

## Repositories

| Repository | What it is |
|---|---|
| [**`mad`**](https://github.com/mad-core/mad) | The flagship. Self-hosted infrastructure for delegating and scheduling dev work to coding agents: queue dependent tasks across repos (`depends_on`), run them inside the work windows you set, survive the token window on rate-limits, and open a PR with the result — all streamed as events over HTTP/SSE/MCP. Published on PyPI as [`mad-bros`](https://pypi.org/project/mad-bros/). |
| [**`engineering-playbooks`**](https://github.com/mad-core/engineering-playbooks) | Cross-cutting engineering playbooks packaged as Claude Code plugins, discoverable via a plugin marketplace. Includes `living-docs` — a deterministic docs engine (`gen_docs`) plus skills that keep `/docs` trees generated from code. |
| [**`.github`**](https://github.com/mad-core/.github) | Org-level community health files and shared reusable GitHub Actions workflows: `docs-validate` (a docs quality gate on PRs) and `docs-sync` (mirrors `/docs` into an internal docs repo after merge). |

<div align="center">

Built with agents. Reviewed by humans.

</div>
