# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Clustering.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Clustering.cpp`
- Purpose: clusters benchmark measurements, either by data similarity (`DBSCAN`) or by resolved sched class (`Naive`).
- Important symbols:
  - `rangeQuery()` and `clusterizeDbScan()` implement a simple DBSCAN.
  - `validateAndSetup()` rejects inconsistent measurement dimensionality/keys and separates errored benchmarks.
  - `clusterizeNaive()` groups by opcode + resolved sched class from `ResolvedSchedClass`.
  - `stabilize()` forces all benchmarks sharing opcode+config into a new unstable cluster if DBSCAN split them across clusters.
  - `SchedClassClusterCentroid` accumulates `PerInstructionStats` and validates measurement shapes by benchmark mode.
- Dependencies: `BenchmarkResult`, `SchedClassResolution`, LLVM containers/algorithms.
- Integration role: feeds analysis workflows that compare measured clusters against scheduling-model expectations.
- Risks:
  - DBSCAN is intentionally inefficient O(N^2)-ish and suited only to the documented small problem size.
  - Error points are treated specially and can silently bypass neighborhood checks.
  - Naive clustering assumes sched class resolution is meaningful for the target.
- Study notes: stabilization is important; raw DBSCAN clusters are post-processed to restore opcode/config coherence.
