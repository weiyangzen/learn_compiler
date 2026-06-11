# Research: sources/perfetto/src/trace_processor/shell/export_subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/export_subcommand.cc`
Purpose: implements `export`, which loads a trace and writes a database export.

Important symbols/configuration: validates positional `format`, requires `sqlite`, enforces `-o FILE`, loads trace via shared helpers, then calls `ExportTraceToDatabase`.

Dependencies/integration: depends on `common_flags` for trace processor setup and on `shell_utils` for the actual export implementation.

Risks/study notes: only SQLite export is supported here; trace file is positional arg 2, so flag parsing/order matters.
