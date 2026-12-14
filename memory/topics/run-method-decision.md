---
type: Playbook
title: Default automated run method — Aeon vs megapowers autonomous-run
description: Decision on the default run method for the operator's agent work, and why Aeon is not the default.
tags: [aeon, megapowers, run-method, decision]
timestamp: 2026-12-14T02:30:00Z
---

# Default automated run method

**Decision: megapowers `autonomous-run` is the default. Aeon stays available for explicit, read-only, on-demand skills.** Nothing in `aeon.yml` was changed.

## Why Aeon does not fit as the default

- **Cron by design.** Aeon runs skills on GitHub Actions schedules. The operator's standing agent rules forbid cron or time-based routines; routines are event-triggered and silent when green.
- **Approval gates.** The operator's rules require an exact approval before commit, push, PR, merge, delete, send or CI re-run. Skills such as `auto-merge` (merges green PRs daily) and `pr-review` (posts review comments) act on GitHub unattended once enabled.
- **No agent reviews code.** The operator's rules ban agent code review. Aeon ships `pr-review`, which reviews PRs.
- **Unverifiable here.** Scheduled runs need repository credentials and live Actions runs. Neither can be set up or tested without triggering CI.
- **Already running.** `heartbeat` is `enabled: true` on a daily `0 8 * * *` schedule in `aeon.yml`. It is read-oriented but is a time-based routine, so the operator should decide whether to keep it.

## Where Aeon still fits

- On-demand `workflow_dispatch` skills (`last30`, `tx-explain`, `investigation-report`) that only read and notify.
- The self-health loop (`skill-health`) once the operator approves credentials and a first supervised run.

## Open items

- The role-card file named in the original request was not found in any searched repository, so it was not compared against the Chief config.
- The Chief config and role-card comparison details are kept out of this public repo; they live in the operator's private repositories.
