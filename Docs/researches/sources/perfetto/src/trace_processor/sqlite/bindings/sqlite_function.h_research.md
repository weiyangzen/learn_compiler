# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_function.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_function.h`
Purpose: template contract for scalar SQLite functions with optional user data and auxdata.

Important symbols/configuration: declares required `Step` signature, `GetUserData`, `GetAuxData`, and `SetAuxData` overloads that accept either `unique_ptr` or raw pointer plus destructor.

Dependencies/integration: abstraction over `sqlite3_user_data`, `sqlite3_get_auxdata`, and `sqlite3_set_auxdata`.

Risks/study notes: despite the name `Step`, this is a scalar function wrapper, so implementers need to map SQLite terminology carefully.
