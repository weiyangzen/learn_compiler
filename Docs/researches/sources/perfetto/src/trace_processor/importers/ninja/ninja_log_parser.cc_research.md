# Research: sources/perfetto/src/trace_processor/importers/ninja/ninja_log_parser.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/ninja/ninja_log_parser.cc`
Purpose: parses chunked `ninja.log` text into synthetic scheduling slices representing build jobs. Important symbols: `Parse` handles chunk accumulation, header/version validation (`# ninja log v5` only), per-line field parsing, dedup/merge by `(cmdhash,start,end)`, and `OnPushDataToSorter` sorts jobs and assigns them to inferred worker tracks. Dependencies/integration: uses `TraceProcessorContext`, `ProcessTracker`, `TrackTracker`, `SliceTracker`, `StatsTracker`, `TraceStorage`, and `StringSplitter`; output is emitted as thread tracks under a synthetic `"Build"` process. Risks/study notes: parse errors increment `stats::ninja_parse_errors` and skip lines, worker assignment is heuristic rather than authoritative, the TODO notes merged outputs really should be finalized at EOF, and the visible implementation does not separate multiple ninja invocations into distinct processes despite the header comment describing that model.
