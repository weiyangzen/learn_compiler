# Research: sources/perfetto/src/trace_processor/metrics/sql/trace_stats.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/trace_stats.sql`
- Purpose: aggregates trace-analysis stats into proto records grouped by `(name, idx, source, severity)`.
- Important symbols: `trace_stats_output`; mapping of source/severity strings to enum-like proto labels.
- Dependencies/integration: formats the `stats` view into `TraceAnalysisStats`.
- Risks/study notes: `value` is summed across machine/trace dimensions by design, which is correct for this output but loses raw row multiplicity.
