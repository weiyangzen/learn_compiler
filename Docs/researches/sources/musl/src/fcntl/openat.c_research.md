# Research: sources/musl/src/fcntl/openat.c

## Purpose
Implements the `openat` file-control wrapper around the appropriate open, allocation, advisory, or descriptor syscall.

## Important APIs/Data Structures
The primary C symbols defined here are `openat`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 18 source lines, so its build footprint is small within this subset.

## Control Flow
The control path is compact and local to this file: inputs are validated, constants or private state are consulted, and the result is returned or forwarded to lower-level helpers. Notable calls include `syscall`, `syscall_cp`.

## Dependencies
Direct includes: `fcntl.h`, `stdarg.h`, `syscall.h`. It depends on musl syscall wrappers for kernel interaction.

## Integration Points
Exports or defines `openat` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Syscall argument shape differs by command; passing pointers versus integers incorrectly causes ABI-visible failures.

## Test/Build Signals
Run syscall-wrapper tests for variadic argument handling, CLOEXEC, OFD/owner commands, cancellation points, and error propagation.
