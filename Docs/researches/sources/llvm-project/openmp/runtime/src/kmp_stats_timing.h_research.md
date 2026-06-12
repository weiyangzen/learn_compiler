# Research: sources/llvm-project/openmp/runtime/src/kmp_stats_timing.h

## Purpose

`kmp_stats_timing.h` declares the low-level timestamp wrapper used by the runtime statistics subsystem. It abstracts reading a high-resolution cycle counter, representing intervals, subtracting timestamps, optionally converting ticks to seconds, and formatting tick/second values through shared helpers.

## Important APIs and Data Structures

- `tsc_tick_count` stores a single `int64_t my_count` timestamp.
- `tsc_tick_count::tsc_interval_t` stores an `int64_t value` duration and exposes `ticks()`, `getValue()`, assignment from integer, and optional `seconds()`.
- `tsc_tick_count()` reads the current hardware cycle counter using `__builtin_readcyclecounter()` or `__rdtsc()`.
- `tsc_tick_count(int64_t value)` constructs explicit timestamps, used by timer reset and zero checks.
- `now()`, `later()`, and `earlier()` provide timestamp acquisition and comparison.
- Operators subtract timestamps into intervals, subtract intervals, and add intervals in place.
- `formatSI`, `formatSeconds`, and `formatTicks` are formatting helpers for reports.

## Control Flow

Constructing a default `tsc_tick_count` immediately samples the hardware counter selected by compile-time feature macros. Timer code stores these objects at start, pause, resume, and stop points. Subtracting two timestamps returns a `tsc_interval_t`, and subtracting pause time from total elapsed time yields the measured interval sent to statistics aggregation. If `KMP_HAVE_TICK_TIME` is enabled, interval seconds are computed by multiplying raw ticks by `tsc_tick_count::tick_time()`.

The header intentionally fails compilation with `#error Must have high resolution timer defined` when neither supported counter primitive is available.

## Dependencies

The header includes `kmp_os.h`, standard integer/string/limits headers, and optionally `<x86intrin.h>`. It depends on compile-time macros such as `KMP_HAVE_X86INTRIN_H`, `KMP_HAVE___BUILTIN_READCYCLECOUNTER`, `KMP_HAVE___RDTSC`, and `KMP_HAVE_TICK_TIME`. The `formatSI` implementation is supplied by `kmp_stats_timing.cpp`.

## Integration Points

`kmp_stats.h` uses `tsc_tick_count` in `explicitTimer`, partitioned timers, event timestamps, and the global `__kmp_stats_start_time`. `kmp_stats.cpp` consumes intervals via `ticks()` for sample aggregation and event offsets via `getValue()`. Other code can use the inline `formatSeconds` and `formatTicks` wrappers without depending on the full statistics output module.

## Risks

- Raw cycle counters may not be invariant, synchronized across cores, or stable across power-management states on all targets.
- The timestamp type is signed 64-bit; long-running processes and counter wrap behavior depend on hardware characteristics.
- The constructor has side effects by reading the counter, so accidental default construction in hot or initialization paths can affect measurements.
- `tsc_interval_t::seconds()` depends on `tick_time()`, whose reliability is platform-specific.
- Unsupported platforms fail at compile time rather than falling back to a lower-resolution clock.

## Test and Build Signals

Build signals should cover each supported counter path and a negative configuration that correctly fails when no high-resolution timer macro exists. Runtime signals should verify monotonic interval behavior, pause/resume arithmetic, formatting wrappers, and optional seconds conversion. Cross-core and oversubscribed runs are useful because timestamp consistency matters for event timelines. This research pass inspected the listed source file only; no build or test command was run.
