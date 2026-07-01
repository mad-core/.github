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

A self-hosted **infrastructure layer** for running coding agents. `mad` provisions an isolated workspace, clones a GitHub repository into it, and launches an external coding agent against the code — then streams every line of the agent's stdout to you as `agent.output` Server-Sent Events, per session.

- **Isolated by design** — each session gets its own workspace, its own agent process, and its own event stream.
- **Runs many at once** — multiple parallel sessions, no shared state between them.
- **Bring your own agent** — Claude Code CLI today, plus an `opencode` provider.
- **Infrastructure, not an orchestrator** — `mad` launches agents and reports what they do. It does **not** parse tool calls, execute tools, or manage a conversation loop. That belongs to the agent's own harness.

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
| [**`mad`**](https://github.com/mad-core/mad) | The flagship. Self-hosted infrastructure that provisions isolated workspaces and launches coding agents against a cloned repo, streaming their output over SSE. Published on PyPI as [`mad-bros`](https://pypi.org/project/mad-bros/). |
| [**`engineering-playbooks`**](https://github.com/mad-core/engineering-playbooks) | Cross-cutting engineering playbooks packaged as Claude Code plugins, discoverable via a plugin marketplace. Includes `living-docs` — a deterministic docs engine (`gen_docs`) plus skills that keep `/docs` trees generated from code. |
| [**`.github`**](https://github.com/mad-core/.github) | Org-level community health files and shared reusable GitHub Actions workflows: `docs-validate` (a docs quality gate on PRs) and `docs-sync` (mirrors `/docs` into an internal docs repo after merge). |

<div align="center">

Built with agents. Reviewed by humans.

</div>
