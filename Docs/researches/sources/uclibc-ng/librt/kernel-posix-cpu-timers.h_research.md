# Research: sources/uclibc-ng/librt/kernel-posix-cpu-timers.h

## Purpose

`kernel-posix-cpu-timers.h` encodes and decodes Linux kernel POSIX CPU clock IDs.

## Important APIs/Data Structures

Important macros are `CPUCLOCK_PID`, `CPUCLOCK_PERTHREAD`, `CPUCLOCK_WHICH`, `MAKE_PROCESS_CPUCLOCK`, `MAKE_THREAD_CPUCLOCK`, and constants for `CPUCLOCK_PROF`, `CPUCLOCK_VIRT`, and `CPUCLOCK_SCHED`.

## Control Flow

There is no runtime flow. Macro expansion packs a PID/TID and clock selector into a negative-style `clockid_t` encoding and extracts those fields later.

## Dependencies

It depends on `pid_t` and `clockid_t` definitions available from includers.

## Integration Points

The header is shared by `clock_getcpuclockid`, `clock_nanosleep`, and any timer code that handles Linux CPU clock IDs.

## Risks

Bit layout must match the Linux kernel ABI. Sign and cast mistakes can produce clock IDs for the wrong process or thread.

## Test/Build Signals

Tests should verify round-trip encoding/decoding for process and thread CPU clocks and compare syscall acceptance.
