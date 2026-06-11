# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Clustering.h

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Clustering.h`
- Purpose: public clustering data model and factory.
- Important symbols:
  - `BenchmarkClustering::create()` chooses `Dbscan` vs `Naive`.
  - `ClusterId` bit-packs valid/noise/error/undef states plus “unstable” status.
  - `Cluster` stores point indices only; the original `Benchmark` data stays external in `Points_`.
  - `isNeighbour()` computes squared Euclidean distance over `PerInstructionValue`.
  - `SchedClassClusterCentroid` exposes aggregate stats and validation.
- Dependencies: `BenchmarkResult`, LLVM error support.
- Integration role: analysis clients use this as the canonical clustering representation.
- Risks: `Cluster::PointIndices` is `std::vector<int>` while many internal APIs use `size_t`; large-index mismatch is theoretically possible.
