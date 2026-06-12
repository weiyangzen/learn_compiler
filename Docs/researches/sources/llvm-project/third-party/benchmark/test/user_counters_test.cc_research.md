# Research: sources/llvm-project/third-party/benchmark/test/user_counters_test.cc

## Purpose
This file is the main user-counter regression suite for Google Benchmark reporters and result values. It covers simple counters, bytes/items per second, rate counters, inverted counters, thread aggregation, iteration invariance, and average-per-iteration behavior.

## Important APIs/data structures
The suite uses `state.counters`, `benchmark::Counter`, and counter flags including `kIsRate`, `kInvert`, `kAvgThreads`, `kAvgThreadsRate`, `kIsIterationInvariant`, `kIsIterationInvariantRate`, `kAvgIterations`, and `kAvgIterationsRate`. It uses `SetBytesProcessed`, `SetItemsProcessed`, `CHECK_BENCHMARK_RESULTS`, `Results`, and macros for checking counter and result values.

## Control flow
Each benchmark registers console, JSON, and CSV output expectations, then a validation function checks computed values from the harness `Results` object. `main` delegates to `RunOutputTests`, which runs all registered benchmarks and validates output/result expectations.

## Dependencies
It depends on `benchmark/benchmark.h` and `output_test.h`. Some benchmarks intentionally perform work with `DoNotOptimize` to ensure non-zero CPU time for rate calculations.

## Integration points
The file ties the public counter API to reporter serialization and internal counter normalization. It is a key integration test for how counters combine with timing duration, iterations, threads, and derived bytes/items throughput fields.

## Risks
Rate-related checks depend on measured CPU duration and use tolerances, so they can be sensitive to very small or unstable timing values. Output expectations are strict about sorted counter names and serialized field order. The static `num_calls1` counter makes one test sensitive to how many times that benchmark executes.

## Test/build signals
Passing confirms that user counters are computed, scaled, serialized, and reported consistently. Failures distinguish between formatted-output drift and numeric counter-processing regressions through separate output and `CHECK_BENCHMARK_RESULTS` checks.
