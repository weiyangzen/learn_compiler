# Research: sources/perfetto/src/trace_processor/shell/common_flags.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/common_flags.cc`
Purpose: central implementation for global CLI flags, usage formatting, config construction, trace processor setup, and trace loading.

Important symbols/configuration: `GetGlobalFlagSpecs` defines shared flags like `--dev`, SQL package overrides, metric extensions, metatrace, sorting, and trace ingestion toggles. `ParseFlags` merges subcommand and global `FlagSpec`s into `getopt_long` tables and collects positional args. `BuildConfig` maps `GlobalOptions` into `trace_processor::Config`. `SetupTraceProcessor` applies stdlib/package overrides, metric extensions, metatracing, and registered files. `LoadTraceFile` loads the trace, detects proto traces via `metadata`, optionally symbolizes/deobfuscates, calls `NotifyEndOfFile`, and prints stats.

Dependencies/integration: drives most shell subcommands; relies on platform hooks (`TraceProcessorShell_PlatformInterface`), metrics helpers, SQL package helpers, metatrace helpers, symbolizer/deobfuscator utilities, and the public `TraceProcessor` API.

Risks/study notes: flag parsing assigns synthetic numeric IDs for long-only options and must keep handler ordering aligned; symbolization/deobfuscation only run for traces whose metadata reports `"proto"`; dev-only overrides are enforced here, not at flag parse time; `atoi`-based parsing is permissive and does not validate malformed numeric inputs.
