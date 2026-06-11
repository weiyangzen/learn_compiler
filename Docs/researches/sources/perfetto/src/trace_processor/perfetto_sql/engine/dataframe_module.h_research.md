# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/dataframe_module.h

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/dataframe_module.h`
Purpose: declares the SQLite virtual table adapter for `dataframe::Dataframe`, exposing Perfetto dataframe-backed tables to SQLite queries.

- Important symbols:
  - `DataframeModule`: `sqlite::Module<DataframeModule>` with `kCreateOnly`, read-only, transaction-aware.
  - `State`: owns or references a `dataframe::Dataframe`; tracks `named_indexes`.
  - `Context`: `ModuleStateManager` wrapper plus `temporary_create_state` handoff used during `CREATE VIRTUAL TABLE`.
  - `SqliteValueFetcher`: bridges SQLite constraint values into dataframe cursor/filter APIs; fixed `std::array<sqlite3_value*, 16>` suggests a hard cap for iterator-backed inputs handled here.
  - `SqliteResultCallback`: converts dataframe cells back into SQLite result types.
  - `Vtab`/`Cursor`: retain per-table state, best-index metadata, ID-column index, and active dataframe cursor.
- Dependencies: dataframe cursor/spec APIs, SQLite binding helpers, and `sqlite::ModuleStateManager` for transactional state/versioning.
- Integration role: central storage adapter used by `PerfettoSqlConnection` for static tables and `CREATE PERFETTO TABLE` materializations; also supports SQL-managed index names.
- Risks:
  - Header shows fixed-size fetcher storage (`16`) without visible guard here.
  - State can be owning or non-owning; callers must respect dataframe lifetime.
  - Index bookkeeping is name-based and separate from SQLite schema objects.
- Study notes: actual filtering, index selection, and row materialization behavior live in the `.cc` implementation not shown here.
