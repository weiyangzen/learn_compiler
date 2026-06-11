# Research: sources/perfetto/src/trace_processor/sqlite/sqlite_connection.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sqlite_connection.h`
- Purpose: declares the SQLite connection wrapper and its nested prepared-statement wrapper.
- Important symbols: `SqliteConnection`, nested `PreparedStatement`, callback typedefs for scalar/aggregate/window functions, `CreateConnectionToNewDatabase`, explicit constructor from shared `SqliteDatabase`, `Fork`, `PrepareStatement`, registration/unregistration APIs, module registration, and commit/rollback hook APIs.
- Dependencies: SQLite, `base::Status`, `ScopedDb`, `ScopedSqliteString`, and `SqlSource`.
- Integration role: public façade for SQLite use inside trace processor, abstracting raw C APIs behind RAII and status-returning methods.
- Risks: move operations are deleted, so ownership/lifetime is intentionally rigid. Comments note that forked connections share only underlying storage, not per-connection registrations or module state.
- Study notes: this header plus `sqlite_connection.cc` define the contract around shared-database/multiple-connection behavior; it is important for understanding module state sharing work elsewhere.
