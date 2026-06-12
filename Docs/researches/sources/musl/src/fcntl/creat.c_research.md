# Research: sources/musl/src/fcntl/creat.c

## Purpose
Implements the `creat` file-control wrapper around the appropriate open, allocation, advisory, or descriptor syscall.

## Important APIs/Data Structures
The primary C symbols defined here are `creat`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 7 source lines, so its build footprint is small within this subset.

## Control Flow
The control path is compact and local to this file: inputs are validated, constants or private state are consulted, and the result is returned or forwarded to lower-level helpers. Notable calls include none visible in this file.

## Dependencies
Direct includes: `fcntl.h`.

## Integration Points
Exports or defines `creat` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Syscall argument shape differs by command; passing pointers versus integers incorrectly causes ABI-visible failures.

## Test/Build Signals
Run syscall-wrapper tests for variadic argument handling, CLOEXEC, OFD/owner commands, cancellation points, and error propagation.
