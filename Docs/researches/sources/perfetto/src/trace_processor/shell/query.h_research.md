# Research: sources/perfetto/src/trace_processor/shell/query.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/query.h`
Purpose: declarations for query helpers and the `QueryResult` materialized form.

Important symbols/configuration: `QueryResult` is a fully stringified table. Declares helpers for extract/print/run/perf-file flows.

Dependencies/integration: used by query/summarize/interactive paths.

Risks/study notes: stringified intermediate can be memory-heavy for large result sets; callers should prefer streaming only where output semantics allow it.
