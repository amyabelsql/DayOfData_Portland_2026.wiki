# SOP: Schema Change

How we change a table, from request to merge. Follow every step. If a step does not apply, say so in the pull request.

**Owner:** DBA team · **Applies to:** any change under `sql/` · **Last reviewed:** Nov 2026

## Steps

| # | Who | Do this | You should see |
|---|---|---|---|
| 1 | Requester | Open an issue with the **[Schema change form](https://github.com/amyabelsql/DayOfData_Portland_2026/issues/new/choose)** | Card in **Backlog** |
| 2 | DBA | Read the request. Ask questions in the issue. | |
| 3 | Author | Create a branch `feature/<short-description>` (SSMS: Git → New Branch) | |
| 4 | Author | Add the next `V###__description.sql` file to `sql/migrations/`. Update app code in the same branch if needed. | |
| 5 | Author | Run the test on your machine: `./03_Container_Test/run-locally.sh` | `Orders validation PASSED.` |
| 6 | Author | Push. Open a **draft** pull request with `Closes #<issue>` in the body. | Card in **In Progress** |
| 7 | Author | When ready, select **Ready for review**. Request a **Copilot** review (Balanced; Max for risky changes). | Card in **In Review** |
| 8 | Author | Fix everything the **Test schema** check and Copilot find. Push again. | Green check |
| 9 | DBA | Review the pull request. Approve, or request changes. | Approval |
| 10 | Author | Merge. Delete the branch. | Card in **Done** |
| 11 | DBA | Deploy in the next change window. See [[SOP: Change Window Checklist|SOP-Change-Window-Checklist]]. | |

## Rules every migration must follow

- New columns are **NOT NULL**. If the table has rows, add a named default (`DF_<Table>_<Column>`).
- Money columns are **`decimal(12, 2)`**.
- Name every constraint. See [[Naming Conventions|Naming-Conventions]].
- App code uses parameterized queries.
- Never edit a migration already on `main`.

The first two are enforced by [`T001__validate_orders.sql`](https://github.com/amyabelsql/DayOfData_Portland_2026/blob/main/sql/tests/T001__validate_orders.sql).

## When to use Max review

Choose **Max** instead of Balanced when the change:

- drops or renames a column
- changes a data type on a table with data
- touches both `sql/` and `app/` in ways that depend on each other

## Rollback

Every migration that changes data or types needs a written rollback in the pull request body, for example:

```sql
ALTER TABLE dbo.Orders DROP CONSTRAINT CK_Orders_DiscountAmount;
ALTER TABLE dbo.Orders DROP CONSTRAINT DF_Orders_DiscountAmount;
ALTER TABLE dbo.Orders DROP COLUMN DiscountAmount;
```
