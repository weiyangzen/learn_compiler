# Research: sources/perfetto/src/trace_processor/importers/proto/heap_graph_tracker.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/heap_graph_tracker.h`
- Purpose: declares the heap graph ingestion state machine and the public query/build helpers used by trace processing.
- Key symbols: `NormalizedType`, `PathFromRoot`, `HeapGraphTracker::SourceObject`, `SourceRoot`, `SequenceState`, lookup helpers like `RowsForType`, `RowsForField`, `BuildFlamegraph`.
- Dependencies/integration: tightly coupled to `TraceStorage` profiler tables, `TraceProcessorContext`, and heap graph proto enums; stores per-sequence incremental state keyed by trace sequence id.
- Risks/study notes: `SequenceState` mixes `std::map` and `base::FlatHashMap` for perf/history reasons; comments explicitly warn some maps are deferred/perf-sensitive; `PopulateNativeSize` is documented non-idempotent.
