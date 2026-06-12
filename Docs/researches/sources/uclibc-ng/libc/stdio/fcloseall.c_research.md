# Research: sources/uclibc-ng/libc/stdio/fcloseall.c

## Purpose
Implements GNU `fcloseall` when GNU extensions are enabled.

## Important APIs/Data Structures
`fcloseall(void)` iterates `_stdio_openlist`, calls `fclose` for streams not already marked closed, and returns `EOF` if any close fails.

## Control Flow
It increments open-list use, snapshots the head under lock, walks `__nextopen`, locks each stream, conditionally closes, unlocks, then decrements use.

## Dependencies
Depends on `<features.h>`, `_stdio.h`, `GNU extension gating`, `open-list support`, `and fclose`.

## Integration Points
Bulk cleanup API and stress point for open-list/deferred-free logic.

## Risks
If no open-list support exists this configuration always fails; closing while iterating depends on deferred deletion semantics.

## Test/Build Signals
Tests should open multiple streams, include a stream that fails close, include already closed streams, and verify no use-after-free under threads.
