# Research: sources/ninja/src/metrics.cc

## Purpose
Implements optional timing metrics and stopwatch utilities for Ninja debug output.

## Important APIs/Data Structures
- Global `Metrics* g_metrics` enables or disables metric recording.
- `ScopedMetric` records elapsed high-resolution timer ticks into a `Metric`.
- `Metrics::NewMetric` allocates metric records; `Metrics::Report` prints a summary.
- `Stopwatch` and `GetTimeMillis` provide elapsed-time utilities.

## Control Flow
Metric macros create static `Metric*` entries when `g_metrics` is set. `ScopedMetric` captures a start tick on construction and increments count/sum on destruction. Reports compute column width, convert accumulated ticks to microseconds, and print count, average, and total.

## Dependencies
Uses `<chrono>` steady clock, stdio, and `util.h`.

## Integration Points
`Parser::Load` records `.ninja parse` time. `ninja.cc -d stats` creates `g_metrics` and later dumps reports plus state hash-load data.

## Risks
`Metrics::Report` divides by `metric->count`, so zero-count metrics would be unsafe if ever registered but not sampled. Static metric pointers are initialized based on the first call after metrics enablement.

## Test/Build Signals
No direct unit test in this subset. Manual signal is `ninja -d stats` producing parse/build metrics without crashes or negative elapsed values.
