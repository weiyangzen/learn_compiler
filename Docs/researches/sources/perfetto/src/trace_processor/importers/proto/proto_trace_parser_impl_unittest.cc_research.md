# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl_unittest.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl_unittest.cc`
- Purpose: broad integration-style test suite for proto parsing, dispatch, timestamps, track events, profiling, Chrome metadata/raw events, UUID/config import, package lists, and perf counters.
- Key symbols: `ProtoTraceParserTest` fixture builds a near-real `TraceProcessorContext` and `ProtoTraceReader`; mocks `EventTracker`, `ProcessTracker`, and `FtraceSchedEventTracker`; helper `Tokenize()` drives parse, sort flush, and `OnEventsFullyExtracted`.
- Dependencies/integration: exercises the whole importer stack including additional modules, sorter ordering, clock synchronization, storage tables, args lookup, and profiling flows; many tests verify storage rows, arg contents, and mocked side effects.
- Risks/study notes: this is the best map of intended behavior and edge cases visible here: incremental-state invalidation, delayed clock snapshots, raw-table fallback for unsupported legacy track-event phases, streaming profile timestamp translation, and multi-counter perf samples.
