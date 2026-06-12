# Research: sources/llvm-project/orc-rt/include/orc-rt/ThreadPoolTaskDispatcher.h

## Purpose
Declares a concrete `TaskDispatcher` that executes ORC-RT tasks on a fixed-size pool of worker threads.

## Important APIs and Data Structures
The class `ThreadPoolTaskDispatcher` exposes a constructor taking `NumThreads`, destructor, `dispatch`, and `shutdown`; internal state includes a mutex, condition variable, task vector, worker thread vector, and shutdown flag.

## Control Flow
Construction starts worker threads. `dispatch` enqueues a task and wakes a worker. Each worker loops waiting for work or shutdown, runs tasks, and exits once shutdown is requested and the queue has drained or is no longer accepting tasks. The destructor delegates to shutdown cleanup.

## Dependencies
Depends on `TaskDispatcher.h`, condition variables, mutexes, threads, and vectors. Behavior is implemented in `lib/executor/ThreadPoolTaskDispatcher.cpp`.

## Integration Points
It can be supplied to `Session` for concurrent executor work and is built into the executor library. Its behavior is compared against queueing dispatch in tests.

## Risks
Risks include races during shutdown, double shutdown/destruction, tasks dispatched after shutdown, worker wakeups without tasks, and exceptions or assertions if non-generic tasks reach a worker path that expects runnable tasks.

## Test and Build Signals
Build signals are successful thread-enabled C++ compilation and executor library linking. Test signals include ThreadPoolTaskDispatcher unit coverage and any session tests that rely on orderly dispatcher shutdown.
