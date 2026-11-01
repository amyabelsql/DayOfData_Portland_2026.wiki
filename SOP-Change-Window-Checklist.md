# SOP: Change Window Checklist

Use this for every production deploy of merged schema changes.
Copy the checklist into the issue for the change and tick items as you go.

**Change window:** Tuesdays and Thursdays, 7:00 to 8:00 PM Pacific. Outside the window needs the DBA lead.

## Before (day before)

```
- [ ] Pull request is merged and the Test schema check passed
- [ ] Rollback script is written in the pull request body
- [ ] Rollback script tested on a copy of the database
- [ ] Estimated run time noted (large tables: test on a full-size copy)
- [ ] App team knows the time, and whether the app needs a deploy too
- [ ] Posted in #dayofdata-changes with the PR link
```

## During

```
- [ ] Confirm a recent full backup exists (less than 24 hours old)
- [ ] Post "Starting" in #dayofdata-changes
- [ ] Run the migration with sqlcmd -b so it stops on the first error
- [ ] Run sql/tests/T001__validate_orders.sql against production
- [ ] Spot-check: SELECT TOP (10) * FROM dbo.Orders ORDER BY OrderID DESC;
- [ ] Post "Done" or "Rolled back" in #dayofdata-changes
```

## After

```
- [ ] Watch errors and blocking for 30 minutes
- [ ] Comment on the issue with what ran and when
- [ ] Close the issue (the card moves to Done)
```

## Stop and roll back if

- the migration errors partway through
- the validation script reports any rows
- blocking lasts more than 2 minutes
- the app team reports errors that started at the deploy time

Then follow the rollback in the pull request, and tell on call. See [[On-Call Guide|On-Call-Guide]].
