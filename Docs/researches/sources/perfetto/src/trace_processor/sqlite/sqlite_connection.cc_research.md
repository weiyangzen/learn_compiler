# Research: sources/perfetto/src/trace_processor/sqlite/sqlite_connection.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sqlite_connection.cc`
- Purpose: implements a higher-level wrapper around a single SQLite connection, including initialization, connection forking, statement preparation, function/module registration, hooks, and error reporting.
- Important symbols/configuration: `EnsureSqliteInitialized`, `InitializeSqlite`, `GetErrorOffsetDb`, `kSqliteOpenFlags`, constructor lookaside tuning via `SQLITE_DBCONFIG_LOOKASIDE`, `PrepareStatement`, registration helpers, commit/rollback hook setters, and `PreparedStatement::{Step,sql}`.
- Dependencies: SQLite C API, `SqliteDatabase` for shared memdb URI, `ScopedDb/ScopedStmt`, `SqlSource`, Perfetto status/logging/metatrace, and optional `sqlite3_percentile_init` behind `PERFETTO_TP_PERCENTILE`.
- Integration role: primary execution bridge between trace processor and SQLite. It turns provenance-aware `SqlSource` into prepared statements and exposes registration points for user-defined SQL functions and vtab modules.
- Risks: global SQLite init is forced through a static lambda because standalone builds use `SQLITE_THREADSAFE=0`; external embedders may initialize SQLite differently, and the code explicitly tolerates `SQLITE_MISUSE` from `sqlite3_config`. The connection assumes single-threaded use and disables SQLite mutexes. Lookaside sizing is a fixed memory/perf tradeoff per connection.
- Study notes: two notable design choices are shared memdb URIs for forked connections and traceback-rich error statuses assembled at both prepare time and step time.
