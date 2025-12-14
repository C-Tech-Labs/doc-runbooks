# doc-runbooks

Comprehensive operational runbooks, templates, and tooling for the C‑Tech‑Labs engineering environment. This repository is designed to make incident response predictable, onboarding fast, and maintenance safe.

## Table of contents
- [What it is](#what-it-is)
- [Why it exists](#why-it-exists)
- [Repository layout](#repository-layout)
- [Quickstart](#quickstart)
- [Writing great runbooks](#writing-great-runbooks)
- [Tooling](#tooling)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

## What it is
A single source of truth for operational know‑how: actionable runbooks, reusable templates, and validation scripts. The docs favor clarity and production safety over brevity. Every runbook is expected to be executable without prior tribal knowledge and to include validation, rollback, and communication steps.

## Why it exists
Consistency. When incidents happen, we want every engineer to execute the same proven steps, with the same guardrails and rollback plans. Centralizing runbooks also accelerates onboarding and reduces tribal knowledge risk. The repository also serves as a training ground—new hires can follow the examples to learn how we operate services safely.

## Repository layout
- `docs/`: Authoritative templates and shared guidance for new runbooks. Start here for the canonical section order and required metadata fields.
- `examples/`: Concrete, ready‑to‑adapt runbooks demonstrating best practices and formatting. These are kept realistic (prechecks, validation, rollback, comms) and should be updated whenever new patterns emerge.
- `scripts/`: Automation helpers referenced by runbooks (e.g., health checks, log collectors). Prefer linking to these rather than duplicating long commands inline.
- `.github/`: CI workflows, issue/PR templates, and community health files (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`).
- `CHANGELOG.md`: Release notes for notable documentation/tooling updates.
- `package.json` / `.markdownlint.json`: Tooling metadata for Markdown linting.

## Quickstart
1. Copy the template to start a new runbook:
   ```bash
   cp docs/runbook-template.md docs/<service-or-incident>-runbook.md
   ```
2. Fill in every section—especially metadata, prechecks, validation, and rollback. Avoid TBDs.
3. Cross‑check against the example runbooks in `examples/` for tone, formatting, and level of detail.
4. Run linting before opening a pull request (requires npm access to install `markdownlint`):
   ```bash
   npm install
   npm run lint:md
   ```
   If you cannot install dependencies in your environment, use the GitHub Actions lint workflow results as the source of truth and fix any style violations it reports.
5. Open a pull request using the provided template; ensure `CHANGELOG.md` reflects significant additions or behavioral changes.

## Writing great runbooks
- **Audience:** Assume an on‑call engineer at 3 a.m. with minimal context and no access to the service authors.
- **Safety:** Include preflight checks, blast‑radius notes, asset ownership, and explicit rollback steps. Call out any steps that should be executed during maintenance windows only.
- **Verification:** Provide concrete validation commands and expected outputs. Include both “happy path” and common failure signatures.
- **Communication:** List who to notify and what updates to post in incident channels. Include incident commander/escalation contacts and update cadence.
- **Automation:** Prefer scripts in `scripts/` over long manual steps. If a script is required, link to it and document expected parameters and return codes.
- **Evidence:** Capture links to dashboards, logs, tickets, and run outputs so post‑incident review is easy.
- **Versioning:** Update `CHANGELOG.md` for meaningful additions, even for documentation‑only changes that materially affect operator behavior.

## Tooling
- **Linting:** [`markdownlint`](https://github.com/DavidAnson/markdownlint) enforces consistent Markdown style. Configure via `.markdownlint.json` and run with `npm run lint:md`. The rule set is intentionally strict to keep runbooks readable under pressure.
- **CI:** GitHub Actions run linting on pushes and pull requests to keep docs healthy. Treat any failures as blocking and fix them before merging.
- **Templates:** Issue and PR templates guide contributors to include the right context. Pull requests should explicitly describe risk, validation performed, and rollback/communication plans.
- **Scripts:** When adding new automation helpers, include usage examples and safety checks in `scripts/README.md`, and reference them from the relevant runbook sections.

## Contributing
Pull requests are welcome! Please:
1. Review and follow `CONTRIBUTING.md` for development workflow, branch hygiene, and review expectations.
2. Keep runbooks actionable and tested in a safe environment first. Include evidence of validation in the PR description.
3. Add or update examples when introducing new patterns so future authors have concrete references.
4. Adhere to the community expectations in `CODE_OF_CONDUCT.md`; we aim for respectful, empathetic reviews.

## Security
If you discover a security issue, please follow the process in `SECURITY.md` rather than filing a public issue. Security‑sensitive runbooks should clearly label data handling requirements and access boundaries.

## License
This project is licensed under the MIT License. See `LICENSE` for details.
