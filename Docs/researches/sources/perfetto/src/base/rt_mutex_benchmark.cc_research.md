# Research: sources/perfetto/src/base/rt_mutex_benchmark.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/rt_mutex_benchmark.cc`
- Purpose: benchmark standard mutex vs available RT mutex implementations under no-contention and contention workloads.
- Important symbols: `BM_RtMutex_NoContention`, `BM_RtMutex_Contention`, helper `IsBenchmarkFunctionalOnly`.
- Dependencies: Google Benchmark, threads, random shuffle, `rt_mutex.h`.
- Integration role: performance characterization rather than correctness.
- Risks: contention benchmark accumulates `counter` across benchmark iterations, so reported `Iterations` is total work over all runs; workload includes string mutation/pointer chasing, not pure lock cost.
- Study notes: environment variable `BENCHMARK_FUNCTIONAL_TEST_ONLY` shortens contention duration to 1 ms for CI-style functional runs.
