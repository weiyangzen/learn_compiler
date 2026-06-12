# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/pthread_spin_lock.S

## Purpose

`pthread_spin_lock.S` implements the Xtensa `pthread_spin_lock` primitive using the hardware atomic operation available on the target configuration.

## Important APIs/Data Structures

The exported entry is `pthread_spin_lock`. It uses either exclusive load/store instructions (`l32ex`, `s32ex`, `getex`) or `s32c1i` compare-and-swap support selected by `XCHAL_HAVE_EXCLUSIVE` and `XCHAL_HAVE_S32C1I`.

## Control Flow

The function loops until the lock word at `a2` is zero, stores one to claim it, issues memory barriers where required, returns zero in `a2`, and exits through `abi_ret`. If no supported atomic primitive exists, assembly fails with `#error`.

## Dependencies

It depends on `bits/xtensa-config.h` for hardware feature macros and `sysdep.h` for `ENTRY`, `END`, and ABI return macros.

## Integration Points

This is the libpthread architecture implementation behind POSIX spin locks on Xtensa, linked through the sysdeps makefile with `IS_IN_libpthread`.

## Risks

Risks include missing memory ordering, incompatible Xtensa core configuration, or a mismatch between lock word convention and generic pthread spinlock code. The busy loop can burn CPU by design.

## Test/Build Signals

Build signals are successful assembly under one hardware atomic mode. Runtime signals are spinlock conformance tests with contention and memory-ordering stress across threads.
