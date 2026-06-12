# Research: sources/uclibc-ng/librt/clock_gettime.c

## Purpose

`clock_gettime.c` implements POSIX `clock_gettime` with syscall, time64, CPU clock, and optional vDSO paths.

## Important APIs/Data Structures

Important APIs are hidden `__libc_clock_gettime`, public `clock_gettime`, `realtime_gettime`, `SYSCALL_GETTIME`, and optional `ARCH_VDSO_CLOCK_GETTIME`.

## Control Flow

`__libc_clock_gettime` switches on the clock ID, dispatches realtime and monotonic clocks to `clock_gettime`/`clock_gettime64`, optionally falls back to `gettimeofday`, and sets `EINVAL` for unsupported clocks. Public `clock_gettime` calls the vDSO hook when configured, otherwise the libc implementation.

## Dependencies

Dependencies include `sysdep.h`, `time.h`, `sys/time.h`, `kernel-posix-cpu-timers.h`, optional `ldso.h`, and time64 conversion helpers.

## Integration Points

The function backs realtime and monotonic time queries in `librt` and interacts with CPU-clock encoding shared with `clock_getcpuclockid` and `clock_nanosleep`.

## Risks

Null `tp` behavior depends on syscall path. vDSO and syscall implementations must agree on time64 layout. Unsupported clock IDs must reliably set `EINVAL`.

## Test/Build Signals

Tests should cover realtime, monotonic, CPU clocks, invalid IDs, vDSO-enabled builds, and time64 targets.
