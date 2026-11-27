# Database rules

Where a rule can be enforced by the database, it goes in the database, and you
suggest it even when the request did not ask. The application check stays as
the second safeguard (`$HARNESS/core/policy.md`, R2 safeguards). Projects that
already use another engine follow the project; do not migrate engines inside a
feature.

Any schema change, however small, runs through
`$HARNESS/skills/database-modeling/SKILL.md`: inspect, propose, and wait for
explicit approval before writing entities, mappings, or migrations. A
migration is never applied without confirmation for that execution.

## Engine

PostgreSQL by default for any new datastore. Reach for a different engine only
with a reason written in the plan.

## Access: hand-written SQL, no ORM

New data access is SQL you write: a thin driver or mapper (Dapper, `pg`,
`postgres.js`) with bound parameters, never a query built from input.
Migrations are plain SQL files, versioned, reviewed, and applied by a pipeline
step. A schema generated from an ORM model hides the constraints, triggers, and
views this file asks for, so the SQL is the source of truth.

A project that already uses an ORM keeps it for the code that exists: removing
it is a migration of its own, not a drive-by. New queries beside it are still
plain SQL. Schema changes in a project that already uses EF Core migrations
stay EF Core migrations (rules in the `dotnet-backend` profile's
`references/efcore.md`): constraints, triggers, and views go in the mapping or
in `migrationBuilder.Sql`, and the generated SQL is reviewed before it is
applied. Other ORMs: the active profile's data reference. Record the split in
`AGENTS.md`.

## Modeling principles

- Normalize to 3NF. Denormalize only for a measured performance problem and
  with a defined owner for keeping the copies in sync.
- Every invariant rule becomes a constraint: `NOT NULL` by default, `UNIQUE` on
  business keys, `CHECK` for value domains, `FOREIGN KEY` always.
- Surrogate PK plus `UNIQUE` on the natural key. Without the `UNIQUE`,
  duplicates appear.
- `NULL` is the exception and needs a clear meaning ("does not apply" or "not
  provided yet").
- Do not model hypothetical requirements. Columns and tables come in when there
  is a use.
- Name constraints and indexes explicitly.
- Do not use: EAV, comma-separated lists in a column, polymorphic FKs
  (`entity_type` + `entity_id`), repeated columns (`phone1`, `phone2`), floating
  point for money.

## PostgreSQL

**Types**

| Data | Use | Avoid |
|---|---|---|
| PK | `bigint generated always as identity` | `serial`, `int` |
| PK exposed or generated outside the database | `uuid` with UUIDv7 (`uuidv7()` on PG 18+) | UUIDv4 on a large table, UUID in `text` |
| Date and time | `timestamptz` | `timestamp`, `timetz` |
| Text | `text` (with a `CHECK` if there is a real limit) | `char(n)`, `varchar(n)` by default |
| Money | `numeric` or an integer in cents | `money`, `float`, `double precision` |
| Semi-structured | `jsonb`, only for what is not filtered, joined, or validated | `json`, `jsonb` as a substitute for columns |

- Identifiers in `snake_case`, unquoted.
- Do not use table inheritance or `RULE`.

**Indexes**

- Create an index on every FK column; PostgreSQL does not create it for you.
- Every index needs a real query that justifies it. Check whether an existing
  index already serves it before creating another.
- Consider partial indexes (`WHERE deleted_at IS NULL`), expression indexes
  (`lower(email)`), `INCLUDE` for index-only scans, GIN for `jsonb`, arrays, and
  full-text.
- Use an exclusion constraint to prevent overlapping periods.

**Migrations on tables with data**

- `SET lock_timeout` before DDL.
- `CREATE INDEX CONCURRENTLY` (outside a transaction).
- FK and `CHECK` in two steps: `NOT VALID`, then `VALIDATE CONSTRAINT`.
- An incompatible change goes in stages: add the new, backfill in batches,
  switch usage, remove the old in a separate migration (and a separate deploy:
  `$HARNESS/core/lifecycle.md`, *Migration*).
- Renaming or dropping a column, changing a type, and adding `NOT NULL` without
  a default are risky operations: flag them in the proposal.

## Recurring decisions

Present these as options in the proposal, with the recommendation shown.

**Value list (status, type, category)**

| Situation | Choice |
|---|---|
| Fixed list, changes only by deploy | `text` + `CHECK (col in (...))` |
| Same case, needing ordering or a strong type | native `enum` (removing a value requires recreating the type) |
| List changes at runtime, has its own attributes, or is displayed from the database | lookup table with an FK, preferably with the text code as PK |
| Integer mapped from a code enum | avoid; if it is already the project's convention, explicit values in code and a `CHECK` in the database |

A native enum gains values with `ALTER TYPE ... ADD VALUE`; removing or
reordering one is a rebuild, so plan it as expand-contract.

**Set of options (flags)**

| Situation | Choice |
|---|---|
| Few stable options, used in filters | `boolean` columns |
| The set grows, has attributes, or is queried as "who has X" | N:N junction table |
| Simple set, queryable, with no need for an FK | `text[]` with a GIN index |
| Small, fixed, technical set, never filtered | integer bitmask; otherwise, do not use it |

A junction table has one row per value and room for per-value rules
(`enabled`, `fee`, `starts_at`).

**Other patterns** (propose them when the requirement appears, not before)

- Subtypes: single table with a discriminator (few specific columns), table per
  type (many specific columns or FKs).
- Reference to "one of several types": mutually exclusive nullable FKs with
  `CHECK (num_nonnulls(a_id, b_id) = 1)`, or a supertype table.
- Hierarchy: `parent_id` with a recursive CTE by default; `ltree` or a closure
  table if subtree reads are frequent.
- Soft delete: `deleted_at timestamptz` with partial `UNIQUE` indexes. Ask first
  whether archiving to another table serves better.
- History: a separate history table; validity periods with `WITHOUT OVERLAPS`
  (PG 18+) or an exclusion constraint.
- Historical value: copy into the row what was true at the time (the price on
  the order item).
- Balance: immutable entries with a derived balance, instead of an updated
  column.
- Optimistic concurrency: a version column or `xmin`.
- Idempotency: `UNIQUE` on a request key.
- Integration events: an outbox table written in the same transaction.
- Queue in the database: `SELECT ... FOR UPDATE SKIP LOCKED`.
- Multi-tenant: a `tenant_id` column in every table and in every `UNIQUE`
  index; RLS if the isolation must be guaranteed by the database.

## Rules the database holds

Suggest these constraints before writing the same rule in application code:
`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys with an explicit `ON DELETE`,
exclusion constraints (no overlapping ranges, one active row per owner), and
partial unique indexes for "at most one active ...".

When the requirement appears, not before:

- Triggers for invariants no constraint can express and for bookkeeping that
  must never be skipped: `updated_at`, an audit row, a derived column, a check
  across rows. Keep them small, deterministic, and free of network calls.
  A trigger is a migration: version it, name it for what it enforces, and test
  it against a real PostgreSQL, not a mock.
- Views for read shapes that several callers need, and aggregate views for
  totals and counters instead of recomputing them in each service.
- Materialized views only when the cost of the plain view is measured. Say how
  one is refreshed and how stale it may be (a job running `REFRESH
  MATERIALIZED VIEW CONCURRENTLY` is the usual answer).
- Generated columns for values derived from the same row.

Business decisions that change often, call out to other systems, or need
feature flags stay in the application. When unsure which side a rule belongs
on, say what each side costs and recommend one.

## Changing them

A new constraint, trigger, or view on a table with data is at least R1: show how
existing rows pass it (or the backfill), and the rollback. Dropping or
loosening one is R2 when other systems rely on it. Each constraint and trigger
gets a test that violates it and expects the database to refuse.

## Example

```sql
CREATE TABLE orders (
    id         bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status     text        NOT NULL DEFAULT 'pending',
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT orders_status_check CHECK (status IN ('pending', 'paid', 'cancelled'))
);

CREATE TABLE offer_channels (
    offer_id     uuid    NOT NULL,
    channel_code text    NOT NULL,
    enabled      boolean NOT NULL DEFAULT true,
    fee          numeric,
    CONSTRAINT offer_channels_pkey PRIMARY KEY (offer_id, channel_code),
    CONSTRAINT offer_channels_offer_fkey FOREIGN KEY (offer_id)
        REFERENCES offers (id) ON DELETE CASCADE,
    CONSTRAINT offer_channels_channel_fkey FOREIGN KEY (channel_code)
        REFERENCES channels (code) ON DELETE RESTRICT,
    CONSTRAINT offer_channels_fee_check CHECK (fee >= 0)
);
CREATE INDEX offer_channels_channel_code_idx ON offer_channels (channel_code);

-- when the requirement appears: bookkeeping that must never be skipped
CREATE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN NEW.updated_at = now(); RETURN NEW; END $$ LANGUAGE plpgsql;
CREATE TRIGGER orders_set_updated_at BEFORE UPDATE ON orders
    FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```
