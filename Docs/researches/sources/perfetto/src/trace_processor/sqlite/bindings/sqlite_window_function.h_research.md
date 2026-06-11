# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_window_function.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_window_function.h`
Purpose: prototype contract for SQLite window functions.

Important symbols/configuration: declares required static callbacks `Step`, `Inverse`, `Value`, `Final`; `Context` type alias can be overridden.

Dependencies/integration: lightweight ABI declaration only.

Risks/study notes: no helper methods here unlike scalar/aggregate wrappers, so implementations must interact with SQLite context APIs directly.
