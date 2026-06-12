# Research: sources/newlib-cygwin/libgloss/m68k/cf-exit.c

## Purpose

Defines the unhosted ColdFire low-level `_exit` behavior as a nonreturning halt/reset loop.

## Important APIs and Data Structures

Exports `_exit(int)` with `noreturn`; uses external `__reset` and inline `halt`.

## Control Flow

The function ignores the status code, repeatedly executes `halt`, then calls `__reset`. It never returns to callers.

## Dependencies

Depends on ColdFire `halt` support and a reset routine supplied by startup or user override.

## Integration Points

Linked into `libcf.a` as the low-level termination path used by libc `exit` in unhosted ColdFire images.

## Risks

Exit status is not reported to a host. If `__reset` returns immediately, the loop still halts repeatedly but may not visibly terminate under all monitors.

## Test and Build Signals

Signals include successful resolution of `_exit` and debugger-observable halt/reset behavior after `exit` or `main` return.
