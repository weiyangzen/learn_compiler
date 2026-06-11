# Research: sources/perfetto/src/trace_processor/shell/query_subcommand.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/query_subcommand.h`
Purpose: declaration for `query`.

Important symbols/configuration: stores query source flags, structured-query state, REPL/perf toggles.

Dependencies/integration: private `RunStructuredQuery` separates advanced path.

Risks/study notes: fields reveal mutually interacting modes; implementation does the real conflict resolution.
