# Research: sources/valgrind/drd/drd_clientreq.h

## Purpose
`drd_clientreq.h` defines DRD's tool-internal client request interface. Unlike `drd.h`, which is public for application annotations, this header is intended for DRD intercept wrappers and the dispatcher.

## Important APIs/Data Structures
The internal enum starts at `VG_USERREQ_TOOL_BASE('D', 'r')` and includes requests for pthread condition initializers, segment creation, pthread IDs, joinability, pthread create/join/cancel, mutexes, condition variables, semaphores, barriers, rwlocks, and Solaris runtime linker guards. It also defines `MutexT`, `RwLockT`, and `BarrierT`, plus the `DRD_(g_free_is_write)` global and `DRD_(clientreq_init)`.

## Control Flow
The header has no runtime control flow. It establishes the request IDs and argument contracts that intercept wrappers emit and `drd_clientreq.c` decodes.

## Dependencies
It includes `drd.h` for public request IDs and Valgrind request macros, plus `drd_basics.h` for DRD symbol naming. The enum values are consumed by platform-specific and library-specific intercept code.

## Integration Points
`drd_clientreq.c` is the central consumer. `drd_libstdcxx_intercepts.c` uses `MutexT` and mutex request IDs for C++ guard variables. Barrier, rwlock, mutex, semaphore, and condition modules receive the decoded operations from the dispatcher.

## Risks
The comments define per-request argument ordering; wrappers and dispatcher cases must stay synchronized. Although this is internal, changing request IDs can break intercept object code built with a different header. Type enums also affect diagnostics and object state.

## Test/Build Signals
Compilation across intercept files validates symbol use. Runtime signals include correct behavior of pthread wrappers, libstdc++ guard intercepts, and the `VG_USERREQ_DRD_SET_PTHREAD_COND_INITIALIZER` path.
