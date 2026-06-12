# Research: sources/uclibc-ng/libc/stdio/__fsetlocking.c

## Purpose
Implements GNU `__fsetlocking`, switching a stream between internal locking and caller-managed locking modes.

## Important APIs/Data Structures
`__fsetlocking(FILE *stream, int locking_mode)` returns the previous mode and optionally updates `stream->__user_locking`; in no-thread builds it reports internal locking.

## Control Flow
Thread builds validate assumptions about `FSETLOCKING_*`, compute current mode, update the user-locking flag for non-query requests, and return the previous value.

## Dependencies
Depends on `_stdio.h`, `<stdio_ext.h>`, `thread configuration`, `and _stdio_user_locking from _stdio.c`.

## Integration Points
Controls how public locked wrappers such as `fgetc` decide whether to take the stream mutex.

## Risks
Not itself threadsafe; callers changing locking while other threads use the stream can race.

## Test/Build Signals
Tests should query and set both modes, verify previous-mode return, and exercise I/O calls under by-caller mode.
