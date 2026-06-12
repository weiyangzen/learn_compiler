# Research: sources/valgrind/drd/drd_clientobj.h

## Purpose
`drd_clientobj.h` defines the shared metadata layout for all DRD-modeled client synchronization objects. It is the schema used by the client object registry and by synchronization-specific modules.

## Important APIs/Data Structures
The key enum is `ObjType`, with values for mutexes, condition variables, hb variables, semaphores, barriers, and rwlocks. Each object-specific struct starts with the same prefix: address, type, cleanup callback, delete-thread callback, and first-observed execution context. The `DrdClientobj` union overlays `struct any`, `mutex_info`, `cond_info`, `hb_info`, `semaphore_info`, `barrier_info`, and `rwlock_info`.

## Control Flow
This header has no executable control flow, but its callbacks define lifecycle hooks. Registry removal calls `cleanup`, and thread exit dispatch calls `delete_thread` when available.

## Dependencies
It includes DRD basics, client request enum types such as `MutexT`, `BarrierT`, and `RwLockT`, plus Valgrind `ExeContext`, OSet, and XArray declarations. Several fields use `Segment*` through forward declarations from included headers.

## Integration Points
`drd_clientobj.c` stores and retrieves these union values. `drd_barrier.c`, `drd_cond.c`, and `drd_hb.c` in this batch fill in their corresponding portions. `drd_error.c` reads first-observed contexts and type names through the common prefix.

## Risks
The common prefix is a hard invariant. Reordering fields in one object struct without updating all others can break casts through `DrdClientobj*`. Object-specific ownership rules differ: barriers own OSets and segment refs, hb objects own an OSet, semaphores own an XArray stack, and callers must set cleanup functions correctly before removal.

## Test/Build Signals
Compilation validates enum and field use across modules. Runtime assertions in object-specific code validate `offsetof(DrdClientobj, member) == 0`, and client-object cleanup assertions verify that all objects are removed before registry teardown.
