# Research: sources/newlib-cygwin/libgloss/microblaze/linux-syscalls.h

## Purpose
Defines Linux syscall numbers for MicroBlaze syscall veneers.

## Important APIs/Data Structures
Defines constants including `SYS_exit`, `SYS_read`, `SYS_write`, `SYS_open`, `SYS_close`, `SYS_unlink`, `SYS_lseek`, `SYS_getpid`, `SYS_kill`, `SYS_brk`, `SYS_fstat`, and `SYS_rt_sigaction`.

## Control Flow
Header-only; no runtime control flow.

## Dependencies
Depends on the MicroBlaze Linux kernel syscall table.

## Integration Points
Included by `linux-syscalls.S`.

## Risks
Stale syscall numbers cause incorrect kernel calls. This header is ABI-critical despite being small.

## Test/Build Signals
Runtime syscall smoke tests validate the constants against the kernel.
