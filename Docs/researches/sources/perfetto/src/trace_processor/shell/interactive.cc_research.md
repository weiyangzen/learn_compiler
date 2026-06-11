# Research: sources/perfetto/src/trace_processor/shell/interactive.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/interactive.cc`
Purpose: REPL implementation for interactive SQL querying and shell meta-commands.

Important symbols/configuration: optional `linenoise` path provides history/config management under `~/.config/perfetto`; fallback path uses `fgets`. `PrintQueryResultInteractively` paginates every 32 rows and formats values by `SqlValue` type. `StartInteractiveShell` handles dot-commands like `.dump`, `.read`, `.reset`, `.load-metrics-sql`, `.run-metrics`, and `.width`.

Dependencies/integration: depends on `TraceProcessor::ExecuteQuery`, metrics helpers, query-file execution, and database export helpers. Build behavior changes with `PERFETTO_TP_LINENOISE`.

Risks/study notes: non-linenoise input buffer is fixed at 1024 bytes; `.run-metrics` only works if metrics/options were injected by caller; interactive output truncates strings to column width and does not escape them.
