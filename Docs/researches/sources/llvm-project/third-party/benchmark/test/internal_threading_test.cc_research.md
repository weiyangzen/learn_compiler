# Research: sources/llvm-project/third-party/benchmark/test/internal_threading_test.cc

## Purpose
This output test validates timing behavior when work happens on the benchmark thread, a worker thread, or both, across real time, manual time, thread CPU time, and process CPU time.

## Important APIs/Data Structures
It defines `MyBusySpinwait`, `BM_MainThread`, `BM_WorkerThread`, and `BM_MainThreadAndWorkerThread`. Each benchmark emits an `invtime` rate counter and uses `SetIterationTime`.

## Control Flow
Each registered benchmark runs one iteration with one or two benchmark threads and combinations of `UseRealTime`, `UseManualTime`, and `MeasureProcessCPUTime`. `RunOutputTests` validates expected reporter output patterns supplied by the included output-test framework.

## Dependencies
The file depends on `timers.h`, benchmark APIs, output-test helpers, chrono, and std::thread.

## Integration Points
It exercises `ThreadTimer`, CPU-time source selection, manual timing, counters, and multi-threaded aggregation.

## Risks
Busy-spin duration and process CPU accounting are platform-sensitive. Worker-thread CPU time should differ from benchmark-thread CPU time, so unsupported timing backends can affect expectations.

## Test/Build Signals
CMake registers `internal_threading_test` as an output test with `--benchmark_min_time=0.01s`.
