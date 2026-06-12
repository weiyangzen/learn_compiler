# Research: sources/newlib-cygwin/winsup/cygwin/libc/mtx.c

## Purpose

`mtx.c` implements the C11 `mtx_*` mutex API as a thin compatibility layer over POSIX pthread mutexes.

## Important APIs/Data Structures

Public APIs are `mtx_init`, `mtx_destroy`, `mtx_lock`, `mtx_timedlock`, `mtx_trylock`, and `mtx_unlock`. The exposed `mtx_t` is treated as a `pthread_mutex_t`, and C11 result constants such as `thrd_success`, `thrd_error`, `thrd_busy`, and `thrd_timedout` are returned.

## Control Flow

`mtx_init` initializes a pthread mutex attribute object, selects `PTHREAD_MUTEX_RECURSIVE` when `mtx_recursive` is requested, initializes the mutex, and destroys the attribute object. Lock and unlock wrappers translate pthread return codes to C11 statuses, with timed and try-lock wrappers distinguishing `ETIMEDOUT` and `EBUSY`.

## Dependencies

Dependencies are `<pthread.h>`, `<errno.h>`, and the local `threads.h` C11 threads definitions.

## Integration Points

This file connects C11 threads consumers to Cygwin's pthread implementation. It is paired with `thrd.c` and `tss.c` in the same libc C11 threads layer.

## Risks

Risks include incomplete handling of unsupported `type` flag combinations, attribute initialization failure, and the assumption that `mtx_t` layout is compatible with `pthread_mutex_t`. Error translation intentionally loses detailed pthread error codes.

## Test/Build Signals

Build signals are successful C11 threads symbol export and pthread linkage. Tests should cover plain and recursive mutexes, try-lock busy behavior, timed-lock timeout, unlock error cases, and destroy after use.
