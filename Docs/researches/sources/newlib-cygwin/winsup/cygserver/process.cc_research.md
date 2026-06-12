# Research: sources/newlib-cygwin/winsup/cygserver/process.cc

## Purpose
`process.cc` implements cygserver's cache of dependent client processes and the asynchronous cleanup mechanism used by IPC objects. It tracks Windows process handles, detects process exit, and schedules synchronous cleanup callbacks when a client process terminates.

## Important APIs/Data Structures
The file implements `process_cleanup`, `process`, and `process_cache` declared in `process.h`. Key methods are `process::add`, `remove`, `cleanup`, `check_exit_code`, `process_cache::process`, `wait_for_processes`, `sync_wait_array`, and `check_and_remove_process`. It also defines `thread::dup_signal_arrived` and `thread::close_signal_arrived`.

## Control Flow
`process_cache::process` locks the sorted process list, finds or creates a `process`, opens the Windows process with `PROCESS_ALL_ACCESS`, adds it to the list, signals `_cache_add_trigger`, and returns it locked to the caller. A queue submission loop repeatedly calls `wait_for_processes`, which synchronizes the wait array and waits on process handles plus interrupt/add events. More than 64 handles are partitioned across helper wait threads. When a process exits, `check_and_remove_process` unlinks it and queues `process_cleanup`; the cleanup worker calls each registered `cleanup_routine` then deletes the process.

## Dependencies
The implementation depends on Win32 process and wait APIs, `threaded_queue`, Cygserver logging, and IPC definitions from `cygserver_ipc.h`.

## Integration Points
Request handlers use `process_cache::process` to tie server-side IPC state to client lifetime. System V semaphore and shared-memory cleanup hooks register cleanup routines that run after process exit. Signal-arrival handles are duplicated into the server so `msleep` can be interrupted.

## Risks
The cache relies on strict lock ownership: returned `process` objects must be released by callers and not touched afterward. The >64 handle path passes stack-allocated wait descriptors to newly created threads, making synchronization timing important. Forced cleanup after process removal must tolerate concurrent request handlers still trying to add callbacks.

## Test/Build Signals
Runtime signals include IPC clients exiting while holding semaphore undo state or attached shared memory. Stress tests with many cached processes exercise the multi-wait-thread path and max process-cache size.
