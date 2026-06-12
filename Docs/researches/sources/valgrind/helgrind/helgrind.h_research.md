# Research: sources/valgrind/helgrind/helgrind.h

## Purpose
Public/client-facing Helgrind annotation and request header, with internal request IDs used by Helgrind's pthread intercept layer.

## Important APIs/Data Structures
The ABI-critical `Vg_TCheckClientRequest` enum starts with `VG_USERREQ__HG_CLEAN_MEMORY` and then defines internal request IDs for thread identity, pthread mutex/rwlock/cond/barrier/spin/semaphore events, user synchronization objects, address-range tracking, GNAT hooks, abits queries, and runtime loader guards. Macros such as `DO_CREQ_v_W`, `DO_CREQ_v_WW`, and `DO_CREQ_W_WWW` wrap Valgrind client request statements/expressions.

## Control Flow
Client annotation macros convert typed arguments to machine-word-sized `long int` values and dispatch them through `VALGRIND_DO_CLIENT_REQUEST_*`. Higher-level macros such as mutex init/lock wrappers map user-visible annotations onto internal request IDs.

## Dependencies
Depends on `valgrind.h` and Valgrind's client request ABI. Comments warn that request order is ABI and must not be changed or deleted.

## Integration Points
Included by client programs using Helgrind annotations and by Helgrind intercept code that must stay synchronized with these request definitions.

## Risks
Changing enum order breaks ABI compatibility. The macros intentionally avoid extra stack frames but use weak typing, so size assumptions must hold on supported platforms. Duplicate definitions in intercept code can drift if not updated together.

## Test/Build Signals
Build signal is successful inclusion in client/test code without requiring Helgrind internals. Behavioral signals come from annotation tests and intercepted pthread operations reaching matching request handlers.
