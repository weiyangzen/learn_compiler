# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/libc_pthread_init.c

## Purpose
- Libc-to-libpthread initialization bridge for NPTL.

## Important APIs/Data Structures
- Defines `__libc_pthread_init`, stores the fork generation pointer, registers an atfork reclaim callback, and returns `&__libc_multiple_threads` when not using TCB storage.

## Control Flow
- Called during pthread initialization; records shared state and conditionally registers child-after-fork cleanup under MMU builds.

## Dependencies
- Depends on `fork.h`, loader/TLS headers, pthread private headers, and `__register_atfork`.

## Integration Points
- Connects libc internals with libpthread's thread-count and fork-generation bookkeeping.

## Risks
- Missing atfork registration leaks or corrupts post-fork pthread state; wrong multiple-thread pointer breaks cancellation fast paths.

## Test/Build Signals
- Signals include startup/link tests, pthread creation followed by fork, and configurations with/without `TLS_MULTIPLE_THREADS_IN_TCB`.
