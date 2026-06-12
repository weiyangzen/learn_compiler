# Research: sources/newlib-cygwin/winsup/cygwin/libc/tss.c

## Purpose

`tss.c` implements C11 thread-specific storage APIs as direct wrappers around pthread thread-specific data keys.

## Important APIs/Data Structures

Public APIs are `tss_create`, `tss_delete`, `tss_get`, and `tss_set`. The C11 `tss_t` key is passed to pthread key functions, and `tss_dtor_t` is used as the destructor callback type.

## Control Flow

`tss_create` calls `pthread_key_create` and returns `thrd_success` or `thrd_error`. `tss_delete` deletes the key without returning a status. `tss_get` returns `pthread_getspecific`, and `tss_set` maps `pthread_setspecific` success or failure into C11 thread result constants.

## Dependencies

Dependencies are `<pthread.h>`, `<limits.h>`, and local `threads.h` C11 type and status definitions.

## Integration Points

This file completes the C11 threads layer alongside `thrd.c` and `mtx.c`. It lets C11 code share Cygwin's pthread-specific storage implementation.

## Risks

Risks are minimal but include destructor semantics being inherited entirely from pthreads, no status from `tss_delete`, and type compatibility between `tss_t` and `pthread_key_t`.

## Test/Build Signals

Build signals are successful C11 thread storage symbol export. Tests should create keys with and without destructors, set and get values from multiple threads, delete keys, and verify error mapping for invalid keys where the platform reports errors.
