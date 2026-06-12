# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/microblaze/pthread_once.c

## Purpose
- Architecture C implementation of `pthread_once` for microblaze; it guarantees one-time initialization with cancellation cleanup and futex wakeups.

## Important APIs/Data Structures
- Defines `__pthread_once`, weak alias `pthread_once`, and strong alias `__pthread_once_internal`; uses `pthread_once_t` state values and low-level locks/futexes.

## Control Flow
- Fast path returns when the control word is already done; otherwise it atomically marks initialization in progress, installs cleanup for cancellation, runs the initializer, marks done, and wakes waiters.

## Dependencies
- Depends on `pthreadP.h`, `lowlevellock.h`, atomic operations, cleanup handlers, and architecture memory-order guarantees.

## Integration Points
- Used by libpthread and libc helper initialization such as mqueue notification setup; public `pthread_once` resolves through the aliases.

## Risks
- Memory ordering or cleanup mistakes can run initializers twice, leave waiters asleep, or permanently poison the once control after cancellation.

## Test/Build Signals
- Signals include pthread_once concurrency tests, cancellation during initializer, recursive/contended once behavior, and ABI alias checks.
