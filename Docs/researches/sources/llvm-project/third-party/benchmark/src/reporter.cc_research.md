# Research: sources/llvm-project/third-party/benchmark/src/reporter.cc

## Purpose
This source implements shared `BenchmarkReporter` behavior: default output/error streams, context printing, context construction, benchmark-name synthesis, and adjusted per-iteration times.

## Important APIs/Data Structures
Key methods are `BenchmarkReporter::PrintBasicContext`, `BenchmarkReporter::Context::Context`, `BenchmarkReporter::Run::benchmark_name`, `GetAdjustedRealTime`, and `GetAdjustedCPUTime`. The code consumes `CPUInfo`, `SystemInfo`, `Run::run_name`, aggregate metadata, time units, and global custom context.

## Control Flow
Reporter construction binds output to `std::cout` and errors to `std::cerr`. `PrintBasicContext()` emits local time, executable name, CPU count/frequency, cache hierarchy, load averages, custom context key/value pairs, CPU scaling warnings, and debug-build warnings. `Run::benchmark_name()` appends aggregate suffixes for aggregate runs; adjusted-time helpers scale accumulated seconds by time unit and divide by iterations when present.

## Dependencies
The implementation depends on `benchmark/benchmark.h`, internal checks, `string_util.h` for formatted load averages, and `timers.h` for `LocalDateTimeString()`.

## Integration Points
Console, JSON, and CSV reporters share the `Run` timing helpers and context object. Global context added through benchmark APIs is printed here.

## Risks
Context output is intentionally platform-sensitive; QuRT disables date/time printing to avoid crashes. CPU frequency, cache, load, and scaling metadata depend on `sysinfo.cc` and may be unavailable or noisy.

## Test/Build Signals
Reporter output is exercised by output-driven tests through `output_test_helper.cc`, including memory, repetitions, complexity, aggregate-only, and perf-counter output checks.
