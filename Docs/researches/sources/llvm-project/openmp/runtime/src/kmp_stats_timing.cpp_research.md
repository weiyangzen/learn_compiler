# Research: sources/llvm-project/openmp/runtime/src/kmp_stats_timing.cpp

## Purpose

`kmp_stats_timing.cpp` implements clock-frequency conversion and SI-style formatting for the statistics subsystem. It supplies `tsc_tick_count::tick_time()` when configured and a shared `formatSI` helper used by statistics reports to print sample counts, ticks, seconds, hertz, and unitless values in compact engineering notation.

## Important APIs and Data Structures

- `tsc_tick_count::tick_time()` is conditionally compiled under `KMP_HAVE_TICK_TIME`. On MIC it assumes a 1 GHz clock period; on x86/x86_64 it parses CPUID brand-string frequency text.
- `formatSI(double interval, int width, char unit)` formats numeric values using metric prefixes and a fixed two-decimal representation.
- The local `useSI` flag selects engineering-prefix formatting; it is currently a file-static boolean initialized to true.
- The `ranges[]` table inside `formatSI` maps scale factors to prefixes from very small (`y`, `z`, `a`, `f`, `p`, `n`, `u`, `m`) through large (`k`, `M`, `G`, `T`, `P`, `E`, `Z`, `Y`).

## Control Flow

For `tick_time()` on x86/x86_64, the function caches its result in a static `double`. On first use it queries CPUID leaf `0x80000000`, reads extended brand-string leaves, trims leading spaces, inspects the frequency suffix near the end of the brand string, chooses a multiplier for `M`, `G`, or `T`, isolates the numeric frequency token, converts it with `strtod`, and stores the reciprocal period. Error cases print to `cout` and terminate with `exit(-1)`.

`formatSI` starts a string stream, handles zero specially, normalizes negative values by formatting the absolute value and reapplying the sign, then scans the prefix table until `interval * scale < 1`. It multiplies into the selected engineering range, writes a right-aligned fixed two-decimal number, the prefix, and the unit. If no range matches or SI formatting is disabled, it prints the raw fixed value with the supplied unit.

## Dependencies

The file includes standard process and stream headers plus `kmp.h` and `kmp_stats_timing.h`. The x86 path depends on `__kmp_x86_cpuid`, `kmp_cpuid_t`, `KMP_STRLEN`, and architecture macros. Formatting depends on C++ iostream manipulators. The implementation uses `strtod`, `memset`, `cout`, and `exit`.

## Integration Points

`formatSI` is used by `kmp_stats.cpp` report generation for timer, counter, histogram, CPU frequency, and table columns. `formatSeconds` and `formatTicks` inline wrappers in the header depend on this implementation. `tick_time()` integrates with `tsc_interval_t::seconds()` when the runtime is built with tick-to-second conversion support.

## Risks

- CPUID brand-string frequency parsing is brittle: unusual CPU brand strings, missing suffixes, turbo/base frequency wording, or localized/unexpected formatting can cause incorrect periods or process termination.
- The MIC path hard-codes a 1 GHz assumption.
- `formatSI` uses `u` instead of the micro sign, which is ASCII-friendly but may not match external formatting expectations.
- The static `useSI` is not externally configurable in this file; any future control path must account for thread safety and reporting consistency.
- `tick_time()` has a non-atomic static cache. Concurrent first calls would be benign in typical C++ initialization models only if the platform guarantees safe local-static initialization for this style.

## Test and Build Signals

Build signals should cover configurations with and without `KMP_HAVE_TICK_TIME`, MIC, x86/x86_64, and builds using either `__builtin_readcyclecounter` or `__rdtsc` from the header. Runtime signals should check formatting for zero, negative values, very small values, very large values, unitless counts, tick units, and CPU brand strings with MHz/GHz/THz suffixes. This research pass inspected the listed source file only; no build or test command was run.
