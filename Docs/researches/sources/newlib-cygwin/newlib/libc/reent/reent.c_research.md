# Research: sources/newlib-cygwin/newlib/libc/reent/reent.c

## Purpose
Defines global errno fallback and implements `_reclaim_reent` cleanup for per-reent allocations.

## Important APIs/Data Structures
`errno` when reentrant syscalls are not provided, `_reclaim_reent`, `_REENT_MP_FREELIST`, `_REENT_MP_RESULT`, `_REENT_CVTBUF`, `_REENT_CLEANUP`, and `_REENT_SMALL` fields.

## Control Flow
`_reclaim_reent` skips the global impure object in non-thread-local builds, frees mprec freelists and cached bigint values, releases small-reent auxiliary buffers, frees conversion buffers, and invokes the reent cleanup hook if present.

## Dependencies
`stdlib.h`, `reent.h`, `_free_r`, mprec constants such as `_Kmax`, and reent layout macros.

## Integration Points
Called when thread or reent objects are torn down; supports memory cleanup for libc facilities that allocated per-reent buffers.

## Risks
Signal handler table freeing is intentionally avoided due to race concerns, leaving a documented leak tradeoff. The cleanup sequence depends on many conditional layout macros and must not reclaim the active global impure object.

## Test/Build Signals
Build signals include `_REENT_SMALL`, `_REENT_THREAD_LOCAL`, and `REENTRANT_SYSCALLS_PROVIDED`. Tests should allocate representative per-reent resources, reclaim non-global reents, and run under leak checking.
