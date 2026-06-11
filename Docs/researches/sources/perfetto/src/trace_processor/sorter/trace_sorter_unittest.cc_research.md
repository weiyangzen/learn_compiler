# Research: sources/perfetto/src/trace_processor/sorter/trace_sorter_unittest.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sorter/trace_sorter_unittest.cc`
Purpose: tests sorter correctness across event types, ordering, incremental extraction, out-of-order handling, random multi-queue behavior, and sorting-mode transitions.

Important symbols/configuration: `MockSink<T>` adapts typed sink callbacks to gMock. Tests cover full sort, incremental extraction after flush/read-buffer cadence, stats increments for out-of-order pushes, randomized multi-CPU ordering, and legal/illegal `SetSortingMode` transitions.

Dependencies/integration: constructs a realistic `TraceProcessorContext` with storage, stats, machine tracker, and packet sequence state.

Risks/study notes: tests encode important behavioral contracts: incremental extraction starts only after two flushes, out-of-order events after extraction are dropped not reordered, and sorting mode cannot loosen or change after extraction.
