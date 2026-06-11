# Research: sources/perfetto/src/trace_processor/util/galloping_search.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/galloping_search.h`
Purpose: header-only batched lower-bound search optimized for sorted query keys against sorted `int64_t` data. Important symbols are `GallopingSearch`, `BatchedLowerBound`, `GallopForward`, `LowerBound`, and `kLinearScanThreshold`; the algorithm reuses prior result positions and mixes exponential probing with binary/linear search. Integration role: a micro-optimized search primitive for trace processor workloads with locality across query batches. Risks/study notes: correctness requires keys sorted ascending, this is only documented not enforced; constructor stores raw pointer/size, so caller must maintain backing array lifetime.
