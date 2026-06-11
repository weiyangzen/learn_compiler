# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection.h

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection.h`
Purpose: public API and internal structure definition for the PerfettoSQL connection/execution engine.

- Important symbols:
  - `ExecutionStats` / `ExecutionResult`: expose last-statement metadata and stepped `PreparedStatement`.
  - `Initializer`: batched startup registration payload for tables, table functions, modules, scalar/aggregate/window functions.
  - `Transaction`: RAII `BEGIN`/`COMMIT`.
  - `RegisterVirtualTableModule` overloads: non-owning and SQLite-owned context registration; auto-registers `ModuleStateManagerBase` contexts for commit/rollback callbacks.
  - `RegisterFunctionArgs`: carries name/argc/determinism and crucial `is_intrinsic` safety bit.
  - Templated `RegisterFunction`, `RegisterAggregateFunction`, `RegisterWindowFunction`, and registration builder helpers at file end.
  - Internal execution-frame model: `FrameType`, `FrameResult`, `ExecutionFrameAux`, `ExecutionFrame`.
  - Registries: `intrinsic_function_registry_`, `fn_registry_`, `virtual_module_state_managers_`.
- Dependencies: SQLite connection/module abstractions, parser types, dataframe/static/runtime table-function modules, package/module utilities, hash containers.
- Integration role: defines the boundary between higher-level trace processor setup and the lower-level SQLite-backed execution runtime.
- Risks:
  - Caller must set `is_intrinsic` correctly when registering functions; default is conservative but mistakes would affect replacement/memoization safety.
  - `SqliteRegisteredObjectCount()` depends on runtime counters staying in sync with registrations.
  - Connection shares database-scoped state but owns per-connection SQLite/function/module state, so fork behavior matters.
- Study notes: comments are unusually strong and document key invariants, especially around include execution, context downcasting, and parser caching.
