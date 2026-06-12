# Research: sources/newlib-cygwin/libgloss/cr16/_exit.c

## Purpose

`_exit.c` implements the CR16 low-level `_exit()` routine. Its role is to terminate a program by returning control to the debugger or simulator service layer.

## Important APIs and Data Structures

- Exports `void _exit(int stat)`.
- Includes `<stdlib.h>` and `<sys/syscall.h>`.
- Uses the `HOST_SERVICE(SVC_EOP)` trap/service macro.

## Control Flow

`_exit` ignores the C-level body after entering `HOST_SERVICE(SVC_EOP)`. The service macro is expected to transfer control to the CR16 host service mechanism, where program termination is handled outside the target program.

## Dependencies

The file depends on `<sys/syscall.h>` or another included CR16 syscall header providing `HOST_SERVICE` and `SVC_EOP`. It also depends on the simulator/debugger honoring that service request.

## Integration Points

`crt1.S` branches to `_exit` after `main` returns, and `_kill` calls `_exit` when asked to kill the current pseudo-process. Newlib and libc shutdown paths also rely on this low-level symbol.

## Risks

The `stat` argument is not explicitly forwarded in this source, so exit status handling depends on the ABI side effects or the service macro. If `HOST_SERVICE` returns unexpectedly, this `void` function has no fallback infinite loop. Missing service macro definitions will fail compilation.

## Test and Build Signals

Signals include successful compilation into `libsim.a`, linked programs resolving `_exit`, simulator runs terminating when `main` returns, and debugger-visible program completion through the `SVC_EOP` service.
