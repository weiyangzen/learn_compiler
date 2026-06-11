# Research: sources/perfetto/src/trace_processor/util/symbolizer/symbolize_database.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/symbolize_database.cc`
Purpose: orchestrates symbolization over an entire loaded trace-processor database and formats user-facing summaries.

Important symbols/configuration: SQL queries `kQueryUnsymbolized` and `kQueryMappingsWithoutBuildId`; grouping type `UnsymbolizedMapping`; symbolizer factories for index/find modes; `SymbolizeDatabaseWithSymbolizer` which converts `SymbolizeResult` into serialized `TracePacket.module_symbols`; and summary-format helpers for successes, failures, skipped mappings, color hints, and kernel-specific advice.

Dependencies/integration: depends on `TraceProcessor` SQL API, protobuf writers, `BuildId`, local symbolizer, Breakpad symbolizer, and summary formatting for CLI/tooling.

Risks/study notes: symbolization happens per `(mapping_name, build_id, load_bias)` bucket and per configured symbolizer source. Failed-attempt merging is additive and can duplicate attempted paths across symbolizers. `SymbolizerError` is currently only used for “no paths configured”; deeper symbolizer failures are represented in result details instead of top-level hard failure.
