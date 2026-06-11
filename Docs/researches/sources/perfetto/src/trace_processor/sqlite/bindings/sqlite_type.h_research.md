# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_type.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_type.h`
Purpose: local enum mapping SQLite runtime value types.

Important symbols/configuration: `sqlite::Type` mirrors `SQLITE_NULL`, `SQLITE_INTEGER`, `SQLITE_TEXT`, `SQLITE_FLOAT`, `SQLITE_BLOB`.

Dependencies/integration: used by column/value wrappers.

Risks/study notes: this only represents storage classes, not richer type affinity information.
