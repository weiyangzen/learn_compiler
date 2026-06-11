# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/sorted_timestamps.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/sorted_timestamps.h`
- Purpose: typed wrapper for ascending timestamps used by interval-creation intrinsics.
- Important symbols: `SortedTimestamps::kName = "SORTED_TIMESTAMPS"` and `timestamps`.
- Dependencies: STL only.
- Integration role: explicit intermediate type bridging an aggregate collection step and a scalar interval-construction step.
- Risks/study notes: ordering is a contract only in comments; the type itself does not enforce sortedness.
