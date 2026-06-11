# Research: sources/perfetto/src/trace_processor/importers/perf/reader_unittest.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/reader_unittest.cc`
Purpose: tests basic `Reader` operations. Important symbols: coverage for `Read`, `ReadOptional`, `ReadVector`, and typed `Skip`. Dependencies/integration: verifies the core blob-reading utility used throughout the perf importer. Risks/study notes: visible tests do not cover string parsing, blob slicing, `ReadPerfEventAttr`, or failure-path behavior.
