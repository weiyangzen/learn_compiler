# Research: sources/valgrind/drd/drd_rwlock.h

## Purpose
`drd_rwlock.h` declares the reader-writer lock modeling interface used by intercepts and client-request handling.

## Important APIs/Data Structures
The header forward-declares `struct rwlock_info` and exposes trace controls, exclusive/shared hold thresholds, lifecycle hooks, read/write lock hooks, unlock hooks, and a segment-creation statistic. `RwLockT` is provided through `drd_clientobj.h`.

## Control Flow
The public API follows a pre/post contract: pre-init before real initialization, post-destroy after real destruction, pre lock before the potentially blocking call, post lock after success/failure is known, and pre-unlock before the real unlock.

## Dependencies
It includes `drd_clientobj.h`, `drd_thread.h`, and `pub_tool_basics.h`, binding the interface to DRD client-object storage and Valgrind address types.

## Integration Points
`drd_pthread_intercepts.c` and any user-defined rwlock client requests map their operations to these functions. Statistics from this header can feed end-of-run diagnostics.

## Risks
Callers must pass the correct `RwLockT` consistently. A missed post-lock call or incorrect `took_lock` flag corrupts nesting and segment references.

## Test/Build Signals
Compile-time signals are type availability and client-object layout. Runtime tests should focus on correct pre/post sequencing for blocking, try, timed, and clocked reader/writer lock variants.
