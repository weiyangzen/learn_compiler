# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/mips/lowlevellock.h

## Purpose
- Low-level futex lock API header for mips; it defines the lock-state protocol and inline fast paths used by NPTL synchronization.

## Important APIs/Data Structures
- Defines futex constants, `LLL_PRIVATE/LLL_SHARED`, futex wait/wake/requeue macros, `lll_lock`, `lll_unlock`, robust and timed lock macros, lock initializers, and TID wait helpers.

## Control Flow
- Fast paths use atomic compare/exchange or exchange; contended paths call hidden wait helpers and futex syscalls, with private/shared flag translation.

## Dependencies
- Depends on pthread type headers, atomic operations, syscall macros, kernel futex features, and optional time64 helpers.

## Integration Points
- Core dependency for mutexes, once control, fork handler locks, robust locks, and condition variable internals.

## Risks
- This is concurrency-critical: memory-order mistakes, flag inversion, or time64 syscall selection errors can cause deadlocks or ABI-visible behavior changes.

## Test/Build Signals
- Signals include full pthread synchronization test suite, robust mutex owner-death tests, timed wait tests, and architecture futex syscall builds.
