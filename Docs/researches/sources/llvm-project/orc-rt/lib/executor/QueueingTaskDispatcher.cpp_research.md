# Research: sources/llvm-project/orc-rt/lib/executor/QueueingTaskDispatcher.cpp

## Purpose
Implements a deterministic queued `TaskDispatcher` useful for tests and single-threaded task pumping.

## Important APIs and Data Structures
Important APIs are `TaskQueue::addTask`, `shutdown`, `take`, `takeIfAvailable`, `runLIFOUntilEmpty`, `runFIFOUntilEmpty`, `QueueingTaskDispatcher::dispatch`, and `shutdown`.

## Control Flow
Dispatch pushes tasks into a protected queue and notifies waiters. Take operations block or poll depending on API and return null after shutdown. Run helpers drain tasks in LIFO or FIFO order by taking and running generic tasks.

## Dependencies
Depends on `QueueingTaskDispatcher.h` and assertions; the header supplies mutex/condition-variable state.

## Integration Points
Used by unit tests and any session configured for explicit queue pumping instead of a background thread pool.

## Risks
Risks include blocking forever if shutdown notification is missed, order regressions in FIFO/LIFO helpers, and dispatch-after-shutdown semantics diverging from thread-pool behavior.

## Test and Build Signals
Signals are QueueingTaskDispatcher tests for basic dispatch, ordering, drain helpers, mixed takes, shutdown, blocking take, and thread safety.
