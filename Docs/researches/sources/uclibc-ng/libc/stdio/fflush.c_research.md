# Research: sources/uclibc-ng/libc/stdio/fflush.c

## Purpose
Implements `fflush` and `fflush_unlocked`, including whole-open-list flushing and line-buffer flushing support.

## Important APIs/Data Structures
`fflush_unlocked(FILE *stream)` commits pending buffers for one stream, all streams, or all line-buffered streams via the `_stdio_openlist` sentinel; locked `fflush` wraps it when threads are enabled. It also defines `_stdio_openlist_dec_use` for deferred close cleanup.

## Control Flow
The unlocked flow handles `NULL`/sentinel by iterating the open list, locking only writing streams as needed, committing write buffers, clearing writing state on success, and reporting EOF on failures.

## Dependencies
Depends on `_stdio.h`, `open-list globals from _stdio.c`, `__stdio_wcommit`, thread locks, and buffering configuration.

## Integration Points
Central flushing primitive for `fclose`, process termination, input-before-output synchronization, and `_flushlbf`.

## Risks
High-risk concurrency area: open-list traversal, deferred free of closed streams, and lock policy must avoid use-after-free and deadlock.

## Test/Build Signals
Tests should cover single-stream flush, `fflush(NULL)`, line-buffer sentinel flush, write errors, fclose interaction, no-buffer builds, and threaded close/flush races.
