# Research: sources/newlib-cygwin/newlib/libc/syscalls/syslseek.c

## Purpose
Default `_lseek` syscall stub that reports unsupported seeks.

## Important APIs/Data Structures
Exported/local functions or labels: `lseek`. Key macros/constants: none detected. Data structures touched: none detected.

## Control Flow
The exported fallback function(s) `lseek` provide minimal behavior for targets without an operating-system implementation.

## Dependencies
headers `<reent.h>`, `<unistd.h>`.

## Integration Points
Linked when a target does not provide a stronger syscall implementation; newlib stdio, malloc, process, and file APIs may call these underscored hooks.

## Risks
Fallback behavior is intentionally incomplete; accidental linkage instead of a target implementation can make higher-level libc APIs fail at runtime with `ENOSYS` or placeholder results.

## Test/Build Signals
Build signal: link a bare target without custom syscalls and confirm weak/default symbols resolve; runtime tests should assert expected failure codes or fixed placeholder values. Source footprint: 12 lines in the listed source file.
