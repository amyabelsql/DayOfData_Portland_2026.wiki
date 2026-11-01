# Runbook: Test Schema Check Failed

**Symptom:** the **Test schema** check is red on a pull request.
**Workflow:** [test-schema.yml](https://github.com/amyabelsql/DayOfData_Portland_2026/blob/main/.github/workflows/test-schema.yml)

## 1. Find the step that failed

Pull request → **Checks** → **Test schema** → open the red step.

| Failed step | Most likely cause | Go to |
|---|---|---|
| Wait for SQL Server | Container did not start in 60 seconds | [A](#a-sql-server-did-not-start) |
| Apply baseline | Someone edited `sql/baseline` | [B](#b-a-script-has-a-sql-error) |
| Apply migrations | SQL error in the new migration | [B](#b-a-script-has-a-sql-error) |
| Run validation | The change breaks a team rule | [C](#c-validation-found-problems) |

## A. SQL Server did not start

1. Select **Re-run failed jobs**. Most of the time this is a slow image pull.
2. If it fails twice, check [GitHub status](https://www.githubstatus.com) for Actions problems.
3. Still failing? Open an issue with the `on-call` and `automation` labels.

## B. A script has a SQL error

The log shows the file name (`Applying sql/migrations/V00X__...`) and the SQL Server error (`Msg ...`).

1. Run it on your machine to see the same error: `./03_Container_Test/run-locally.sh`
2. Fix the script. Push. The check runs again.

## C. Validation found problems

The log lists one row per problem:

```
ColumnName     Problem
DiscountAmount Column allows NULL
DiscountAmount Amount column must be decimal(12, 2)
```

| Problem | Fix |
|---|---|
| `Column allows NULL` | Make it `NOT NULL` and add a named default |
| `Amount column must be decimal(12, 2)` | Change the type to `decimal(12, 2)` |

Example of a good column: [`05_Fix_and_Merge/.../V001__add_discount_amount.sql`](https://github.com/amyabelsql/DayOfData_Portland_2026/blob/main/05_Fix_and_Merge/files_to_copy/sql/migrations/V001__add_discount_amount.sql)

## Do not

- Do not change `T001__validate_orders.sql` to make your pull request pass. Rule changes need their own pull request and DBA approval.
- Do not merge with the check red, even if you have permission to bypass.
