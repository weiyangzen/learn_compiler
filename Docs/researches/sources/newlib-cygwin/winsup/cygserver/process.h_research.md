# Research: sources/newlib-cygwin/winsup/cygserver/process.h

## Purpose
`process.h` declares cygserver's process lifetime model. It exposes objects for cleanup work, per-process cleanup routines, cached client process records, and the process cache that watches Windows process handles.

## Important APIs/Data Structures
`process_cleanup` is a `queue_request` that owns a `process` cleanup job. `cleanup_routine` stores a key, a linked-list pointer, and a synchronous virtual `cleanup(process *)` method. `process` stores Cygwin PID, Windows PID, process handle, cleanup state, a cleanup-routine list, a critical section, and list linkage. `process_cache` owns a `threaded_queue`, a submission loop, the sorted process list, wait arrays, an add/remove trigger event, and a cache critical section.

## Control Flow
Callers obtain process records through `process_cache::process`, which returns a locked `process`; they must later call `release`. Cleanup routines are added or removed under the per-process critical section. The cache submission loop waits for process exits or interruption, then enqueues `process_cleanup` requests for worker execution.

## Dependencies
The header depends on Win32 types, `assert.h`, and `threaded_queue.h`. The `hold` and `release` macros inject file/line diagnostics into private methods.

## Integration Points
All cygserver request adapters for IPC use `process_cache`. `cleanup_routine` is the extension point for IPC subsystems that need per-process teardown when a client exits.

## Risks
The class API exposes a lock-returning acquisition pattern that is easy to misuse. `cleanup_routine::cleanup` must be synchronous, so slow cleanup can occupy queue workers. The wait array is fixed at `5 * MAXIMUM_WAIT_OBJECTS`, matching the documented max process-count constraints.

## Test/Build Signals
Compiler coverage validates class declarations against `process.cc`. Runtime validation comes from process-cache creation, request handling, dependent-process exit, and cleanup callbacks under IPC workloads.
