# Research: sources/newlib-cygwin/libgloss/xstormy16/crt0_stub.s

## Purpose

This is the Xstormy16 startup and exception-vector file for the EVA GDB stub.

## Important APIs/Data Structures

- Defines CPU data at `.cpudata` and interrupt vectors in `.int_vec`.
- `_int_reset` sets a stub stack, clears BSS, initializes UART, enables traps, and enters a breakpoint loop.
- `_int_sys` saves registers to `registers`, switches to the stub stack, calls `handle_exception`, restores registers, and returns with `iret`.
- Provides jump slots for `gdb_write` and `gdb_read` at fixed addresses.

## Control Flow

Reset initializes the debugging environment rather than calling user `main`. System/illegal-instruction traps enter `_int_sys`, which snapshots CPU state, invokes the C remote protocol handler, then restores the possibly modified state.

## Dependencies

It depends on `xstormy16_stub.c` symbols such as `registers`, `handle_exception`, `uart_init`, `gdb_write`, and `gdb_read`.

## Integration Points

`Makefile.inc` links this with `xstormy16_stub.c` into `eva_stub.elf` and converts it to the downloadable hex stub.

## Risks

The fixed addresses and register save layout must match both the EVA board and C stub. Any mismatch breaks remote debugging or application calls into the stub.

## Test/Build Signals

Build signals are successful `eva_stub.elf` and `eva_stub.hex`. Runtime signals are UART initialization and GDB remote packets handled after a breakpoint trap.
