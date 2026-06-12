# Research: sources/newlib-cygwin/libgloss/aarch64/_kill.c

## Purpose

`_kill.c` provides a minimal AArch64 semihosted `_kill` implementation for bare-metal libc. It maps supported process-kill requests to a semihosting runtime-error report.

## Important APIs and Data Structures

The exported API is `_kill(int pid, int sig)`. Important constants are `ADP_Stopped_RunTimeError`, `AngelSVC_Reason_ReportException`, `AngelSVC_Reason_ReportExceptionExtended`, and errno `ESRCH`.

## Control Flow

The function treats `pid == 0` as a successful no-op. It rejects any pid other than `1` or `-1` with `errno = ESRCH`. For accepted pids, it builds a two-word block containing the stopped reason and signal, then invokes the extended semihosting report when supported, otherwise the legacy report.

## Dependencies

It depends on `<signal.h>`, `<errno.h>`, `_ansi.h`, and AArch64 semihosting declarations in `svc.h`.

## Integration Points

This file integrates with newlib signal and process stubs. It complements `_exit.c` and shares semihosting feature detection provided by `syscalls.c`.

## Risks

The pid policy is deliberately narrow and not a real process model. Monitor return values flow directly to callers, so simulator differences can affect libc behavior.

## Test and Build Signals

Build signals are successful inclusion in `librdimon.a`. Runtime tests should cover pid `0`, invalid pids setting `ESRCH`, and accepted pids reporting through the active semihosting ABI.
