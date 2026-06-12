# Research: sources/llvm-project/orc-rt/include/orc-rt/Session.h

## Purpose
Declares the ORC executor session object that owns services, task dispatching, controller attachment, wrapper-call handling, and lifecycle shutdown.

## Important APIs/Data Structures
Core types are `Session`, `Session::ControllerAccess`, `Session::CallViaSession`, lifecycle callbacks, `HandlerTag`, and wrapper completion callbacks. State includes `ExecutorProcessInfo`, `TaskDispatcher`, `TaskGroup`, controller shared pointer, services, lifecycle state enum, mutex/condition variable, and notification service.

## Control Flow
Sessions attach to a controller with `BootstrapInfo`, detach by disconnecting and notifying services, then shut down by draining managed-code tasks, shutting services down in reverse order, and stopping the dispatcher. Wrapper calls acquire a managed-code token, dispatch a task that calls the C wrapper function, and release the token when a result is sent.

## Dependencies
Depends on many ORC-RT headers: bootstrap, errors, process info, locking, service, symbol table, task dispatcher/group, wrapper functions, move-only functions, plus C API core/wrapper headers and standard threading utilities.

## Integration Points
This is the central coordinator for ORC-RT. Services register with it, controller transports subclass `ControllerAccess`, wrapper functions call through `callViaSession`, and C API code wraps/unwraps `orc_rt_SessionRef`.

## Risks
Lifecycle is asynchronous and concurrency-heavy; controller implementations must call `notifyDisconnected` exactly once. `handleWrapperCall` silently drops calls after managed-code token acquisition fails. Error reporter calls are explicitly unsynchronized.

## Test/Build Signals
Tests should cover attach/detach/shutdown ordering, callback immediacy after state transitions, managed-code token gating, wrapper result release, and controller-disconnect races.
