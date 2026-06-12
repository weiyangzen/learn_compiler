# Research: sources/llvm-project/offload/liboffload/API/Event.td

## Purpose
This TableGen file defines liboffload event creation, synchronization, timing, destruction, and property query APIs.

## Important APIs and Data Structures
It defines `ol_event_flags_t`, `olCreateEvent`, `olDestroyEvent`, `olSyncEvent`, `olGetEventElapsedTime`, typed enum `ol_event_info_t`, `olGetEventInfo`, and `olGetEventInfoSize`.

## Control Flow
`olCreateEvent` enqueues an event in a queue and returns a handle that completes after prior queue work. `olSyncEvent` blocks until completion. Elapsed-time queries compare two profiling-enabled events from the same device. Info queries follow the size/query pattern.

## Dependencies
It depends on queue and event handles, common result/error definitions, and `APIDefs.td` generated validation for handles and pointers.

## Integration Points
Events coordinate asynchronous memory and kernel operations on queues. Event info exposes the associated queue and completion status.

## Risks
The details refer to `OL_EVENT_FLAG_ENABLE_PROFILING`, while the enum is `ol_event_flags_t` with `ENABLE_PROFILING`; generated macro spelling must be checked. Timing behavior is backend-sensitive.

## Test and Build Signals
Event creation/sync/destroy tests, profiling elapsed-time tests, event info queries, and invalid-event handle tests validate this API.
