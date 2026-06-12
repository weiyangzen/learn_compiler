# Research: sources/newlib-cygwin/winsup/cygserver/threaded_queue.h

## Purpose
`threaded_queue.h` declares cygserver's queue abstraction and type-safe wrappers for Win32 interlocked pointer operations. It provides the shared interface used by request dispatch and process cleanup.

## Important APIs/Data Structures
`queue_request` is a linked-list node with a virtual `process` method. `threaded_queue` exposes construction, `add_submission_loop`, `running`, `start`, `stop`, and `add`. `queue_submission_loop` exposes `start`, `stop`, and a protected virtual `request_loop`. Template helpers `TInterlockedExchangePointer` and `TInterlockedCompareExchangePointer` wrap Win32 interlocked pointer APIs.

## Control Flow
Callers create concrete `queue_request` subclasses and add them to a running queue. Concrete `queue_submission_loop` subclasses run in their own thread and call back into a queue to submit work until `_running` becomes false or an interrupt event is signaled.

## Dependencies
The header assumes Win32 types such as `LONG`, `HANDLE`, and `DWORD` are already available. It is implemented by `threaded_queue.cc`.

## Integration Points
`process.h` derives `process_cleanup` and process-cache submission logic from these classes. `cygserver.cc` defines `server_request` and `server_submission_loop` using the same interfaces.

## Risks
The queue uses intrusive `_next` pointers, so a request or submitter cannot be linked into multiple queues. Ownership is transferred to the queue for requests. Stopping behavior differs for interruptible and non-interruptible submitters.

## Test/Build Signals
Compilation validates subclass contracts. Runtime signals include work item execution, queue drain on stop, and submitter startup/shutdown behavior.
