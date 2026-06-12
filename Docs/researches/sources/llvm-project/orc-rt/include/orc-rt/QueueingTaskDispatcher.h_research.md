# Research: sources/llvm-project/orc-rt/include/orc-rt/QueueingTaskDispatcher.h

## Purpose
Declares a task dispatcher that queues tasks for manual execution, intended for no-thread environments and tests.

## Important APIs/Data Structures
Defines `QueueingTaskDispatcher` and nested `TaskQueue`. `TaskQueue` stores state, mutex, condition variable, and a deque of `std::unique_ptr<Task>`.

## Control Flow
`dispatch` adds tasks to the queue. Consumers can take newest or oldest tasks, blocking until available or shutdown. Convenience methods drain in LIFO or FIFO order. Shutdown prevents future tasks from being accepted.

## Dependencies
Depends on `TaskDispatcher.h`, `<condition_variable>`, `<deque>`, `<memory>`, and `<mutex>`.

## Integration Points
Used as a `Session` dispatcher implementation in tests or single-threaded embedding environments.

## Risks
Queued task execution is controlled externally, so deadlocks are possible if callers wait for callbacks but never drain the queue. Shutdown discards future tasks by contract.

## Test/Build Signals
Tests should verify FIFO/LIFO ordering, blocking wakeup on shutdown, and ignored dispatches after shutdown.
