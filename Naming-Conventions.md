# Naming Conventions

One way to name things, so anyone can find them and tools can rely on them.
The **Test schema** workflow and the board automation depend on some of these names. Those rows are marked **(tooling)**.

## SQL files

| Kind | Folder | Pattern | Example |
|---|---|---|---|
| Baseline | `sql/baseline/` | `B###__description.sql` | `B001__create_orders.sql` |
| Migration **(tooling)** | `sql/migrations/` | `V###__description.sql` | `V001__add_discount_amount.sql` |
| Test **(tooling)** | `sql/tests/` | `T###__description.sql` | `T001__validate_orders.sql` |

- Three-digit number, then **two** underscores, then lowercase words joined by one underscore.
- Files run in name order, so numbers must not repeat. Take the next free number.
- Never edit a migration that is already on `main`. Add a new one.

## Database objects

| Object | Pattern | Example |
|---|---|---|
| Table | Plural PascalCase, `dbo` schema | `dbo.Orders` |
| Column | PascalCase. IDs end in `ID`. | `CustomerID`, `OrderDate` |
| Money column **(tooling)** | Ends in `Amount`, `decimal(12, 2)` | `TotalAmount`, `DiscountAmount` |
| Primary key | `PK_<Table>` | `PK_Orders` |
| Foreign key | `FK_<Table>_<RefTable>` | `FK_Orders_Customers` |
| Check | `CK_<Table>_<Column>` | `CK_Orders_TotalAmount` |
| Default | `DF_<Table>_<Column>` | `DF_Orders_DiscountAmount` |
| Index | `IX_<Table>_<Col1>[_<Col2>]` | `IX_Orders_CustomerID_OrderDate` |

Always name constraints. SQL Server makes up names like `DF__Orders__Disco__3B75D760` otherwise, and those differ on every server.

## Git

| Thing | Pattern | Example |
|---|---|---|
| Branch | `feature/<short-description>` | `feature/orders-discount-amount` |
| Hot fix branch | `fix/<short-description>` | `fix/orders-check-constraint` |
| Commit message | Imperative, under 72 characters | `Add DiscountAmount to Orders` |
| Pull request title | Same as the main commit | `Add DiscountAmount to Orders` |
| Pull request body **(tooling)** | Must include `Closes #<issue>` | `Closes #7` |

`Closes #<issue>` is what moves the card on the board. Without it, the board does not know which issue the pull request is for.

## Labels

| Label | Meaning |
|---|---|
| `schema-change` **(tooling)** | A change to a table. Puts the issue on the board. |
| `on-call` | Opened by on call for something broken |
| `automation` | About a workflow, script, or the board |
| `documentation` | README or wiki change |

## Project board columns (tooling)

`Backlog` → `In Progress` → `In Review` → `Done`. Exact spelling and capitals. The workflow looks them up by name.
