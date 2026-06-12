# Research: sources/uclibc-ng/libc/stdio/flockfile.c

## Purpose
Implements `flockfile`, explicitly locking a stdio stream for caller-managed critical sections.

## Important APIs/Data Structures
`flockfile(FILE *stream)` validates and invokes `__STDIO_ALWAYS_THREADLOCK_CANCEL_UNSAFE(stream)`.

## Control Flow
No return value or branching; it takes the recursive stream lock when threading is enabled.

## Dependencies
Depends on `_stdio.h` thread lock macros.

## Integration Points
Pairs with `funlockfile`/`ftrylockfile` elsewhere and with `__fsetlocking` caller-locking mode.

## Risks
Cancel-unsafe locking is intentional; callers must unlock correctly or deadlock future stdio operations.

## Test/Build Signals
Tests should verify recursive locking behavior and interaction with unlocked I/O under thread builds.
