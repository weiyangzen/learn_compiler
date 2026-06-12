# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/include/AsyncQueue.h

## Purpose
This header defines the Level Zero plugin's lightweight async queue bookkeeping object. It tracks pending events and deferred memory-copy work associated with an OpenMP async operation.

## Important APIs/Data Structures
`AsyncQueueTy` contains `WaitEvents`, `H2MList`, `USM2MList`, and `KernelEvent`. `WaitEvents` stores Level Zero event handles that later commands must wait on. `H2MList` stores pending staging-buffer-to-host copies. `USM2MList` stores deferred USM memory copies that must wait for kernel completion. `KernelEvent` records an outstanding kernel completion event. `AsyncQueuePoolTy` aliases `ObjPool<AsyncQueueTy>`.

## Control Flow
The only method is `reset()`, which clears all vectors and nulls `KernelEvent`. Queue allocation and release are controlled outside this file by `LevelZeroPluginTy` and `ObjPool`; this header supplies the state container reused by those mechanisms.

## Dependencies
It depends on `L0Memory.h` for `ObjPool`, Level Zero event handle declarations, and LLVM containers indirectly. It also uses `<tuple>`.

## Integration Points
`L0Plugin.h` obtains queues from per-thread TLS or `AsyncQueuePoolTy`, and `L0Device.h`/kernel or memory implementation methods use queue contents to order command-list work, staging copies, and kernel-dependent transfers. The type is stored through `__tgt_async_info::Queue` indirectly by the Level Zero backend.

## Risks
`reset()` does not release Level Zero events; callers must ensure events are returned to the proper event pool before the queue is recycled. Tuple fields are untyped beyond pointer and size positions, so misuse in implementation code can be hard to catch at compile time. Queue ownership spans TLS and a global object pool, making release paths important for correctness.

## Test/Build Signals
Build signals are inclusion by Level Zero plugin headers. Runtime tests should stress multiple simultaneous async operations, staging-buffer copies, queued kernel events, and queue reuse after synchronization/query to ensure `reset()` and event-release ordering are correct.
