# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/nds32/pspinlock.c

## Purpose
Implements NDS32 public pthread spin lock APIs.

## Important APIs/Data Structures
Defines `__pthread_spin_lock`, `__pthread_spin_trylock`, `__pthread_spin_unlock`, `__pthread_spin_init`, and `__pthread_spin_destroy`, with weak public aliases.

## Control Flow
Lock repeatedly attempts architecture `testandset`; trylock reports busy if already locked; unlock resets the lock word; init validates process-sharing and initializes; destroy returns success.

## Dependencies
Depends on pthread spinlock types, errno constants, and NDS32 `pt-machine.h` primitives.

## Integration Points
Adds POSIX spin lock API coverage on NDS32 alongside generic LinuxThreads internal locks.

## Risks
Busy-wait behavior and process-shared handling depend on architecture support. A non-atomic `testandset` would break both trylock and lock.

## Test/Build Signals
Run NDS32 public spinlock API tests, including contention and invalid pshared values.
