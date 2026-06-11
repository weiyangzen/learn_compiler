# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/runtime_table_function.cc

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/runtime_table_function.cc`
Purpose: implements SQLite virtual tables for runtime-defined SQL table functions (`CREATE PERFETTO FUNCTION ... RETURNS TABLE ... AS ...`).

- Important symbols:
  - `CreateTableStrFromState`: synthesizes SQLite schema from return values plus hidden input columns and hidden `_primary_key`.
  - `Create`/`Connect`: declare schema and bind persistent state via `ModuleStateManager`.
  - `BestIndex`: validates only hidden argument-column constraints via `sqlite::utils::ValidateFunctionArguments`; output constraints are ignored.
  - `Open`/`Close`: reuse a prepared statement when possible.
  - `Filter`: prepares or resets the SQL body, binds function arguments with `MaybeBindArgument`, then delegates stepping to `Next`.
  - `Column`: exposes result columns directly, argument columns as `NULL`, and primary key as `next_call_count`.
- Dependencies: `PerfettoSqlConnection`, SQLite utils/bindings, function prototype utilities, module state manager, metatrace.
- Integration role: turns SQL-defined table functions into SQLite vtabs that execute nested SQL on demand.
- Risks:
  - BestIndex intentionally ignores output-column constraints, so some queries may be less efficient.
  - Hidden input columns return `NULL`, not original argument values; SQL introspection on those columns may surprise callers.
  - Primary key is synthetic call-count-based state, not sourced from SQL body.
- Study notes: statement reuse is per-vtab/cursor and relies on reset+clear-bindings discipline.
