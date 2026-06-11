# Research: sources/perfetto/src/trace_processor/shell/interactive.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/interactive.h`
Purpose: declares REPL entrypoint and its option bundle.

Important symbols/configuration: `InteractiveOptions` carries column width, metric output mode, extension list, metric list, and descriptor pool pointer. `StartInteractiveShell` consumes a live `TraceProcessor`.

Dependencies/integration: shared by `interactive_subcommand`, `query_subcommand`, `metrics_subcommand`, and `summarize_subcommand`.

Risks/study notes: `pool` is present but unused in visible `interactive.cc`; likely carried for broader metrics-related context.
