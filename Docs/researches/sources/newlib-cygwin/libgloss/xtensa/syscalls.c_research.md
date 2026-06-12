# Research: sources/newlib-cygwin/libgloss/xtensa/syscalls.c

## Purpose

This file implements Xtensa low-level syscalls for UART-only board mode and QEMU/OpenOCD semihosting modes.

## Important APIs/Data Structures

- Semihosting helper `__semihosting_call` uses either OpenOCD `break 1, 14` with an argument block or QEMU `__sim_call`.
- Public weak syscalls include `_exit`, `_open`, `_lseek`, `_close`, `_write`, and, in non-semihosting mode, `__getreent`, `_fstat`, `_read`, `_getpid`, `_kill`, `_sbrk`, and `pthread_setcancelstate`.
- Non-semihosting `_write` sends stdout/stderr bytes through `board_uart_write_char`.

## Control Flow

Compile-time macros select behavior. With semihosting, wrappers forward IDs and arguments to the host. Without semihosting, `_exit` spins, `_write` uses UART for stdout/stderr, file/process calls mostly fail, `_fstat` reports character devices for stdio, and `_sbrk` advances from linker symbol `end`.

## Dependencies

It depends on `<unistd.h>`, `<syscalls.h>`, `<sys/stat.h>`, and `<soc/uart.h>`, plus `__sim_call` or OpenOCD break support when semihosting is enabled.

## Integration Points

`Makefile.inc` compiles this source into three variants: board UART `libgloss.a`, QEMU `libsys_qemu.a`, and OpenOCD `libsys_openocd.a`.

## Risks

Weak symbols can be overridden, but default behavior is sparse. Non-semihosting `_sbrk` lacks stack collision checks. OpenOCD write return values need conversion from bytes-not-written.

## Test/Build Signals

Build signals are successful compilation under all three macro configurations. Runtime tests should cover UART stdout, semihosted file write/open, `_sbrk` allocation, and `_exit` behavior.
