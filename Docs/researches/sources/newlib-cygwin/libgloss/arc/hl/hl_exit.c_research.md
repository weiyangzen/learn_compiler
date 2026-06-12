# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_exit.c

## Purpose

`hl_exit.c` reports ARC hostlink program return codes and halts the target.

## Important APIs and Data Structures

Important APIs are `_hl_retcode(int32_t ret)` and `_exit(int ret)`. It sends `HL_SYSCALL_RETCODE` and references `_exit_halt` from startup assembly.

## Control Flow

`_exit` first attempts to send the process return code to the host through `_hl_retcode`, then calls `_exit_halt(ret)` and never returns.

## Dependencies

It depends on stdint, unistd, `hl_toolchain.h`, `hl_api.h`, and the startup object providing `_exit_halt`.

## Integration Points

This file connects libc termination to hostlink result reporting and the architecture-level halt loop.

## Risks

If hostlink communication fails, the target still halts, but the host may not receive the intended return code. The `_exit_halt` prototype must match ARC or ARC64 startup.

## Test and Build Signals

Build signals are resolved `_exit` and `_exit_halt`. Runtime signals include host-visible return codes and a halted target after exit.
