# Research: sources/perfetto/src/trace_processor/importers/perf/aux_stream_manager_unittest.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/aux_stream_manager_unittest.cc`
Purpose: tests AUX/AUXTRACE reconstruction and loss-accounting behavior. Important symbols: minimal `TraceProcessorContext` builder, helper constructors for `AuxtraceInfoRecord`, `AuxRecord`, `AuxtraceRecord`, and tests for missing info, duplicate info, overlap rejection, hole accounting, multi-stream behavior, and finalize semantics. Dependencies/integration: exercises `AuxStreamManager` using the default `PerfTracker` fallback tokenizer, so ignored bytes show up via stats. Risks/study notes: coverage is strong for offset arithmetic and stats behavior, but it does not validate any real AUX decoder implementation.
