# Research: sources/musl/src/time/times.c

## Purpose
This source file implements musl time and calendar API behavior. In this file the primary exported implementation is `times`.

## Important APIs/data structures
Functions defined here: `times`; struct types referenced: `tms`; kernel syscalls used: `times`; notable state fields touched include `h`.

## Control flow
the main path validates libc-level arguments, issues `syscall`/`__syscall`/`syscall_cp`, then maps negative kernel results through musl errno handling.

## Dependencies
headers: `sys/times.h`, `syscall.h`; internal/public callees referenced: `__syscall`; Linux syscall ABI for `times`.

## Integration points
integrates with `<time.h>`/`<sys/time.h>` callers and musl timezone/calendar internals.

## Risks
syscall numbers, argument order, and errno conversion must match the target ABI.

## Test/build signals
build signal: this file should compile under musl’s normal per-architecture object rules with the included headers available; runtime signal: syscall wrapper tests should cover success, `errno`, and edge argument cases; time tests should cover UTC/local conversions, leap-year boundaries, timezone changes, and syscall fallbacks where applicable.
