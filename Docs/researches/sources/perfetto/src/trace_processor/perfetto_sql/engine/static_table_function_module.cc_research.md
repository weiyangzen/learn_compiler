# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/static_table_function_module.cc

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/static_table_function_module.cc`
Purpose: implements SQLite virtual tables for built-in/static C++ table functions.

- Important symbols:
  - `ToSqliteCreateTableType` and `CreateTableStmt`: map dataframe storage spec into SQLite table declaration, adding hidden arg columns and `_auto_id` PK.
  - `Create`/`Connect`: create vtab schema from `StaticTableFunction::CreateSpec()`.
  - `BestIndex`: validates hidden argument constraints and increments `best_idx_num`; no deeper planning shown.
  - `Open`/`Filter`/`Column`: create function cursor, convert SQLite values to `SqlValue`, run the function, and expose dataframe output via `DataframeModule::SqliteResultCallback`.
- Dependencies: plugin registration `StaticTableFunction`, dataframe specs, SQLite utils/bindings, `DataframeModule` result visitor, metatrace.
- Integration role: adapts plugin-provided static table functions into the same SQLite query surface as runtime functions and dataframes.
- Risks:
  - Hidden argument columns are returned as `NULL`, matching runtime-table-function behavior.
  - `CreateTableStmt` maps only a limited set of dataframe storage types; others fatal.
  - `BestIndex` returns `SQLITE_CONSTRAINT` on invalid argument use, which comment notes produces cryptic user errors.
- Study notes: actual function execution is fully delegated to `StaticTableFunction::Cursor::Run` and dataframe output.
