# Research: sources/perfetto/src/trace_processor/importers/common/track_compressor_unittest.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/track_compressor_unittest.cc`
Purpose: behavioral tests for `TrackCompressor` interning semantics across begin/end, scoped slices, nesting, and cookie separation. Important fixtures build a minimal `TraceProcessorContext` with storage, trackers, and `TrackCompressor`; `kNestable` vs `kUnnestable` blueprints encode the main policy difference.
Integration: exercises `TrackTracker`-backed track creation through `TrackCompressor` and validates resulting `track_table` rows. Risks/study notes: good coverage for reuse rules and interleaving, but no assertions about bad dimension types, multiple processes with scoped overlap, or direct storage side effects beyond `upid`/name.
