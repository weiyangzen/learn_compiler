# Research: sources/valgrind/drd/tests/rwlock_test.c

## Purpose
Regression test for reader/writer-lock behavior in `rwlock_test`, including protected accesses, type checking, or intentional races.

## Important APIs/Data Structures
functions/methods: `thread_func`, `main`; macros/constants: `_GNU_SOURCE`; state variables: `s_num_threads`, `s_num_iterations`, `s_mutex`, `long`, `s_rwlock`, `s_counter`, `i`, `sum1`, `main`, `attr`, `threads_created`, `optchar`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `thread_func`, `main`.

## Dependencies
includes `<assert.h>`, `<limits.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`; uses pthread, pthread rwlocks.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `rwlock_test_CFLAGS          = $(AM_CFLAGS) @FLAG_W_NO_UNUSED_BUT_SET_VARIABLE@`; `rwlock_test_CFLAGS          += -D__EXTENSIONS__`.

## Risks
risk is mainly regression drift: changing the synchronization pattern can invalidate expected `.stderr.exp` or `.stdout.exp` files.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `rwlock_test_CFLAGS          = $(AM_CFLAGS) @FLAG_W_NO_UNUSED_BUT_SET_VARIABLE@`; `rwlock_test_CFLAGS          += -D__EXTENSIONS__`.
