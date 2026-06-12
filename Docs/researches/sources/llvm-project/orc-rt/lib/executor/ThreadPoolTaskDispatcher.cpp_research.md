# Research: sources/llvm-project/orc-rt/lib/executor/ThreadPoolTaskDispatcher.cpp

## Purpose
Implements the fixed-size worker-thread dispatcher declared in `ThreadPoolTaskDispatcher.h`.

## Important APIs and Data Structures
Key methods are constructor, destructor, `dispatch`, `shutdown`, and `taskLoop`.

## Control Flow
Construction spawns workers. Dispatch enqueues tasks under lock and notifies one worker. Shutdown flips the shutdown flag, notifies all workers, joins joinable threads, and is tolerated from destruction. Worker loops wait on the condition variable, pop tasks, run them, and exit on shutdown once no work remains.

## Dependencies
Depends on `ThreadPoolTaskDispatcher.h` and assertions.

## Integration Points
Used as a concrete `TaskDispatcher` option for sessions and as a concurrency test target.

## Risks
Risks include deadlock during join, races with dispatch after shutdown, task starvation depending on vector pop order, and unhandled exceptions escaping worker tasks.

## Test and Build Signals
Signals are ThreadPoolTaskDispatcher unit tests and session destruction paths that expect dispatcher shutdown to complete.
