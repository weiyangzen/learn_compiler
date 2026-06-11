# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_builder.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_builder.cc`
- Purpose: parses raw HPROF records into intermediate classes/objects/roots/strings, then invokes `HeapGraphResolver` to finalize the graph.
- Important symbols/config: `RankRootType` implements proto-compatible root precedence; `kPrimitiveArrayTypes` maps normalized class names to `FieldType`; parsing covers UTF8 strings, class defs, heap-dump segments, root records, class dumps, instance dumps, object arrays, primitive arrays, and heap names.
- Dependencies/integration: driven by abstract `ByteIterator`; writes stats via `stats_tracker`; later hands ownership to `HeapGraphResolver`.
- Risks/study notes: heap-dump segment parsing is intentionally lenient and allows sub-records to overshoot segment boundaries, incrementing `hprof_segment_overshoot_counter`; primitive arrays require prior discovery of synthetic primitive-array class IDs, so ordering/content issues can surface as parsing errors.
