# Research: sources/llvm-project/offload/liboffload/API/Queue.td

## Purpose
This TableGen file defines the public LLVM Offload queue API. It specifies how clients create, destroy, synchronize, query, and order work on `ol_queue_handle_t` objects, plus how host callbacks are enqueued.

## Important APIs/Data Structures
The file declares `olCreateQueue`, `olDestroyQueue`, `olSyncQueue`, `olWaitEvents`, `olLaunchHostFunction`, and `olQueryQueue`. `ol_queue_info_t` is a typed enum with `DEVICE` returning `ol_device_handle_t` and `EMPTY` returning `bool`. `ol_host_function_cb_t` is the callback signature used by `olLaunchHostFunction`.

## Control Flow
The API contract is queue-centric: a queue is created for a device, work can be ordered by waiting on events, host callbacks can be inserted after prior queue work, and synchronization or query APIs observe completion. `olDestroyQueue` explicitly allows previously enqueued work and generated events to remain valid after destruction.

## Dependencies
The definitions depend on common TableGen API classes such as `Function`, `Param`, `Return`, `Enum`, `TaggedEtor`, `FptrTypedef`, and typed-parameter metadata. The generated C declarations are later consumed by liboffload entry point generation.

## Integration Points
The generated declarations map to implementations in `OffloadImpl.cpp` and wrappers included by `OffloadLib.cpp`. Queue/event semantics connect directly to plugin async information and backend event APIs.

## Risks
The host callback API forbids calling liboffload or backend APIs from inside the callback, so implementations and users must avoid re-entrancy. `olWaitEvents` permits events from any queue/device on the same platform, which increases validation burden. `olQueryQueue` has an optional output pointer, so callers may accidentally ignore useful completion status.

## Test/Build Signals
Build signal comes from the liboffload API TableGen generation path and the `LLVMOffload` target depending on `OffloadAPI`. Useful tests would cover destroy-with-pending-work, waiting on same-queue and cross-queue events, null event validation, host callback ordering, and `EMPTY`/query behavior.
