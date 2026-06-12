# Research: sources/uclibc-ng/libpthread/nptl/pthread_setschedparam.c

## Purpose
Sets both scheduling policy and parameters for a thread through the kernel and updates descriptor caches.

## Important APIs/Data Structures
`__pthread_setschedparam`/`pthread_setschedparam`; updates descriptor `schedpolicy`, `schedparam`, and flags.

## Control Flow
Validates descriptor, locks it, calls `sched_setscheduler` with target TID, updates cached policy/param and flags on success, unlocks, and returns errno-style status.

## Dependencies
Depends on `pthreadP.h`, descriptor locks, POSIX scheduler APIs/syscalls, errno handling, and `struct sched_param`.

## Integration Points
Interacts with pthread attributes, thread creation scheduling inheritance/explicit settings, and `pthread_getattr_np`.

## Risks
Descriptor caches can diverge if external APIs alter scheduling. Locking must protect cached fields while kernel calls can fail with permission or policy errors.

## Test/Build Signals
Tests should cover get/set on self and other threads, permission failures, invalid descriptors, policy/priority range errors, and cache reflection through `pthread_getattr_np`.
