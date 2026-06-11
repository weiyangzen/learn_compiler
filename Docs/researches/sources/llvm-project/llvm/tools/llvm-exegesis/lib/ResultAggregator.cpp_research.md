# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/ResultAggregator.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ResultAggregator.cpp`
- Purpose: aggregates results across repeated full benchmark runs.
- Important symbols:
  - `DefaultResultAggregator` leaves measurements unchanged and just appends snippets.
  - `MinimumResultAggregator` takes per-field minima.
  - `MiddleHalfResultAggregator` turns measurements into pairwise differences and renormalizes by instruction/snippet count.
  - `ResultAggregator::CreateAggregator()` maps `Benchmark::RepetitionModeE` to implementation.
- Dependencies: `BenchmarkResult`.
- Integration role: post-processing stage above single benchmark execution.
- Risks:
  - `MiddleHalfResultAggregator` assumes a specific benchmark layout where subtraction between paired runs is meaningful.
  - `DefaultResultAggregator::AggregateMeasurement()` is intentionally empty, so only snippet bytes are combined.
