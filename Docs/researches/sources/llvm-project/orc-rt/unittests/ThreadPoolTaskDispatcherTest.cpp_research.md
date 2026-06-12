# Research: sources/llvm-project/orc-rt/unittests/ThreadPoolTaskDispatcherTest.cpp

## Purpose
Tests `ThreadPoolTaskDispatcher` task execution, shutdown, multi-task processing, concurrency, and rejection of tasks after shutdown.

## Important APIs/data structures
Uses `ThreadPoolTaskDispatcher`, `Task`, `makeGenericTask`, atomics, promises/futures, and a local `TaskToReject` subclass that records body/destructor execution.

## Control flow
Tests construct dispatchers with one or two workers, enqueue tasks, then call `shutdown`. The concurrency test dispatches two interdependent tasks that exchange a value through futures, requiring both worker threads to run. The rejection test shuts down first, then dispatches a task and verifies only its destructor runs.

## Dependencies
Depends on `orc-rt/ThreadPoolTaskDispatcher.h`, GoogleTest, atomics, futures, threads, and vectors.

## Integration points
The dispatcher is a `Session` dependency for asynchronous task execution. These tests validate the executor side of queued wrapper/controller work.

## Risks
Shutdown must drain already accepted tasks but reject later tasks cleanly. Future-based synchronization can deadlock if worker concurrency is broken.

## Test/build signals
Passing confirms immediate shutdown, single-thread draining, actual two-thread concurrency, and safe task destruction after shutdown.
