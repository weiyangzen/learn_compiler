# Research: sources/llvm-project/third-party/benchmark/src/counter.h

## Purpose
Declares hidden internal helpers for processing `UserCounters`.

## Important APIs/Data Structures
Declares `internal::Finish`, `internal::Increment`, and `internal::SameNames` for `UserCounters` and `Counter` values.

## Control Flow
No flow is implemented here. The declared helpers are called after benchmark iterations and during console reporting.

## Dependencies
Depends on public `benchmark/benchmark.h` for counter types and iteration count.

## Integration Points
Included by `benchmark_runner.cc`, `counter.cc`, and `console_reporter.cc`. It keeps counter normalization out of the public API while sharing it across internals.

## Risks
Because these helpers are hidden, external reporter or runner extensions cannot rely on them directly. Any change to public `Counter::Flags` requires matching implementation changes in `counter.cc`.

## Test/Build Signals
Signals include internal linkage/compilation and tests that verify counter output in console, JSON, and CSV reporters.
