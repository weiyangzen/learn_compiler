# Research: sources/uclibc-ng/libpthread/nptl/pthread_getschedparam.c

## Purpose
Gets cached or kernel-refreshed scheduling policy and parameters for a thread.

## Important APIs/Data Structures
`__pthread_getschedparam`/`pthread_getschedparam`; uses descriptor `schedpolicy`, `schedparam`, and `ATTR_FLAG_*_SET` flags.

## Control Flow
Validates descriptor, locks it, lazily fetches missing scheduler param/policy from the kernel, copies cached values to callers on success, unlocks, and returns an error indicator on kernel failure.

## Dependencies
Depends on `pthreadP.h`, descriptor locks, POSIX scheduler APIs/syscalls, errno handling, and `struct sched_param`.

## Integration Points
Interacts with pthread attributes, thread creation scheduling inheritance/explicit settings, and `pthread_getattr_np`.

## Risks
Descriptor caches can diverge if external APIs alter scheduling. Locking must protect cached fields while kernel calls can fail with permission or policy errors.

## Test/Build Signals
Tests should cover get/set on self and other threads, permission failures, invalid descriptors, policy/priority range errors, and cache reflection through `pthread_getattr_np`.
