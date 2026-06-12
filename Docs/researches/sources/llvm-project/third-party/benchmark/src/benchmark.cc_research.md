# Research: sources/llvm-project/third-party/benchmark/src/benchmark.cc

## Purpose
Implements benchmark runtime initialization, command-line flag parsing, default reporter creation, benchmark selection/execution orchestration, `State` timing/skip methods, global context, and public utility APIs declared in `benchmark.h`.

## Important APIs/Data Structures
Defines many global flags via `BM_DEFINE_*`, `internal::global_context`, `State` methods, `RunSpecifiedBenchmarks` overloads, `CreateDefaultDisplayReporter`, `GetBenchmarkVersion`, `PrintDefaultHelp`, `Initialize`, `Shutdown`, `ReportUnrecognizedArguments`, and `SetDefaultTimeUnitFromFlag`.

## Control Flow
`Initialize` parses benchmark flags out of `argv`, updates log level, and sets default time unit/context. `RunSpecifiedBenchmarks` creates default reporters if needed, opens optional output files, calls `FindBenchmarksInternal`, lists matches or calls `internal::RunBenchmarks`. `RunBenchmarks` builds `BenchmarkRunner` objects, optionally randomizes repetition order, runs repetitions, computes per-family Big-O aggregates, and reports through display/file reporters.

## Dependencies
Depends on `benchmark_api_internal.h`, `benchmark_runner.h`, `check.h`, `colorprint.h`, `commandlineflags.h`, `complexity.h`, `counter.h`, `log.h`, `mutex.h`, `perf_counters.h`, regex/string/statistics/thread timer support, and platform time/resource headers.

## Integration Points
This file is the central integration point between public APIs, registration lookup, runners, reporters, complexity computation, perf counters, and command-line configuration. It uses `BenchmarkReporter` subclasses created by format flags and feeds them `RunResults`.

## Risks
Global flags and global context are process-wide and not designed for independent concurrent benchmark sessions. `CreateDefaultDisplayReporter` stores a released static pointer, so reporter lifetime is process-long. File reporter misuse exits the process. `State` timing calls require valid timers and managers; setup/teardown state objects in other files deliberately pass null internals and must avoid timing methods.

## Test/Build Signals
Signals include flag parsing tests, benchmark filtering/listing behavior, reporter format selection, output-file handling, skip/error propagation, custom context output, time-unit parsing, and execution of single-threaded and multi-threaded benchmarks.
