# Research: sources/musl/src/fcntl/fcntl.c

## Purpose
Implements `fcntl` command dispatch, including cancellation behavior, large-file flag normalization, owner conversion, and CLOEXEC fallback handling.

## Important APIs/Data Structures
The primary C symbols defined here are `fcntl`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `_GNU_SOURCE`. The file has 49 source lines, so its build footprint is medium within this subset.

## Control Flow
The control path is compact and local to this file: inputs are validated, constants or private state are consulted, and the result is returned or forwarded to lower-level helpers. Notable calls include `__syscall`, `syscall`, `syscall_cp`.

## Dependencies
Direct includes: `fcntl.h`, `stdarg.h`, `errno.h`, `syscall.h`. It depends on musl syscall wrappers for kernel interaction.

## Integration Points
Exports or defines `fcntl` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Syscall argument shape differs by command; passing pointers versus integers incorrectly causes ABI-visible failures.

## Test/Build Signals
Run syscall-wrapper tests for variadic argument handling, CLOEXEC, OFD/owner commands, cancellation points, and error propagation.
