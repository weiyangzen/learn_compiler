# Research: sources/valgrind/drd/drd_clientobj.c

## Purpose
`drd_clientobj.c` implements the global registry for client-side synchronization objects known to DRD. It stores mutexes, condition variables, hb annotations, semaphores, barriers, and rwlocks by client address and coordinates cleanup when memory is reused or threads exit.

## Important APIs/Data Structures
Important APIs include `DRD_(clientobj_init)`, `DRD_(clientobj_cleanup)`, `DRD_(clientobj_get_any)`, `DRD_(clientobj_get)`, `DRD_(clientobj_present)`, `DRD_(clientobj_add)`, `DRD_(clientobj_remove)`, `DRD_(clientobj_stop_using_mem)`, `DRD_(clientobj_delete_thread)`, and `DRD_(clientobj_type_name)`. The stored type is `DrdClientobj`, a union declared in `drd_clientobj.h`.

## Control Flow
Initialization creates one sorted OSet. Adding an object asserts no overlap at the start address, fills the common union prefix, records the first-observed execution context, inserts it, and starts suppression for the object address unless it is an hb variable. Removing an object calls its type-specific cleanup callback before deleting it from the OSet. `clientobj_stop_using_mem()` iterates objects whose start address falls inside a range and removes them safely while resetting the iterator.

## Dependencies
The file depends on Valgrind OSets, allocation, assertions, stack trace support, and the suppression/hb marking code. It also depends on type-specific modules to install cleanup and delete-thread callbacks into the union.

## Integration Points
Barrier, condition variable, hb, semaphore, mutex, and rwlock modules all allocate registry entries through this file. `drd_main.c` calls `clientobj_stop_using_mem()` when memory dies or is cleaned. `drd_error.c` uses `clientobj_get_any()` to print where a synchronization object was first observed.

## Risks
The union layout relies on every object-specific struct having the same common prefix as `struct any`; many modules assert `offsetof(DrdClientobj, member) == 0`. Cleanup order is important because cleanup may still query the registry. The overlap check only tests object start addresses in this implementation.

## Test/Build Signals
Trace output from `--trace-clientobj=yes` shows add/remove events. Assertions check registry initialization, cleanup emptiness, object type matches, and lookup consistency. Error reports that include "first observed at" validate integration with `drd_error.c`.
