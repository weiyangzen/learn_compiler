# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection.cc

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/perfetto_sql_connection.cc`
Purpose: main execution engine for PerfettoSQL. It parses mixed PerfettoSQL/SQLite input, executes Perfetto-specific statements itself, and delegates plain SQLite statements to `SqliteConnection`.

- Important symbols/helpers:
  - `SqliteStmtValueFetcher` / `SqliteStmtValueViewFetcher`: read SQLite row values into dataframe builders; the “view” variant maps blobs to null for validation.
  - `IncrementCountForStmt`: execution accounting, with special suppression rules for fake/ignored outputs.
  - `AddTracebackIfNeeded`: prepends `SqlSource` traceback once.
  - Schema/type helpers: `ValidateAndGetEffectiveSchema`, `GetColumnNamesFromSelectStatement`, `ArgumentTypeToDataframeType`, `GetTypesFromSelectStatement`, `CreateDataframeFromSqliteStatement`.
  - Constructor registers built-in vtab modules: `runtime_table_function`, `__intrinsic_static_table_function`, `__intrinsic_dataframe`, and creates `perfetto_tables`.
  - Execution core: `Execute`, `ExecuteUntilLastStatement`, `ExecuteUntilLastStatementImpl`, `ProcessFrame`, `ResolveExtensionStatement`.
  - PerfettoSQL handlers: `ExecuteCreateFunction`, `ExecuteCreateTable`, `ExecuteCreateView`, `ExecuteCreateMacro`, `ExecuteCreateIndex`, `ExecuteDropIndex`, `ExecuteInclude`.
  - Include pipeline: `IncludePackageImpl`, `IncludeModuleImpl`, `PushIncludeFrame`, `IsKeyOnIncludeStack`.
  - Function safety: `RegisterLegacyRuntimeFunction`, `EnableSqlFunctionMemoization`, `RegisterFunctionAndAddToRegistry`, `GetFunctionContextOrNull`, `IsIntrinsicFunction`.
- Dependencies: parser (`PerfettoSqlParser`), database-shared state (`PerfettoSqlDatabase`), SQLite bindings, dataframe builders, module state managers, module registries, and metatrace instrumentation.
- Integration role:
  - Orchestrates end-to-end execution for user SQL.
  - Converts `CREATE PERFETTO TABLE` into dataframe materialization + intrinsic vtab creation.
  - Converts `CREATE PERFETTO FUNCTION ... RETURNS TABLE` into runtime table-function vtabs.
  - Shares macro/package/include state across forked connections via `PerfettoSqlDatabase`.
- Risks:
  - `CREATE PERFETTO TABLE` and runtime table-function replacement are noted as non-atomic drop/create flows.
  - Include correctness depends on explicit stack discipline and poison propagation.
  - Security-sensitive intrinsic-vs-managed function distinction is enforced manually via `fn_registry_`; misuse would risk type confusion.
  - View validation deliberately treats blobs as nulls under extra checks, which may hide some type mismatches.
- Study notes:
  - The execution stack replaces recursive include execution with iterative frames (`kRoot`, `kInclude`, `kWildcard`).
  - Dummy SQL rewriting preserves statement tracebacks after PerfettoSQL side effects are handled outside SQLite.
