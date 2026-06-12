# Research: sources/llvm-project/third-party/benchmark/src/counter.cc

## Purpose
Implements internal accumulation and final normalization of user-defined benchmark counters.

## Important APIs/Data Structures
Implements `internal::Finish(Counter const&, ...)`, `internal::Finish(UserCounters*, ...)`, `internal::Increment`, and `internal::SameNames`.

## Control Flow
`Increment` merges per-thread counter maps by adding matching values and inserting missing counters. `Finish` applies counter flags in order: rate division by time, average by threads, iteration-invariant multiplication, average by iterations, and final inversion. `SameNames` compares counter key sets.

## Dependencies
Depends on `counter.h` and public `Counter`/`UserCounters` types from `benchmark.h`.

## Integration Points
`benchmark_runner.cc` accumulates thread counters and finalizes them before creating reports. `console_reporter.cc` uses `SameNames` to decide whether a tabular header can be reused.

## Risks
Counter semantics depend on flag ordering, especially `kInvert` being last. Division by zero is possible if time or iterations are zero in malformed/skipped paths, though skipped reports avoid finalization. Different threads producing different counter names can lead to sparse maps and changing reporter headers.

## Test/Build Signals
Signals include correct rates, per-thread averages, per-iteration averages, inverted counters, cross-thread accumulation, and tabular header behavior when counter names change.
