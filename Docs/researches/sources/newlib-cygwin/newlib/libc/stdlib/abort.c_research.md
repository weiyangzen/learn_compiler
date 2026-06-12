# Research: sources/newlib-cygwin/newlib/libc/stdlib/abort.c

## Purpose
`abort.c` implements abnormal program termination by raising `SIGABRT` and then exiting if the signal handler returns.

## Important APIs/Data Structures
`abort(void)` is exported unless `ABORT_PROVIDED` supplies a target-specific implementation. Under `ABORT_MESSAGE`, it writes a fixed diagnostic to file descriptor 2.

## Control Flow
The implementation optionally writes `Abort called\n`, then loops forever raising `SIGABRT` and calling `_exit(1)` so a returning signal handler cannot let `abort` return.

## Dependencies
It depends on `stdlib.h`, `unistd.h`, `signal.h`, `raise`, `_exit`, optional `write`, `ABORT_PROVIDED`, and `ABORT_MESSAGE`.

## Integration Points
`assert.c` and `eprintf.c` terminate through `abort`. Targets such as NetWare can replace this file by defining `ABORT_PROVIDED`.

## Risks
Signal handlers can intercept `SIGABRT`, so the loop is required for non-returning semantics. No stdio cleanup is performed. Optional raw `write` may not exist on all targets unless configured.

## Test/Build Signals
Tests should verify `abort` raises `SIGABRT`, does not return when a handler returns, bypasses stdio cleanup, and respects target-provided override builds.
