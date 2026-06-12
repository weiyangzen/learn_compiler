# Research: sources/llvm-project/mlir/lib/Debug/Observers/ActionProfiler.cpp

## Purpose
Implements a profiling observer that emits Chrome-trace-style JSON events for MLIR actions.

## Important APIs/data structures
`ActionProfiler::beforeExecute`, `afterExecute`, and `print` produce begin (`B`) and end (`E`) events. The profiler tracks a steady-clock start time, a mutex, and comma insertion state for a JSON event stream.

## Control Flow
Before execution prints a begin event with action description in `args`; after execution prints an end event. `print` builds an event string with name, category, phase, pid, thread id, and timestamp, then serializes under a mutex and flushes.

## Dependencies
Depends on MLIR action and breakpoint APIs, LLVM threading/raw streams, and C++ chrono/mutex support.

## Integration Points
Created by `InstallDebugHandler` for `--profile-actions-to` and registered as an `ExecutionContext::Observer`. The output stream is owned by `ToolOutputFile` in the debug handler.

## Risks
The file emits event objects separated by commas but not a complete JSON wrapper in this source, so consumers must know the surrounding format contract from the observer class. Timestamps are relative to profiler construction and thread IDs are host-dependent.

## Test/build signals
Tests should validate event fields, comma insertion, begin/end phase ordering, action descriptions in begin events, and thread-safe output under concurrent action execution.
