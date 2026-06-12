# Research: sources/llvm-project/mlir/include/mlir/Debug/Observers/ActionProfiler.h

## Purpose

`ActionProfiler.h` declares an `ExecutionContext` observer that records MLIR action timing in Chrome trace event format.

## Important APIs and Data Structures

`ActionProfiler` derives from `ExecutionContext::Observer`, implements `beforeExecute` and `afterExecute`, and has a private `print(const ActionActiveStack *, StringRef phase)` helper. It stores an output stream, a steady-clock start time, a comma-state flag, and a mutex.

## Control Flow

The constructor writes the opening trace array marker. Before and after each executed action, the observer emits begin/end-style events with timestamps relative to `startTime`. The destructor writes the closing trace array marker.

## Dependencies

The header depends on `ExecutionContext`, LLVM `StringRef`, raw output streams, `<chrono>`, and `<mutex>`.

## Integration Points

The profiler is installed by debug option setup when action profiling is requested. Its output can be loaded by trace viewers that understand Chrome trace format.

## Risks

The output stream lifetime must exceed the profiler. Concurrent action callbacks require mutex protection to keep JSON trace output valid. Destruction must happen to close the trace array.

## Test and Build Signals

Build signals include profiler observer compilation. Test signals include valid Chrome trace JSON, balanced before/after events, monotonic timestamps, and uncorrupted output under concurrent action execution.
