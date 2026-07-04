<div align="center">

# mad-core

### That's mad! Software, built by agents.

**An AI-first organization.** Every repo here is developed and maintained by AI coding agents (Claude Code), with humans steering direction and reviewing the work.

[![mad-edge on PyPI](https://img.shields.io/pypi/v/mad-edge?label=mad-edge&logo=pypi&logoColor=white)](https://pypi.org/project/mad-edge/)
[![mad-cli on PyPI](https://img.shields.io/pypi/v/mad-cli?label=mad-cli&logo=pypi&logoColor=white)](https://pypi.org/project/mad-cli/)
[![Python](https://img.shields.io/pypi/pyversions/mad-edge?logo=python&logoColor=white)](https://pypi.org/project/mad-edge/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/mad-core/mad-edge/blob/main/LICENSE)

</div>

---

## Meet [`mad`](https://github.com/mad-core/mad-edge) — **M**ulti **A**gent **D**evelop

A self-hosted **infrastructure layer** for running coding agents. `mad` provisions an isolated workspace, clones a GitHub repository into it, and launches an external coding agent against the code — then streams every line of the agent's stdout to you as `agent.output` Server-Sent Events, per session.

- **Isolated by design** — each session gets its own workspace, its own agent process, and its own event stream.
- **Runs many at once** — multiple parallel sessions, no shared state between them.
- **Bring your own agent** — Claude Code CLI today, plus an `opencode` provider.
- **Infrastructure, not an orchestrator** — `mad` launches agents and reports what they do. It does **not** parse tool calls, execute tools, or manage a conversation loop. That belongs to the agent's own harness.

> Status: early days — `0.x`. The HTTP + SSE surface is stable enough to build clients against; scope is deliberately small and honest about it.

### Try it

```bash
pip install mad-edge     # distribution: mad-edge · console script: mad-edge
mad-edge serve           # HTTP + SSE API on 0.0.0.0:8000
```

Prefer a guided, containerized setup? [`mad-cli`](https://github.com/mad-core/mad-cli)
gives you the `mad` command: `pip install mad-cli`, then `mad install` walks you through
provisioning a mad-edge container end to end.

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
| [**`mad-edge`**](https://github.com/mad-core/mad-edge) | The flagship. Self-hosted infrastructure that provisions isolated workspaces and launches coding agents against a cloned repo, streaming their output over SSE. Published on PyPI as [`mad-edge`](https://pypi.org/project/mad-edge/) (formerly `mad-bros`). |
| [**`mad-cli`**](https://github.com/mad-core/mad-cli) | The operator CLI (`pip install mad-cli`, command `mad`). Guided onboarding (`mad install`), container lifecycle, instance inventory, API-key and version management for mad-edge deployments. |
| [**`engineering-playbooks`**](https://github.com/mad-core/engineering-playbooks) | Cross-cutting engineering playbooks packaged as Claude Code plugins, discoverable via a plugin marketplace. Includes `living-docs` — a deterministic docs engine (`gen_docs`) plus skills that keep `/docs` trees generated from code. |
| [**`.github`**](https://github.com/mad-core/.github) | Org-level community health files and shared reusable GitHub Actions workflows: `docs-validate` (a docs quality gate on PRs) and `docs-sync` (mirrors `/docs` into an internal docs repo after merge). |

<div align="center">

Built with agents. Reviewed by humans.

</div>
