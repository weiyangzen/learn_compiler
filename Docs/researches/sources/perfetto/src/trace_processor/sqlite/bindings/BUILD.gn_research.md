# Research: sources/perfetto/src/trace_processor/sqlite/bindings/BUILD.gn

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/BUILD.gn`
Purpose: GN target for header-only SQLite wrapper/binding utilities.

Important symbols/configuration: `source_set("bindings")` lists only headers, depends on SQLite and base deps, and is visible only to `..:sqlite`.

Dependencies/integration: isolates low-level wrapper API used by the main SQLite implementation.

Risks/study notes: visibility restriction suggests these wrappers are intentionally internal, despite being fairly generic.
