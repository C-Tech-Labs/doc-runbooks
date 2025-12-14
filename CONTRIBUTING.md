# Contributing

We welcome contributions that make operational runbooks safer, clearer, and more actionable. Please follow the guidelines below to keep the repository healthy and easy to maintain.

## Ground rules
- Favor clarity over brevity—assume on‑call engineers have minimal context.
- Keep steps reproducible and verified in a safe environment before proposing changes.
- Include rollback instructions and validation steps for every operation.
- Prefer automation via scripts in `scripts/` instead of long manual sequences.
- Update `CHANGELOG.md` for meaningful additions or changes.

## How to contribute
1. **Open an issue** describing the change or problem. Use the provided issue templates when possible.
2. **Create a branch** from `main` and commit changes with descriptive messages.
3. **Add or update tests/linting**: run `npm run lint:md` to ensure Markdown consistency.
4. **Submit a pull request** using the PR template; include screenshots or logs when relevant.
5. **Respond to feedback** promptly and keep discussions in the PR for traceability.

## Writing and updating runbooks
- Keep the title specific (service + action + platform).
- Provide precise commands with expected outputs and timeouts.
- Document communication steps (incident channels, status pages, stakeholders).
- Note monitoring signals to watch before, during, and after the change.
- Add contingency plans and escalation paths.

## Reviewing contributions
- Verify the runbook is testable and includes validation/rollback.
- Check for security and access considerations.
- Ensure style aligns with the template and linting rules.
- Request clarifications when steps are ambiguous or risky.

## Getting help
If you need clarification or want to propose larger changes, open a discussion in the repository or reach out to the maintainers listed in `CODE_OF_CONDUCT.md`.
