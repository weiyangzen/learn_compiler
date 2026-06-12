# Research: sources/valgrind/memcheck/tests/amd64-freebsd/scalar_arg_check.c

## Purpose
amd64 FreeBSD test for FreeBSD syscall argument tracing/checking of a seven-argument syscall.

## Important APIs/Data Structures
Includes `../freebsd/scalar.h`, uses the `SY` macro to call `SYS_sendfile` with sentinel values 101 through 107, and writes `x0 = 0` afterward.

## Control Flow
Main makes one `sendfile` syscall through the scalar helper macros. The sentinel argument values are chosen to be easy to identify in filtered syscall trace output.

## Dependencies
Depends on the shared FreeBSD scalar helper header, `SYS_sendfile`, and Valgrind `--trace-syscalls=yes` output normalized by `filter_arg_check`.

## Integration Points
Built by the amd64 FreeBSD platform Makefile and compared against `scalar_arg_check.stderr.exp`.

## Risks
The syscall is intentionally not about successful I/O; changes in sendfile argument formatting or syscall numbering can alter filtered output. It relies on the only seven-argument FreeBSD syscall noted in the filter comments.

## Test/Build Signals
Passing signal is a normalized sendfile trace line containing the expected argument pattern.
