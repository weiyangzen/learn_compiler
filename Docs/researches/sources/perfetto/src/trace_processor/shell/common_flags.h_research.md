# Research: sources/perfetto/src/trace_processor/shell/common_flags.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/common_flags.h`
Purpose: declarations for shared shell options and helper functions used by all subcommands.

Important symbols/configuration: `GlobalOptions` stores shared CLI state, including trace loading flags, dev flags, SQL package overrides, metric extension raw/parsed state, metatrace configuration, and help/version toggles. Declares `GetGlobalFlagSpecs`, `FormatSubcommandUsage`, `ParseFlags`, `BuildConfig`, `SetupTraceProcessor`, and `LoadTraceFile`.

Dependencies/integration: imports `metrics.h` and `subcommand.h`, exposing the shell’s common control plane to subcommand implementations.

Risks/study notes: comments document an important sequencing requirement: metric extension parsing must happen after flag parsing but before config/setup.
