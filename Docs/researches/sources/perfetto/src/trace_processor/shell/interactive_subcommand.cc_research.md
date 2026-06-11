# Research: sources/perfetto/src/trace_processor/shell/interactive_subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/interactive_subcommand.cc`
Purpose: default shell mode that opens an interactive SQL REPL on a loaded trace.

Important symbols/configuration: only subcommand-specific flag is `--wide`, doubling default column width. `Run` requires a trace file, builds/setup trace processor, loads trace, optionally installs a SIGINT handler calling `InterruptQuery`, starts the shell, then writes metatrace if configured.

Dependencies/integration: reuses `common_flags`, `interactive`, and `metatrace` helpers.

Risks/study notes: signal handler stores a static raw pointer to `TraceProcessor`; safe only for this process model. Metatrace write happens after REPL exit, not per-query.
