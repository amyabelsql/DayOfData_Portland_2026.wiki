# Runbook: Board Automation Failed

**Symptom:** a card did not move, moved to the wrong column, or the **Board automation** run is red.
**Workflow:** [board-automation.yml](https://github.com/amyabelsql/DayOfData_Portland_2026/blob/main/.github/workflows/board-automation.yml)

## Quick fix

Move the card by hand on the board. Then find the cause below so it does not happen again.

## Read the error

Actions → **Board automation** → the red run → the red step.

| Error text | Cause | Fix |
|---|---|---|
| `Missing PROJECT_TOKEN secret or PROJECT_NUMBER variable` | Secret or variable not set | Set both (see below) |
| `HTTP 401` / `Bad credentials` | Token expired or revoked | Rotate the token (see below) |
| `Could not resolve to a ProjectV2` | Wrong `PROJECT_NUMBER` | Check the number in the project URL |
| `No Status option named 'In Review'` | Column renamed or misspelled | Rename it back. See [[Naming Conventions|Naming-Conventions]]. |

## No run at all

| Situation | Why | Fix |
|---|---|---|
| Issue never reached **Backlog** | Issue has no `schema-change` label | Add the label. The workflow runs on `labeled`. |
| Pull request did not move the card | Body has no `Closes #<issue>` | Edit the body to add it, then mark the PR draft and ready again |
| Pull request from a fork | Forks do not get secrets | Use a branch in this repo |

## Card moved to Done by mistake

Someone wrote a comment containing "done" and the broad keyword rule fired.
Check the `keyword-to-done` job's `if:` line. It should be the tight version:

```yaml
if: github.event_name == 'issue_comment' && !github.event.issue.pull_request && contains(github.event.issue.labels.*.name, 'schema-change') && startsWith(github.event.comment.body, '/done')
```

## Rotate PROJECT_TOKEN

1. GitHub → Settings → Developer settings → Personal access tokens → **Tokens (classic)**.
2. Regenerate the token. Scopes: `project`, `repo`. Set an expiry date.
3. Repo → Settings → Secrets and variables → Actions → `PROJECT_TOKEN` → **Update**.
4. Put the new expiry date in the [[On-Call Guide|On-Call-Guide]] hand-off note.
5. Test: open and close a test schema-change issue. It should appear in **Backlog**.
