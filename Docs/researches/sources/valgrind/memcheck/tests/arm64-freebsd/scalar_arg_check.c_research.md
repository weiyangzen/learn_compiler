# Research: sources/valgrind/memcheck/tests/arm64-freebsd/scalar_arg_check.c

## Purpose
This arm64 FreeBSD test invokes the seven-argument `sendfile` syscall to validate Valgrind syscall argument tracing/checking.

## Important APIs/Data Structures
It includes `../freebsd/scalar.h`, uses macro `SY`, `SYS_sendfile`, and global/helper state `x0`.

## Control Flow
`main` calls `sendfile` through the syscall macro with fixed arguments 101 through 107, then sets `x0` to zero.

## Dependencies
It depends on FreeBSD syscall definitions and the shared scalar helper header.

## Integration Points
Built by `arm64-freebsd/Makefile.am` and filtered by `filter_arg_check`. It mirrors the amd64 FreeBSD scalar argument trace test for arm64.

## Risks
The code assumes FreeBSD's `sendfile` syscall and helper header are valid on arm64. The fixed arguments are intended for trace matching, not successful syscall execution.

## Test/Build Signals
The filtered trace should show `sendfile` with normalized seven-argument output.
