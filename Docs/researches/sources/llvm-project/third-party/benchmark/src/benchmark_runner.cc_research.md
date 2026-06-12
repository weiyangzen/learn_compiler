# Research: sources/llvm-project/third-party/benchmark/src/benchmark_runner.cc

## Purpose
Implements adaptive benchmark execution for one concrete instance, including warmup, repetition handling, thread spawning, timing aggregation, memory-manager runs, perf-counter integration, and creation of reporter run records.

## Important APIs/Data Structures
Defines global `internal::memory_manager`, `ParseBenchMinTime`, `BenchmarkRunner` constructor, `DoNIterations`, `PredictNumItersNeeded`, `ShouldReportIterationResults`, `RunWarmUp`, `DoOneRepetition`, and `GetResults`. Internal helper `RunInThread` executes benchmark code and accumulates `ThreadManager::Result`; `CreateRunReport` converts results to `BenchmarkReporter::Run`.

## Control Flow
The runner parses min-time settings, chooses initial iterations, optionally runs warmup until significant, then repeatedly runs setup, `DoNIterations`, and teardown until explicit iterations or significance criteria are met. `DoNIterations` launches worker threads plus the main thread, waits for barriers/completion, normalizes per-thread time, and selects CPU/real/manual seconds. After all repetitions, `GetResults` computes aggregate statistics.

## Dependencies
Depends on `benchmark_runner.h`, public benchmark API, timers, `ThreadManager`, `ThreadTimer`, counters, statistics, perf counters, logging, checks, and string utilities.

## Integration Points
Created by `RunBenchmarks` in `benchmark.cc` for every `BenchmarkInstance`. It feeds non-aggregate and aggregate run records to console/JSON/CSV reporters and per-family reports to complexity computation.

## Risks
Adaptive iteration prediction can overrun up to `kMaxIterations` and uses timing heuristics sensitive to noisy systems. Threaded perf counters are process-wide enough to require warnings. Memory measurement reruns a reduced single-thread benchmark, which can perturb benchmarks with side effects. `BM_CHECK` enforces that user benchmarks do not return before iteration loops complete.

## Test/Build Signals
Signals include parsing `--benchmark_min_time` seconds and iteration forms, adaptive iteration growth, repetitions with reused iteration count, warmup discard behavior, multi-thread synchronization, memory manager metrics, skip/error reporting, and aggregate statistic generation.
