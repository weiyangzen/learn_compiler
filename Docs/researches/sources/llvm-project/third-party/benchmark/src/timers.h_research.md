# Research: sources/llvm-project/third-party/benchmark/src/timers.h

## Purpose
This header declares CPU-time functions and provides the monotonic wall-clock helper used by benchmark timing code.

## Important APIs/Data Structures
Exports include `ProcessCPUUsage`, `ChildrenCPUUsage`, `ThreadCPUUsage`, `ChronoClockNow`, and `LocalDateTimeString`. `ChooseSteadyClock`, `ChooseClockType`, and `std::chrono` typedefs choose the clock source.

## Control Flow
When `HAVE_STEADY_CLOCK` is defined, the helper chooses `high_resolution_clock` only if it is steady, otherwise `steady_clock`. Without that macro it uses `high_resolution_clock`. `ChronoClockNow()` converts the selected clock's epoch duration to seconds as `double`.

## Dependencies
The header depends on `<chrono>` and `<string>`. Implementations are in `timers.cc`.

## Integration Points
Thread timers, busy-spin tests, sysinfo frequency estimation, and reporter context all use this timing layer.

## Risks
Clock selection affects benchmark stability; using a non-steady high-resolution clock on platforms without `HAVE_STEADY_CLOCK` can make elapsed times sensitive to wall-clock adjustments.

## Test/Build Signals
`internal_threading_test.cc` and manual-time benchmark tests expose timing regressions. Platform build configurations determine which clock branch is compiled.
