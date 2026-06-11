# Research: sources/perfetto/src/trace_processor/shell/convert_subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/convert_subcommand.cc`
Purpose: implements `convert`, a shell subcommand that forwards to the existing `traceconv` tool.

Important symbols/configuration: `GetFlags` exposes traceconv-style conversion flags (`--truncate`, `--pid`, `--java-heap`, symbol/proguard options, etc.). `Run` builds a synthetic `argv` vector from stored option fields plus positional args, then calls `traceconv::TraceconvMain`.

Dependencies/integration: wraps `perfetto/ext/traceconv/traceconv.h` instead of reimplementing conversion logic. Uses base status reporting and shared `Subcommand` interface.

Risks/study notes: this is explicitly transitional (`TODO` says inline traceconv logic later). Behavior is coupled to traceconv CLI semantics; string-backed `argv_ptrs` are only safe because `args_storage` outlives the call.
