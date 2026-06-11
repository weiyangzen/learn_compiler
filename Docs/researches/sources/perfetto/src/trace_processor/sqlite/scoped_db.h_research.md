# Research: sources/perfetto/src/trace_processor/sqlite/scoped_db.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/scoped_db.h`
- Purpose: central RAII wrappers for SQLite raw handles used across trace processor SQLite code.
- Important symbols: `ScopedDb`, `ScopedStmt`, `ScopedSqliteString`, and `FreeSqliteString`.
- Dependencies: SQLite C API and `base::ScopedResource` from `perfetto/ext/base/scoped_file.h`.
- Integration role: gives uniform ownership for `sqlite3*`, `sqlite3_stmt*`, and strings returned by SQLite APIs such as `sqlite3_expanded_sql`.
- Risks: `ScopedStmt` explicitly disables close-result checking (`CheckClose=false`), so finalize failures are intentionally ignored; this matches SQLite cleanup style but can hide unusual shutdown errors.
- Study notes: this file is small but foundational because most higher-level wrappers rely on these aliases instead of managing raw SQLite resources directly.
