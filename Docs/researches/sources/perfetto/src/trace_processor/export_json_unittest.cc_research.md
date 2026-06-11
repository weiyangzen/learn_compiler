# Research: sources/perfetto/src/trace_processor/export_json_unittest.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/export_json_unittest.cc`
- Purpose: broad end-to-end coverage for JSON export behavior from constructed in-memory storage state.
- Important symbols/tests: fixture `ExportJsonTest`, helper `StringOutputWriter`, `ToJson`, `ToJsonValue`, and many scenario tests covering slices, metadata, stats, arg shaping, flows, legacy raw events, async events, filtering, and memory snapshots.
- Dependencies: extensive tracker setup (`ProcessTracker`, `TrackTracker`, `StatsTracker`, `MetadataTracker`, etc.), temp files, JSON DOM parsing, and many importer/common helpers.
- Integration role: serves as executable spec for exporter output shape and legacy compatibility expectations.
- Risks: tests are long and mostly snapshot-by-field; they verify many branches but can still miss ordering/format interactions outside enumerated scenarios. They also hardcode specific legacy phase/id behavior, making refactors risky.
- Study notes: especially valuable tests are `StorageWithStatsFromGzipWrappedProto`, `StorageWithStatsFromMultipleNonContainerTracesFails`, `DuplicatePidAndTid`, `AsyncEvents`, `LegacyAsyncEvents`, and the memory snapshot cases; these reveal non-obvious exporter policies.
