# Research: sources/perfetto/src/trace_processor/importers/perf/features.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/features.h`
Purpose: declares perf feature IDs and their parsed representations. Important symbols: `feature::Id` enum, `BuildId`, `HeaderGroupDesc`, `EventDescription`, `SimpleperfMetaInfo` with hashed `(type, config)` keys, and parsing helpers for command line / OS release / simpleperf file2. Dependencies/integration: this is the schema layer consumed by `PerfDataTokenizer` and `PerfInvocation`. Risks/study notes: feature IDs include both kernel perf and simpleperf-specific extensions, so callers must be explicit about which semantics they expect.
