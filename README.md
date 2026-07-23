# mad-core/.github

Org-wide GitHub configuration for **Mad**. This repository is the
single source of truth for the org's **shared reusable GitHub Actions
workflows**, consumed by service repos via:

```yaml
uses: mad-core/.github/.github/workflows/<name>@main
```

## Reusable workflows

| Workflow | Purpose |
|---|---|
| [`.github/workflows/docs-validate.reusable.yml`](.github/workflows/docs-validate.reusable.yml) | Docs quality gate on PRs: structure lint (blocking), traceability warning (non-blocking), and Claude-driven auto-regeneration of `/docs` when the lint detects drift. |
| [`.github/workflows/docs-sync.reusable.yml`](.github/workflows/docs-sync.reusable.yml) | After merge, mirrors the `/docs` tree verbatim into the shared `docs-internal` repo under `raw/<service_slug>/` via a correlated PR. |

Both are parameterized by `service_slug` and ported from
[`mad-edge`](https://github.com/mad-core/mad-edge).
They source the deterministic docs engine (the `gen_docs` console command) and
the `/living-docs` skill from `engineering-playbooks` (private repo,
`playbooks/living-docs`).

### Interface

Each reusable declares:

- **inputs** — `service_slug` (required), plus sane-default branch inputs that
  mirror the values the originals hardcoded.
- **secrets** — `DOCS_SYNC_TOKEN` (required) and `ANTHROPIC_API_KEY` (required)
  on both reusables, plus `ENGINEERING_PLAYBOOKS_TOKEN` (required) on
  `docs-validate` only — a read token for the private `engineering-playbooks`
  repo, used to install the `living-docs` package.

## Caller snippets

Drop these thin templates into each service repo. The **trigger lives in the
caller**; the reusable carries the docs logic.

### `.github/workflows/docs-validate.yml`

```yaml
name: Docs validate
on:
  pull_request:
    branches: [develop, main]
permissions:
  contents: write
  pull-requests: write
jobs:
  docs-validate:
    uses: mad-core/.github/.github/workflows/docs-validate.reusable.yml@main
    with:
      service_slug: my-service
    secrets:
      DOCS_SYNC_TOKEN: ${{ secrets.DOCS_SYNC_TOKEN }}
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      ENGINEERING_PLAYBOOKS_TOKEN: ${{ secrets.ENGINEERING_PLAYBOOKS_TOKEN }}
```

### `.github/workflows/docs-sync.yml`

```yaml
name: Docs sync → docs-internal /raw
on:
  push:
    branches: [develop]
permissions:
  contents: read
  pull-requests: write
jobs:
  docs-sync:
    uses: mad-core/.github/.github/workflows/docs-sync.reusable.yml@main
    with:
      service_slug: my-service
    secrets:
      DOCS_SYNC_TOKEN: ${{ secrets.DOCS_SYNC_TOKEN }}
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```
