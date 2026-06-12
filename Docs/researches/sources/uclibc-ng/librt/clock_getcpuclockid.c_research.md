# Research: sources/uclibc-ng/librt/clock_getcpuclockid.c

## Purpose

`clock_getcpuclockid.c` implements `clock_getcpuclockid` for Linux process CPU clocks.

## Important APIs/Data Structures

The exported API is `clock_getcpuclockid(pid_t, clockid_t *)`. It uses `MAKE_PROCESS_CPUCLOCK`, `CPUCLOCK_SCHED`, `__libc_missing_posix_cpu_timers`, and `__libc_missing_posix_timers`.

## Control Flow

The function computes a kernel CPU clock ID, validates it with `clock_getres` or `clock_getres_time64`, caches missing-kernel support on `ENOSYS`/some `EINVAL` paths, maps invalid PIDs to `ESRCH`, falls back to only allowing the current process, and returns `CLOCK_PROCESS_CPUTIME_ID` or `ENOENT` when no CPU clock is available.

## Dependencies

It depends on Linux clock syscalls, `bits/kernel-features.h`, `unistd.h`, `sysdep.h`, and `kernel-posix-cpu-timers.h`.

## Integration Points

This function connects POSIX CPU-clock APIs to the Linux encoded clock ID ABI used by other `clock_*` functions.

## Risks

Error mapping is subtle: `EINVAL` can mean invalid PID or no CPU timer support. Time64 syscall selection must match the target ABI.

## Test/Build Signals

Tests should query pid 0, `getpid()`, invalid PIDs, and kernels/configurations with and without POSIX CPU timer syscall support.
