---
name: database-modeling
description: Model or change a relational schema with the user's approval before any code - inspect existing entities, mappings, and migrations, ask only what changes the design, propose tables, columns, keys, constraints, and indexes with options and costs, wait for explicit approval, implement only what was approved, and show the generated migration SQL. Use before creating or altering tables, persisted entities, columns, relationships, foreign keys, constraints, indexes, enums or value lists, and before adding, generating, or applying migrations (EF Core, SQL files, DbContext, entity configurations); also when asked to model, review, or evolve a schema, or to add an entity or field that gets stored, even if the database is not mentioned. Not for query tuning without a schema change (use plan).
---

# Database modeling

The schema outlives the code and is expensive to fix once there is data. So
every modeling decision goes through the user before it becomes code, and the
database is what guarantees integrity.

## Before you start

- If `.engineering/overrides/database-modeling.md` exists, read it and apply it.
- Read `$HARNESS/core/database.md`: the modeling principles, PostgreSQL types,
  indexes, migrations on tables with data, and recurring decisions the
  proposal draws on.
- Read the active profile's data reference (`dotnet-backend`:
  `references/efcore.md`; `node-backend`: `references/database.md`).
- Read `.engineering/memory/INDEX.md` and open entries about the database.

## Procedure

Follow this order for any schema change, however small. A schema change never
takes the R0 fast path.

1. **Inspect what exists.** Read the related entities, mapping configurations,
   and migrations. Follow the conventions already adopted (names, PK type, enum
   strategy, soft delete). Reuse existing tables and patterns before creating
   new ones.
2. **Clarify the domain.** Ask only what changes the design: cardinality, what
   is required, what is unique, who changes value lists (deploy or a user at
   runtime), whether history is needed, expected volume when it matters. Do not
   ask what you can find out by reading the code.
3. **Present the proposal before writing code.** Include:
   - tables and columns with type and nullability;
   - PKs, FKs (with the delete behavior), `UNIQUE` and `CHECK`;
   - indexes, each with the query that justifies it;
   - for each decision with a real alternative: the options, the recommended
     one, and its cost;
   - any deviation from the project's conventions or from these guidelines,
     flagged as a deviation.
4. **Ask for explicit approval and wait.** Use the question tool when there is
   one. Ask separately about the decisions that have a real alternative; do not
   turn obvious choices into questions. Do not create entities, mappings, or
   migrations before the yes.
5. **Implement only what was approved.** If a new decision comes up during
   implementation, stop and ask. The approval covers that change, not the ones
   after it.
6. **Show the generated migration.** After generating it, present the resulting
   SQL and point out destructive or table-locking operations. Never apply a
   migration to any database, or run DDL or destructive SQL, without explicit
   confirmation for that execution.

If the user rejects a suggestion, follow their choice without insisting. Warn
once if the choice brings an integrity or data-loss risk.

## Output

The proposal (step 3), before any code:

```markdown
## Schema proposal: <title>

**Existing conventions followed**: names, PK type, enum strategy, soft delete (file:line)

| Table | Column | Type | Null | Notes |
|---|---|---|---|---|

**Keys and constraints**: PK, FK (`ON DELETE ...`), `UNIQUE`, `CHECK`, each named
**Indexes**: name, columns, the query that justifies it
**Decisions**: per decision with a real alternative - options, recommendation, its cost
**Deviations**: from project conventions or `$HARNESS/core/database.md`, or "none"
**Risky operations**: rename, drop, type change, `NOT NULL` without default, locks, or "none"
**Reversibility**: R1 or R2, with the reason
```

After approval and implementation (step 6): the migration's SQL, the
destructive or locking operations in it, and the question whether to apply it,
naming the target database.
