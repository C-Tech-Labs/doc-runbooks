# Scripts

Automation and utilities referenced by runbooks live here. Keep scripts idempotent and safe to run repeatedly.

## Guidelines
- Prefer scripts over long manual command sequences in runbooks.
- Include usage examples and expected output in script headers.
- Avoid hard‑coding credentials or secrets; use environment variables or vault tooling.
- Make scripts executable (`chmod +x`) and POSIX‑compatible where possible.
- Add dry‑run flags for destructive operations.

## Suggested utilities
- Health check scripts for key services.
- Log collectors or triage bundles that can be attached to incident tickets.
- Safeguards that validate prerequisites before running high‑risk steps.
