# Contributing to mad-core

Thanks for your interest in contributing! This document is an **org-wide
default** for the [`mad-core`](https://github.com/mad-core) organization. It
applies to all public repos (`mad`, `engineering-playbooks`, `.github`, ...)
unless a repo ships its own `CONTRIBUTING.md`, which takes precedence.

## An AI-first organization

`mad-core` is an **AI-first** org: most development and maintenance is performed
by AI coding agents (Claude Code) working under human direction and review.
In practice that means:

- Many issues, pull requests, commits, and reviews are **authored or assisted
  by coding agents**, then directed and approved by a human maintainer.
- Contributions from humans are very welcome and are held to the same bar as
  agent-authored work: clear intent, passing checks, and a green CI.
- Because agents pick up work from issues, **a well-written issue is the single
  most useful contribution** you can make.

## Issues first

**Open an issue before starting any large or non-trivial change.** This lets a
maintainer (or an agent) confirm the direction, avoid duplicate work, and shape
the approach before code is written.

- Bugs and feature requests: open an issue on the affected repo.
- Small, obvious fixes (typos, broken links, one-line corrections): a direct PR
  is fine — no issue required.
- Large refactors, new features, or anything that changes public behavior:
  **issue first**, then PR.

## Working on a change

Set up and validate your change locally before opening a PR. Conventions vary
per repo — always check the repo's `README.md` and `CLAUDE.md` first. For the
flagship service, [`mad-edge`](https://github.com/mad-core/mad-edge):

```bash
make install   # create the venv + install the package (editable) with dev deps
make test      # run the test suite (pytest)
make help      # full list of targets (lint, typecheck, serve, ...)
```

Expectations for any change:

- **Tests must pass.** In `mad`, that's `make test`; the suite enforces coverage
  thresholds and the project's testing heuristics. Add tests for new behavior
  and a negative case for every happy path.
- **Do not hand-edit generated docs.** The `/docs` trees in service repos are
  **generated from the code** by the living-docs engine — editing them directly
  will be overwritten and will fail the docs quality gate. To change docs,
  change the code (and its docstrings/contracts) and let the
  [`living-docs`](https://github.com/mad-core/engineering-playbooks) flow
  regenerate them. See each repo's docs manifest for the flow.
- **Keep `README.md`, ADRs, and other hand-authored docs** up to date when your
  change affects them — those are *not* generated.

## Commit messages

This org uses **[Conventional Commits](https://www.conventionalcommits.org/)**.
Use a `type(scope): summary` subject line, for example:

```
feat(http): add POST /v1/workflows for session chaining
fix(agents): don't re-run primary when auto-sync hits a rate limit
docs: refresh living-docs against source changes
test(core): unit-cover the workflow coordinator
chore(release): 0.5.24
```

Common types: `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `chore`, `ci`,
`style`. Some repos gate which scopes are valid for release-relevant types
(`feat`/`fix`/`perf`) — see the repo's `CLAUDE.md` for its scope policy. When in
doubt, match the style of recent commits in that repo's history.

## Sign your commits (DCO)

This org uses the **[Developer Certificate of Origin](https://developercertificate.org)**
as its contribution provenance mechanism. **Every commit in every PR must carry a
`Signed-off-by: Your Name <your@email>` trailer.**

- Add it automatically with `git commit -s`. To fix commits you already made, use
  `git commit -s --amend` for the last one, or `git rebase --signoff HEAD~N` for
  the last `N`.
- The sign-off **certifies** the DCO: that you wrote the code, or otherwise have
  the right to submit it under the repo's license. It's a certification, **not a
  copyright transfer**.
- It's enforced by the **DCO check** on every PR (via the official
  [DCO GitHub App](https://github.com/apps/dco)). Any unsigned commit blocks the
  merge until it's signed off.
- This applies to **agent-authored commits too**: agents working in these repos
  are configured to sign off, and the same bar holds for their work.
- Use your **real name and a reachable email** — the check verifies the sign-off
  matches the git author.

## Pull requests

- **Small and focused.** One logical change per PR; split unrelated work.
- **Link the issue** it addresses (e.g. `Closes #123`).
- **CI must be green**, including the shared **`docs-validate`** gate that runs
  on service-repo PRs — it lints the `/docs` structure and flags drift between
  the code and its generated documentation.
- Describe *what* changed and *why*. If a coding agent authored or assisted the
  change, that's fine — the description and the review still matter.
- Be responsive to review feedback (from humans or agents); keep the branch up to
  date with the target branch.

## Code of Conduct

By participating you agree to abide by our
[Code of Conduct](CODE_OF_CONDUCT.md).

## Security issues

Please **do not** report security vulnerabilities through public issues or PRs.
See [SECURITY.md](SECURITY.md) for how to report them privately.
