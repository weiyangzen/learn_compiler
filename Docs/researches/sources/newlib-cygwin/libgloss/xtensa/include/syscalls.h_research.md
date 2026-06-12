# Research: sources/newlib-cygwin/libgloss/xtensa/include/syscalls.h

## Purpose

This header defines Xtensa semihosting syscall numbers for OpenOCD and QEMU/simulator modes.

## Important APIs/Data Structures

- Include guard: `XTENSA_SIMCALL_H`.
- Under `OPENOCD_SEMIHOSTING`, defines ARM semihosting-style IDs plus `ESP_SEMIHOSTING_SYS_DRV_INFO` and `ADP_STOPPED_APPLICATION_EXIT`.
- Otherwise defines QEMU Xtensa syscall IDs and custom argv/memset IDs.

## Control Flow

The preprocessor selects the numeric namespace at compile time based on `OPENOCD_SEMIHOSTING`.

## Dependencies

It has no external dependencies and is included by `syscalls.c`, `sim-call.S`, `sim-vectors.S`, and simulator startup.

## Integration Points

The header is the ABI contract for both semihosting libraries built by `Makefile.inc`.

## Risks

Compiling with the wrong macro sends incompatible syscall IDs. `SYS_select_one` is defined twice in the QEMU branch.

## Test/Build Signals

Build validation should compile both OpenOCD and QEMU libraries. Runtime validation is successful semihosted open/write/exit and argv setup.
