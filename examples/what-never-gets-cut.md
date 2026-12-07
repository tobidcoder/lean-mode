# Example: what never gets cut

This is an illustrative example. It shows one answer at the **ultra** level, the shortest one, and points out every part that was kept in full.

---

**You:** `/lean ultra`

**AI:** `lean: on (ultra)`

**You:** Migrate the users table to add a `plan` column, and tell me how to roll it back. We have about 40,000 rows.

**AI:**

> 1. Backup → `pg_dump -t users mydb > users_backup.sql`
> 2. Migrate:
> ```sql
> ALTER TABLE users ADD COLUMN plan TEXT NOT NULL DEFAULT 'free';
> ```
> 3. Rollback:
> ```sql
> ALTER TABLE users DROP COLUMN plan;
> ```
> ~40,000 rows → fast on Postgres 11+ (default stored in catalog, no rewrite)
>
> ⚠ Rolling back drops the column and any plan values written after the migration, so take a fresh backup before you roll back.

---

## What was kept, even at ultra

| Kept in full | Where |
|---|---|
| Commands | `pg_dump -t users mydb > users_backup.sql` |
| Code blocks | Both SQL statements, unchanged |
| Numbers and versions | 40,000 rows, Postgres 11+ |
| Step order | Numbered 1, 2, 3 |
| The warning | A full sentence, starting with ⚠ |

## What was cut

- "Sure, here's how you can do that"
- A paragraph explaining what a migration is
- "Let me know if you need anything else"

## And files stay normal

If you then say "write this as a migration file", the file is written in your project's normal style, with comments, as if Lean Mode were off. Only the chat around it stays short:

> `migrations/20261207_add_plan.sql` ✓ written
