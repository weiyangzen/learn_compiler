# Research: sources/llvm-project/third-party/benchmark/src/thread_timer.h

## Purpose
This header defines the per-thread timer used during benchmark execution to accumulate real time, CPU time, and manual iteration time.

## Important APIs/Data Structures
`ThreadTimer` has factories `Create()` and `CreateProcessCpuTime()`, lifecycle methods `StartTimer()` and `StopTimer()`, manual-time setter `SetIterationTime()`, and accessors for accumulated real, CPU, and manual time.

## Control Flow
Starting records `ChronoClockNow()` and either `ThreadCPUUsage()` or `ProcessCPUUsage()`. Stopping checks that the timer is running, accumulates elapsed real time and non-negative elapsed CPU time, and clears the running flag. Accessors check that the timer is stopped.

## Dependencies
It depends on `check.h` for invariant checks and `timers.h` for clock and CPU-time functions.

## Integration Points
The benchmark runner uses this object around user benchmark loops and pause/resume operations. Manual-time benchmarks call through `State::SetIterationTime`, which contributes to `manual_time_used_`.

## Risks
Calling accessors while running or stopping before starting triggers checks. CPU time can be clamped to zero when floating-point precision produces tiny negative deltas, masking very small timing artifacts.

## Test/Build Signals
`basic_test.cc`, `internal_threading_test.cc`, `benchmark_test.cc`, and `diagnostics_test.cc` exercise timer start/stop, pause/resume, real-time, manual-time, and process-CPU-time modes.
