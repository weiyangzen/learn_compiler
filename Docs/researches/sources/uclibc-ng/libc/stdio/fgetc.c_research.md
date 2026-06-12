# Research: sources/uclibc-ng/libc/stdio/fgetc.c

## Purpose
Implements `fgetc`, `getc`, and their unlocked aliases for narrow byte input.

## Important APIs/Data Structures
The unlocked core is `__fgetc_unlocked(FILE *stream); aliases expose fgetc_unlocked`, `getc_unlocked`, `and no-thread fgetc/getc. Thread builds provide locked fgetc/getc` wrappers.

## Control Flow
Fast path consumes buffer via getc macro pointers; otherwise it transitions to narrow reading, serves ungot bytes, consumes buffered data, handles fake `vsscanf`, flushes line-buffered outputs before host reads, refills buffers, or reads one byte unbuffered.

## Dependencies
Depends on `_stdio.h`, `_rfill.c`, `_READ.c`, transition helpers, open-list flushing, and thread lock macros.

## Integration Points
Primary byte input primitive used by `fgets`, scanf cookie code, and public getc APIs.

## Risks
Subtle areas include ungot state encoding in mode flags, fake streams, auto flush before reads, and lock elision when user locking is enabled.

## Test/Build Signals
Tests should cover buffered and unbuffered reads, ungetc interaction, EOF/error, fake sscanf streams, line-buffer flush side effects, aliases, and threaded locking.
