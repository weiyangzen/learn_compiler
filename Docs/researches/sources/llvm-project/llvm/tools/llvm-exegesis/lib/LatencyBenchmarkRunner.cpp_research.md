# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/LatencyBenchmarkRunner.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/LatencyBenchmarkRunner.cpp`
- Purpose: metric-specific runner for latency and inverse throughput.
- Important symbols:
  - Constructor enforces mode is `Latency` or `InverseThroughput`.
  - `runMeasurements()` repeats counter sampling, gathers validation counters, and aggregates via `Benchmark::ResultAggregationModeE`.
  - Helper functions `computeVariance`, `findMin`, `findMax`, `findMean`.
- Dependencies: `BenchmarkRunner`, target perf counter metadata via `LLVMState::getPfmCounters()`.
- Integration role: plugs into `BenchmarkRunner` by implementing only measurement collection/aggregation.
- Risks:
  - `MinVariance` is only sensible when each sample yields multiple values; code warns otherwise.
  - Validation counters are accumulated across repetitions, not normalized here.
- Study notes: cycle counter name comes from target-specific `PfmCountersInfo`, not hardcoded.
