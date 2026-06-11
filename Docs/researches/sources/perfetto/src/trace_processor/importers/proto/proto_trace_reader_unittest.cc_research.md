# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_reader_unittest.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_reader_unittest.cc`
This fixture builds a fairly complete `TraceProcessorContext` by hand and validates `ProtoTraceReader` behaviors around remote clock sync and deferred sequence-scoped clock resolution. The tests cover valid/incomplete `remote_clock_sync`, direct `CalculateClockOffsetsForTesting` math across single and multiple rounds, the 30-second round delimiter, and EOF retry of packets whose sequence-local clock snapshot arrives later. Good study value: these tests document intended semantics for remote-machine contexts and the “defer until `OnPushDataToSorter`” clock path better than comments do.
