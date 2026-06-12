# Research: sources/uclibc-ng/libpthread/nptl/pthread_setschedprio.c

## Purpose
Sets only a thread's scheduling priority while preserving its current policy.

## Important APIs/Data Structures
`pthread_setschedprio`; updates only `schedparam.sched_priority` in the descriptor cache after a kernel scheduling call.

## Control Flow
Validates descriptor, locks it, ensures cached policy/parameters exist as needed, changes priority via scheduler syscall, updates the cached priority on success, and unlocks.

## Dependencies
Depends on `pthreadP.h`, descriptor locks, POSIX scheduler APIs/syscalls, errno handling, and `struct sched_param`.

## Integration Points
Interacts with pthread attributes, thread creation scheduling inheritance/explicit settings, and `pthread_getattr_np`.

## Risks
Descriptor caches can diverge if external APIs alter scheduling. Locking must protect cached fields while kernel calls can fail with permission or policy errors.

## Test/Build Signals
Tests should cover get/set on self and other threads, permission failures, invalid descriptors, policy/priority range errors, and cache reflection through `pthread_getattr_np`.
