# Research: sources/ninja/src/metrics.h

## Purpose
Declares Ninja's lightweight timing metrics interface and stopwatch helpers.

## Important APIs/Data Structures
- `Metric` stores name, count, and accumulated platform timer ticks.
- `ScopedMetric` provides RAII timing.
- `Metrics` owns metric records and reports them.
- `METRIC_RECORD` and `METRIC_RECORD_IF` macros instrument scopes.
- `Stopwatch` and `GetTimeMillis` expose elapsed time for broader runtime code.

## Control Flow
The macros create a static metric pointer per instrumentation site and a scoped recorder for the current call. If `g_metrics` is null or a condition is false, the recorder is inert.

## Dependencies
Includes `<string>`, `<vector>`, and `util.h` for integer types.

## Integration Points
Used by parser loading, perftests, and `ninja.cc` debug stats. The global `g_metrics` is switched on by command-line debug flags.

## Risks
The macro static pointer means enabling metrics after an instrumentation site has already run can leave that site disabled. The API is not thread-safe.

## Test/Build Signals
Compile coverage plus manual `-d stats` execution are the primary signals.
