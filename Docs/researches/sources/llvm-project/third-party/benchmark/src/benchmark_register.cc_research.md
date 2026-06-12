# Research: sources/llvm-project/third-party/benchmark/src/benchmark_register.cc

## Purpose
Implements benchmark family registration, expansion into concrete instances, benchmark configuration methods, and argument range helpers.

## Important APIs/Data Structures
Defines `internal::BenchmarkFamilies`, `RegisterBenchmarkInternal`, `FindBenchmarksInternal`, all `Benchmark` fluent configuration methods, `FunctionBenchmark::Run`, `ClearRegisteredBenchmarks`, `CreateRange`, and `CreateDenseRange`.

## Control Flow
Static registration passes heap-allocated `Benchmark` objects to the `BenchmarkFamilies` singleton. Discovery compiles the filter regex, expands default args and thread counts, skips `DISABLED_` names, constructs `BenchmarkInstance` objects, and warns on very large families. Fluent methods mutate family configuration before discovery, including args, ranges, setup/teardown, timing, repetitions, complexity, statistics, and threads.

## Dependencies
Depends on `benchmark_register.h` for range generation, public `benchmark.h`, `benchmark_api_internal.h`, checks, flags, complexity/statistics, regex, timers/CPU info, mutexes, and string utilities.

## Integration Points
This file connects public registration macros to the execution pipeline in `benchmark.cc` and `benchmark_runner.cc`. It also supplies range helpers used by both public APIs and tests.

## Risks
The registry is a process-wide singleton protected by a mutex but still depends on static initialization behavior. Instance objects reference argument vectors owned by families. Range generation and cartesian-product expansion can produce huge numbers of runs. Configuration checks are disabled under `NDEBUG` through `BM_CHECK`, reducing validation in release builds.

## Test/Build Signals
Signals include registering function/lambda/fixture benchmarks, filtering positive and negative regexes, disabled-name suppression, argument/range/thread expansion, setup/teardown callbacks, and error cases for invalid configuration.
