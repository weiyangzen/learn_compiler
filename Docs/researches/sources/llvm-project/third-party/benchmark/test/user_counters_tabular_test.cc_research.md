# Research: sources/llvm-project/third-party/benchmark/test/user_counters_tabular_test.cc

## Purpose
This file validates tabular console, JSON, and CSV output for user counters. It focuses on stable counter column selection, ordering, missing-column behavior, repeated runs, aggregates, and threaded benchmarks.

## Important APIs/data structures
Benchmarks populate `state.counters` with `benchmark::Counter` values using flags such as `kAvgThreads` and `kAvgThreadsRate`. The test harness uses `ADD_CASES`, `CHECK_BENCHMARK_RESULTS`, `Results`, and counter-check macros from `output_test.h`.

## Control flow
The file first declares large console and CSV header expectations for several tabular sections. It registers `BM_Counters_Tabular` with two thread counts and two repetitions, then validates iteration and aggregate JSON/CSV rows. Additional benchmarks test rate counters and three partial counter sets to verify how tabular columns appear and are left blank.

## Dependencies
It depends on `benchmark/benchmark.h` and `output_test.h`. Numeric validation depends on `Results::DurationCPUTime`, per-thread counters, and output harness regex substitutions such as `%console_report`, `%hrfloat`, and `%csv_report`.

## Integration points
This test exercises the reporter tabular-counters mode, including how counters are promoted into dedicated columns across a benchmark family. It also links output text validation with direct result-object validation through `CHECK_BENCHMARK_RESULTS`.

## Risks
The console expectations are long and sensitive to column names, capitalization, ordering, whitespace, and aggregate order. The file notes that vertical alignment is not fully checked. Reporter changes that are semantically harmless can still require careful golden-pattern updates.

## Test/build signals
Passing means tabular user-counter output remains stable across repetitions, thread counts, rate counters, and partially populated counter sets. Failures often indicate counter ordering, missing-column, or aggregate formatting regressions.
