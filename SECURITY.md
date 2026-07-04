# Security Policy

This is the org-wide default security policy for the
[`mad-core`](https://github.com/mad-core) organization. It applies to all public
repos unless a repo ships its own `SECURITY.md`, which takes precedence.

## Supported versions

`mad-core` projects are young and pre-1.0. We are a small project and support
**only the latest released version** of each package on a best-effort basis.

| Project | Package | Supported |
|---|---|---|
| [`mad-edge`](https://github.com/mad-core/mad-edge) | `mad-edge` (PyPI, formerly `mad-bros`) | Latest `0.x` release only |
| [`mad-cli`](https://github.com/mad-core/mad-cli) | `mad-cli` (PyPI) | Latest `0.x` release only |
| [`engineering-playbooks`](https://github.com/mad-core/engineering-playbooks) | `gen_docs` | Latest release only |

Older `0.x` releases do not receive backported security fixes — please upgrade
to the latest release to pick up patches.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues,
pull requests, or discussions.**

Instead, use **GitHub's private vulnerability reporting**:

1. Go to the affected repository on GitHub.
2. Open the **Security** tab.
3. Click **Report a vulnerability** (under *Advisories*) to open a private
   security advisory visible only to you and the maintainers.

If private reporting is not available on a given repo, contact the
[`mad-core` organization owners](https://github.com/mad-core) through GitHub to
arrange a private channel — but never disclose details in a public venue.

Please include, as far as you can:

- the affected repo and version,
- a description of the vulnerability and its impact,
- steps to reproduce (a minimal proof of concept is ideal), and
- any suggested remediation.

## What to expect

As a small, AI-first project maintained on a best-effort basis:

- **Acknowledgment** of your report within a few days.
- A follow-up with our assessment and, where applicable, a plan and rough
  timeline for a fix.
- Coordination with you on disclosure timing; we'll credit you in the advisory
  if you'd like once a fix is released.

Thank you for helping keep `mad-core` and its users safe.
