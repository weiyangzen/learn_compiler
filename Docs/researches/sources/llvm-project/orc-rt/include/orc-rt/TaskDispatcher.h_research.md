# Research: sources/llvm-project/orc-rt/include/orc-rt/TaskDispatcher.h

## Purpose
Declares the minimal task-dispatch abstraction used by ORC-RT sessions and tests to schedule executor work without binding the runtime to a specific queue or thread pool.

## Important APIs and Data Structures
Important types are polymorphic `Task`, `GenericTask`, `GenericTaskImpl<FnT>`, the `makeGenericTask` helper, and abstract `TaskDispatcher` with `dispatch` and `shutdown`. `Task` participates in ORC-RT's lightweight RTTI hierarchy.

## Control Flow
A callable is wrapped in `GenericTaskImpl`, then submitted to a dispatcher as a `unique_ptr<Task>`. Concrete dispatchers downcast or call `run` through the generic task path and eventually honor `shutdown` to stop accepting or running work.

## Dependencies
Depends on `RTTI.h`, `<memory>`, and `<utility>`. Implementations of the base destructor and concrete behavior are in `TaskDispatcher.cpp`, `QueueingTaskDispatcher.cpp`, and `ThreadPoolTaskDispatcher.cpp`.

## Integration Points
`Session` owns a `TaskDispatcher`, `CommonTestUtils` defines a `NoDispatcher`, and unit tests exercise queueing and thread-pool implementations through this common interface.

## Risks
Risks include dispatch after shutdown, lost ownership of tasks, blocking semantics differences across dispatchers, and assuming all `Task` instances are `GenericTask` instances. Incorrect RTTI use can break generic-task execution paths.

## Test and Build Signals
Build signals include successful compilation of dispatcher implementations and tests. Test signals are QueueingTaskDispatcher and ThreadPoolTaskDispatcher behavior, plus Session shutdown paths that invoke dispatcher shutdown.
