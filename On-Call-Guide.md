# On-Call Guide

For whoever is on call for the **DayOfData** database and its GitHub automation.

## Rotation

| Week of | Primary | Secondary |
|---|---|---|
| Nov 2, 2026 | Amy (DBA) | Jordan (App) |
| Nov 9, 2026 | Jordan (App) | Priya (DBA) |
| Nov 16, 2026 | Priya (DBA) | Amy (DBA) |

Hand-off is **Monday 9:00 AM Pacific**. Post a hand-off note in `#dayofdata-oncall` using the template below.

## What you own

| Thing | Where | If it breaks |
|---|---|---|
| `DayOfData` database (`dbo.Orders`) | SQL Server | Page DBA primary |
| **Test schema** check on pull requests | [test-schema.yml](https://github.com/amyabelsql/DayOfData_Portland_2026/blob/main/.github/workflows/test-schema.yml) | [[Runbook: Test Schema Check Failed|Runbook-Test-Schema-Failed]] |
| Board automation | [board-automation.yml](https://github.com/amyabelsql/DayOfData_Portland_2026/blob/main/.github/workflows/board-automation.yml) | [[Runbook: Board Automation Failed|Runbook-Board-Automation-Failed]] |
| `PROJECT_TOKEN` secret | Repo Settings → Secrets | Rotate before it expires (see below) |

## First 15 minutes

1. **Acknowledge** the page or message so others know you have it.
2. **Check what changed.** [Recent merges](https://github.com/amyabelsql/DayOfData_Portland_2026/pulls?q=is%3Apr+is%3Amerged) and [recent Actions runs](https://github.com/amyabelsql/DayOfData_Portland_2026/actions).
3. **Open an issue** with the `on-call` label. Write what you see, not what you think. Update it as you go.
4. **Decide:** fix forward, roll back, or escalate. If unsure after 15 minutes, escalate.

## Severity

| Sev | Example | Response |
|---|---|---|
| 1 | Orders cannot be written | Page primary and secondary now. Update every 30 min. |
| 2 | Test schema check broken for every PR | Primary works it in business hours. Block merges. |
| 3 | A card did not move on the board | Fix when convenient. Move the card by hand. |

## Escalation

1. Primary on call
2. Secondary on call
3. DBA lead: Amy, `#dayofdata-dba`
4. Platform team (GitHub org admins): `#platform-help`

## Recurring tasks

- **Monthly:** check when `PROJECT_TOKEN` expires. Rotate it 2 weeks before. Steps: [[Runbook: Board Automation Failed|Runbook-Board-Automation-Failed]].
- **Weekly:** look at the board. Anything in **In Review** for more than 5 days? Ping the author.

## Hand-off template

```
On-call hand-off: <date>
Open on-call issues: #<n>, #<n>
Anything flaky: <workflow or job>
Changes going out this week: <PR links>
Token expiry date: <date>
```
