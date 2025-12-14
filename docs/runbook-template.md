# Runbook Title

> Replace this block with a one‑sentence summary and a link to any related tickets or incidents.

## Metadata
- **Owner:** Team or primary on‑call rotation
- **Last review date:** YYYY-MM-DD
- **Severity:** Low / Medium / High / Critical
- **Change type:** Emergency / Planned maintenance / Routine operation
- **Systems impacted:** List services, hosts, or regions
- **Blast radius controls:** How to limit scope, feature flags, or drains
- **Communication plan:** Slack channel, email list, status page template

## Purpose
Explain why this runbook exists and when to use it. Include prerequisites for invoking it (e.g., alarms, dashboards, SLOs).

## Preconditions and safety checks
- [ ] Access verified (VPN, bastion, sudo, kube context, etc.).
- [ ] Maintenance window or incident declared if required.
- [ ] Backups / snapshots confirmed for affected components.
- [ ] Dependencies healthy (datastores, queues, third‑party APIs).
- [ ] Error budget and risk accepted by incident commander / approver.

## Execution steps
1. **Preflight validation**
   - Command(s) to collect current state and confirm eligibility to proceed.
   - Expected output / acceptance criteria.
2. **Action**
   - Step‑by‑step instructions with exact commands, parameters, and flags.
   - Include timing guidance (e.g., wait for rollout, check progress indicators).
3. **Post‑action verification**
   - How to confirm success (metrics, logs, synthetic checks, functional tests).
   - What to do if results are inconclusive.

> Add as many numbered steps as required. Keep each step atomic and reversible.

## Rollback and contingency
- **Rollback trigger:** Objective signal that requires aborting or reversing.
- **Rollback plan:** Exact commands to revert the change, including timing and verification.
- **Escalation:** Who to page if rollback fails or new issues appear.

## Validation and sign‑off
- Checks to confirm steady state is restored.
- Evidence to attach (screenshots, log excerpts, query IDs).
- Criteria for closing the incident or maintenance window.

## Post‑mortem and follow‑ups
- Document residual risks, TODOs, and tech debt uncovered.
- File tickets for automation or monitoring gaps.
- Schedule a retrospective if severity warrants it.
