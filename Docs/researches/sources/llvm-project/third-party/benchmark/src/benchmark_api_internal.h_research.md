# Research: sources/llvm-project/third-party/benchmark/src/benchmark_api_internal.h

## Purpose
Declares internal APIs shared between registration, execution, and reporting code, primarily `BenchmarkInstance` and benchmark discovery helpers.

## Important APIs/Data Structures
Declares `BenchmarkInstance`, `FindBenchmarksInternal`, `IsZero`, and `GetOutputOptions`. `BenchmarkInstance` exposes read-only configuration accessors and methods `Setup`, `Teardown`, and `Run`.

## Control Flow
This header declares the data path from a registered `Benchmark` family to a runnable concrete instance. Discovery fills a vector of `BenchmarkInstance`; runner code reads accessors, runs setup, executes `Run`, and then teardown.

## Dependencies
Depends on `benchmark/benchmark.h` for public types and `commandlineflags.h` for flag declarations. Forward-declared timer, manager, and perf-counter types are passed into `Run`.

## Integration Points
Included by `benchmark.cc`, `benchmark_api_internal.cc`, `benchmark_register.cc`, and `benchmark_runner.h`. It is the narrow internal contract between registry expansion and execution.

## Risks
Because it exposes references and pointers into registered benchmark objects, object lifetime is critical. Adding fields to `Benchmark` generally requires updating `BenchmarkInstance` construction and accessors to keep behavior consistent.

## Test/Build Signals
Signals include successful internal compilation, benchmark filtering producing correct instance vectors, and runner behavior matching per-benchmark options such as repetitions, time mode, complexity, and thread count.
