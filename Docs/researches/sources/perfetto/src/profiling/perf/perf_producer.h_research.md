# Research: sources/perfetto/src/profiling/perf/perf_producer.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/perf_producer.h`
Defines the producer’s public and internal state model. `PerfProducer` implements `Producer`, `ProcDescriptorDelegate`, and `Unwinder::Delegate`, reflecting its position between tracing service IPC, proc-fd acquisition, kernel event reading, unwinding, and serialization. Important nested types are `ProcessTrackingStatus`, `DataSourceState`, and `SampleSkipReason`; together they model per-data-source process scoping and shutdown semantics. Study note: comments here are valuable for threading and pipeline architecture, especially the three-stage design and the distinction between producer-thread process state and unwinder-thread state.
