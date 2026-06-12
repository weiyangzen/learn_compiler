# Research: sources/newlib-cygwin/libgloss/xtensa/sim-call.S

## Purpose

`sim-call.S` exposes a callable Xtensa QEMU simulator semihosting trampoline.

## Important APIs/Data Structures

- Exported function: `__sim_call`.
- Executes `simcall`.
- Returns with `retw`.

## Control Flow

C code places the syscall id and arguments according to the Xtensa ABI, calls `__sim_call`, the assembly executes the simulator instruction, and returns the result in the ABI return register.

## Dependencies

It depends on the assembler recognizing `simcall` and on the simulator implementing that instruction.

## Integration Points

`syscalls.c` uses `__sim_call` in the QEMU semihosting path.

## Risks

This file is only useful for simulator semihosting; hardware or OpenOCD paths use different mechanisms.

## Test/Build Signals

Runtime signal is any QEMU semihosted syscall returning through `__sim_call`.
