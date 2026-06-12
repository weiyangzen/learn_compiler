# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/pthread_spin_trylock.S

## Purpose

`pthread_spin_trylock.S` implements the non-blocking Xtensa spin-lock acquisition path.

## Important APIs/Data Structures

The exported entry is `pthread_spin_trylock`. It uses `EBUSY` from `bits/errno.h` plus the same Xtensa exclusive or `s32c1i` atomic instruction families used by the blocking lock implementation.

## Control Flow

The function attempts one atomic transition from zero to one. On success it returns zero in `a2`; on failure it leaves `EBUSY`. The exclusive path uses `getex` and `addi` to convert the store-success flag into the return selection.

## Dependencies

Dependencies are `bits/xtensa-config.h`, errno constants, and `sysdep.h` assembly macros.

## Integration Points

It integrates with POSIX `pthread_spin_trylock` and shares the lock-word protocol with `pthread_spin_lock` and the generic unlock path.

## Risks

The return-value logic is easy to break because the atomic instruction result is reused as both a status and conditional move input. Unsupported Xtensa cores fail at assembly time.

## Test/Build Signals

Signals are assembly success, `pthread_spin_trylock` tests that distinguish acquired and busy locks, and contention tests confirming no blocking behavior.
