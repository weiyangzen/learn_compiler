# Research: sources/perfetto/src/trace_processor/shell/summarize_subcommand.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/summarize_subcommand.h`
Purpose: declaration for `summarize`.

Important symbols/configuration: stores metrics-v2 selector, metadata query ID, output format, post-query path, perf file, and interactive toggle.

Dependencies/integration: implementation-only state.

Risks/study notes: no validation here; empty `metrics_v2_` means “no built-in v2 metrics”, while `"all"` has special meaning in implementation.
