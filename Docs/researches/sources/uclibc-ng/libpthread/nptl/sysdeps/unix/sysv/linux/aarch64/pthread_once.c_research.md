# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/aarch64/pthread_once.c

## Purpose
Implements `pthread_once` with futex-backed synchronization so exactly one caller runs the initializer while others wait or observe completion.

## Important APIs/data structures
Functions present: `clear_once_control`, `__pthread_once`.

## Control flow
Callers atomically transition the once word from uninitialized to in-progress, run the initializer in the winner, wake waiters on completion, and wait on a futex when another thread is already initializing.

## Dependencies
Local includes/dependencies: `pthreadP.h`, `lowlevellock.h. It depends on pthreadP.h internal layouts and lowlevellock.h` futex primitives.

## Integration points
Used by `pthread_once` callers and internal subsystems such as POSIX timer initialization that rely on one-time setup.

## Risks
Lost wakeups, incorrect shared/private futex selection, or counter underflow can deadlock waiters under contention.

## Test/build signals
Build signal is selected `pthread_once` object compilation; runtime stress should verify initializer single execution and waiter wakeups under heavy contention.
