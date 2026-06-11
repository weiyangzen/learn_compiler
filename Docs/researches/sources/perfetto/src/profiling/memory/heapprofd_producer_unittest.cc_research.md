# Research: sources/perfetto/src/profiling/memory/heapprofd_producer_unittest.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd_producer_unittest.cc`
- Purpose: unit-tests histogram bucketing, data-source registration, and `HeapprofdConfigToClientConfiguration`.
- Important cases: config translation covers default heap insertion, per-heap intervals, overflowed heap names, zero-interval rejection, adaptive sampling settings, `all_heaps`, and excluded heaps encoded with interval `0`.
- Dependencies: `MockProducerEndpoint`, `DataSourceDescriptor`, `ClientConfiguration`, `HeapprofdConfig`, GoogleTest/Mock.
- Integration role: acts as a focused spec for how config protobuf fields become wire-facing client configuration.
- Risks surfaced: too-long heap names are skipped, not fatal; too many heaps are truncated in implementation; zero sampling interval is rejected.
- Study notes: `exclude_heaps` is represented by appending explicit heap entries with interval `0`, relying on downstream lookup semantics to mean “disabled”.
