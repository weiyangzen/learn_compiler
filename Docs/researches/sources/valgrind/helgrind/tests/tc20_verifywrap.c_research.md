# Research: sources/valgrind/helgrind/tests/tc20_verifywrap.c

## Purpose
This broad regression verifies that Helgrind wrappers for pthread, rwlock, spinlock, condition-variable, and semaphore APIs are actually engaged by provoking failures or diagnostic situations in each family.

## Important APIs/Data Structures
The test uses many local pthread objects, `spin_rw_lock` union for spinlock/rwlock storage reuse, global `short unprotected`, and helper threads `lazy_child` and `racy_child`. It includes `safe-pthread.h` and `safe-semaphore.h`.

## Control Flow
On non-Apple/non-FreeBSD platforms, `main()` prints section headings and runs through pthread create/join, mutex init/destroy/lock/trylock/timedlock/unlock failures, cond wait/signal/broadcast/timedwait cases, rwlock state tracking, spin init/destroy, semaphore invalid operations, and locked-lock-at-deallocation setup. On Apple/FreeBSD it prints that the program does not work.

## Dependencies
It depends on `_GNU_SOURCE`, pthread timed mutex support, glibc version macros or a fake `__GLIBC_PREREQ`, semaphores, safe wrappers, and platform conditionals.

## Integration Points
`Makefile.am` builds it only when `HAVE_PTHREAD_MUTEX_TIMEDLOCK` is available. Multiple platform-specific expected stderr files track libc/version differences.

## Risks
The test intentionally calls invalid APIs, so libc changes can alter return values, signals, or diagnostics. It is one of the most platform-sensitive Helgrind tests in this group.

## Test/Build Signals
Expected stderr section headings and Helgrind errors demonstrate wrapper engagement. A failure usually means either an intercept stopped firing or libc behavior changed beyond the expected variants.
