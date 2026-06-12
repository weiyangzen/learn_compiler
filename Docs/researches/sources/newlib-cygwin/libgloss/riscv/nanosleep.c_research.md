# Research: sources/newlib-cygwin/libgloss/riscv/nanosleep.c

## Purpose
Implements semihost-friendly `nanosleep` using repeated semihosting time queries instead of an OS sleep syscall.

## Important APIs/Data Structures
Exports `nanosleep(const struct timespec *rqtp, struct timespec *rmtp)` and uses `SEMIHOST_time` via `syscall_errno`.

## Control Flow
Computes an end time from the requested seconds/nanoseconds, polls the current semihost time until the end is reached, and returns without filling a remaining-time value.

## Dependencies
Depends on semihosting syscall support and `machine/syscall.h` constants.

## Integration Points
Included in `libsemihost.a` for RISC-V semihosting specs.

## Risks
Busy waiting wastes target cycles and time resolution is limited by the semihost time service.

## Test/Build Signals
Semihost runtime tests that observe approximate delay duration are the useful signal.
