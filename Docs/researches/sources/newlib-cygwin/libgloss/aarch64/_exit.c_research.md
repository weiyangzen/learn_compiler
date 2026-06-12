# Research: sources/newlib-cygwin/libgloss/aarch64/_exit.c

## Purpose

`_exit.c` implements the non-returning AArch64 semihosted process exit path. It reports normal application termination to an Angel semihosting monitor.

## Important APIs and Data Structures

The exported API is `_exit(int status)`. It uses `param_block_t block[2]`, `ADP_Stopped_ApplicationExit`, `AngelSVC_Reason_ReportException`, optional `AngelSVC_Reason_ReportExceptionExtended`, `_has_ext_exit_extended()`, and `do_AngelSVC()` from `svc.h`.

## Control Flow

`_exit` loops forever constructing a two-entry status block. Under `SEMIHOST_V2`, it probes extension support and chooses the extended report-exception reason when available; otherwise it sends the legacy report-exception call. The loop preserves the noreturn contract even if a monitor returns.

## Dependencies

It depends on `_ansi.h` and `svc.h`, plus `SEMIHOST_V2` and `ARM_RDI_MONITOR` build context for the inline semihosting call implementation.

## Integration Points

The function is part of `librdimon.a` and is reached by libc `exit()`, `_kill`, startup exception handlers, and application code that terminates without an operating system.

## Risks

If the monitor does not implement the selected semihosting reason, the function can spin forever. The extension probe must be initialized safely because `_exit` may run during early failure paths.

## Test and Build Signals

Build signals include compiling into `librdimon.a` with semihosting macros enabled. Runtime signals are a debugger or simulator receiving the expected application-exit report and no return to caller.
