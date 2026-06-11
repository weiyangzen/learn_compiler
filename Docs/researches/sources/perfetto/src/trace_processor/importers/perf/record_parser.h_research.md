# Research: sources/perfetto/src/trace_processor/importers/perf/record_parser.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/record_parser.h`
- Purpose: declares `RecordParser` as a `TraceSorter::Sink<Record, RecordParser>`, defining the perf importer’s sorted-record parsing surface.
- Key API: public `Parse(int64_t, Record)` entrypoint; private helpers for individual record kinds, callchain interning, counter updates, UPID lookup, and dummy mapping allocation.
- State/dependencies: stores raw pointers to `TraceProcessorContext`, `PerfTracker`, `MappingTracker`, plus a `FlatHashMap<UniquePid, DummyMemoryMapping*>` cache.
- Study notes: header makes separation clear between decoding (`Sample::Parse`, mmap parsers) and storage-side normalization (`InternSample`, `InternCallchain`).
