# Research: sources/perfetto/src/trace_processor/importers/perf/features.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/features.cc`
Purpose: parses optional perf feature sections such as build IDs, event descriptions, simpleperf metadata, group descriptions, command line, and OS release. Important symbols: helpers `ParseString`, `ParseBuildId`, `ParseEventTypeInfo`, `ParseSimpleperfMetaInfoEntry`, and public parsers on `BuildId`, `SimpleperfMetaInfo`, `EventDescription`, `HeaderGroupDesc`, `ParseSimpleperfFile2`, `ParseCmdline`, and `ParseOsRelease`. Dependencies/integration: used by `PerfDataTokenizer::ParseFeature`; depends on `Reader`, `perf_event_header`, `base` string/status helpers, and feature type structs declared in `features.h`. Risks/study notes: simpleperf build-ID sizing is heuristic when the trace lacks `PERF_RECORD_MISC_EXT_RESERVED`, malformed feature payloads fail the whole feature parse, and `HEADER_GROUP_DESC` is parsed structurally but the visible caller does not act on it.
