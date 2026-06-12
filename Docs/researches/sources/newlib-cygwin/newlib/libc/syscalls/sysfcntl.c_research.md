# Research: sources/newlib-cygwin/newlib/libc/syscalls/sysfcntl.c

## Purpose
Default `_fcntl` syscall stub that reports unsupported descriptor control.

## Important APIs/Data Structures
Exported/local functions or labels: `fcntl`. Key macros/constants: none detected. Data structures touched: none detected.

## Control Flow
The exported fallback function(s) `fcntl` set `errno`/`_REENT` error state to `ENOSYS` or return a simple default, then fail with `-1` where appropriate.

## Dependencies
headers `<reent.h>`, `<errno.h>`.

## Integration Points
Linked when a target does not provide a stronger syscall implementation; newlib stdio, malloc, process, and file APIs may call these underscored hooks.

## Risks
Fallback behavior is intentionally incomplete; accidental linkage instead of a target implementation can make higher-level libc APIs fail at runtime with `ENOSYS` or placeholder results.

## Test/Build Signals
Build signal: link a bare target without custom syscalls and confirm weak/default symbols resolve; runtime tests should assert expected failure codes or fixed placeholder values. Source footprint: 18 lines in the listed source file.
