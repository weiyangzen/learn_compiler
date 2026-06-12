# Research: sources/llvm-project/third-party/benchmark/src/benchmark_runner.h

## Purpose
Declares the internal runner responsible for executing one `BenchmarkInstance` through all repetitions and producing reportable results.

## Important APIs/Data Structures
Declares `RunResults`, `BenchTimeType`, `ParseBenchMinTime`, `BenchmarkRunner`, and external `MemoryManager* memory_manager`. `BenchmarkRunner` stores benchmark references, min-time/warmup state, repeat counts, thread pool, memory results, current iteration count, perf-counter measurement pointer, and nested `IterationResults`.

## Control Flow
The header exposes the runner lifecycle: construct from a benchmark instance, call `DoOneRepetition` until `HasRepeatsRemaining` is false, then move results out with `GetResults`. Private methods model iteration execution, prediction, warmup, and reporting decisions.

## Dependencies
Depends on `benchmark_api_internal.h`, `internal_macros.h`, `perf_counters.h`, `thread_manager.h`, `<thread>`, and `<vector>`. It declares benchmark flags used by implementation.

## Integration Points
Consumed by `benchmark.cc` when orchestrating all benchmark instances. It bridges internal benchmark configuration with `BenchmarkReporter` output and `PerfCountersMeasurement`.

## Risks
The class stores references/pointers to external benchmark instances, perf-counter state, and per-family report vectors; caller must guarantee lifetimes. Moving `RunResults` out makes the runner single-use after completion. Thread pool size derives from benchmark thread count and assumes positive validated values.

## Test/Build Signals
Signals include successful compilation with threading support, correct runner lifecycle in repeated benchmarks, and tests around explicit iteration counts, warmup, aggregation-only flags, and perf-counter setup failure.
