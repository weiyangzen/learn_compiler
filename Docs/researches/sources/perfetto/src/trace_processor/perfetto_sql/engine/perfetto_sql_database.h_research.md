# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_database.h

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_database.h`
Purpose: declares the shared database object underlying forked PerfettoSQL connections.

- Important symbols:
  - Shared registries: `packages_`, `macros_`, `committed_dataframes_`, `committed_runtime_table_functions_`, `committed_static_table_functions_`.
  - `IncludeClaim` and `IncludeClaimResult`: encode the single-owner lifecycle of an include slot.
  - Test helpers: `IsModuleIncluded`, `IsModulePoisoned`.
- Dependencies: thread annotations, committed-state manager, parser macro type, SQLite database wrapper, package utilities.
- Integration role: separates connection-local execution state from database-global state, enabling multiple connections over one logical PerfettoSQL database.
- Risks:
  - API contract requires callers to finalize include claims exactly once semantically; destructor only performs transient release.
  - Include cycle detection is intentionally not handled here; callers must walk execution stacks.
- Study notes: comments are the main specification for include semantics and should be read alongside `perfetto_sql_connection.cc`.
