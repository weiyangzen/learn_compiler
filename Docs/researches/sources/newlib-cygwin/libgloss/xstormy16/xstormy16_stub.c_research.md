# Research: sources/newlib-cygwin/libgloss/xstormy16/xstormy16_stub.c

## Purpose

This file implements the Xstormy16 EVA GDB remote debugging stub, including packet protocol handling, register/memory access, stepping, breakpoints, and UART transport.

## Important APIs/Data Structures

- Remote protocol buffers: `remcomBuffer[BUFMAX]` and packet helpers `getpacket`, `putPacket`, `putDebugChar`, `getDebugChar`.
- Register model: `struct regs`, global `registers`, `orig_registers`, and register constants including `FP`, `PSW`, and `SP`.
- Debug controls: breakpoint opcode `0x0006`, error-detect register flags, and UART register macros.
- Public hooks include `handle_exception`, `gdb_read`, `gdb_write`, and `uart_init`.

## Control Flow

The UART layer sends and receives remote serial bytes. Packet code parses GDB remote commands, validates checksums, reads/writes memory and registers, handles continue/step/kill-like commands, and manages breakpoint or single-step state. `handle_exception` is entered from `crt0_stub.s` with saved registers and returns after updating execution state.

## Dependencies

It depends on `crt0_stub.s` for trap entry/register save layout, EVA memory-mapped UART and error registers, and the GDB remote serial protocol.

## Integration Points

`Makefile.inc` links this file into `eva_stub.elf`; `eva_app.c` applications call the stub's fixed write/read jump slots.

## Risks

This is highly hardware- and protocol-sensitive. Buffer size is small, address validation must be correct to avoid bad memory accesses, and single-step/breakpoint state can corrupt user code if not restored.

## Test/Build Signals

Build signals are a linked `eva_stub.elf` and converted `eva_stub.hex`. Runtime validation requires connecting GDB, reading registers/memory, setting breakpoints, stepping, and using application console I/O.
