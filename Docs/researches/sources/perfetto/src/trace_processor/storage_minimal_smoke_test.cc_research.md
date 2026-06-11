# Research: sources/perfetto/src/trace_processor/storage_minimal_smoke_test.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/storage_minimal_smoke_test.cc`
- Purpose: end-to-end smoke tests for `TraceProcessorStorage` parsing and JSON export.
- Important symbols: `JsonStringOutputWriter`, `StorageMinimalSmokeTest`, and tests `GraphicEventsIgnored`, `SystraceReturnsError`, and `TrackEventsImported`.
- Dependencies: file utilities, JSON export/parsing helpers, `TraceProcessorStorage::CreateInstance`, and test data files under `test/data`.
- Integration role: validates that a minimally configured storage-backed trace processor can parse real inputs, reject unsupported systrace HTML, and export JSON with expected event counts.
- Risks: assertions are intentionally coarse-grained, so they catch broad regressions but not schema/details drift. Test behavior depends on external fixture files not shown here.
- Study notes: useful for understanding high-level integration boundaries: parse bytes, call `NotifyEndOfFile`, then export/query results.
