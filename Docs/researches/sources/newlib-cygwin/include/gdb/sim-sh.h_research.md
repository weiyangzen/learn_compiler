# Research: sources/newlib-cygwin/include/gdb/sim-sh.h

## Purpose
Defines SuperH and SH64 simulator register numbering and register-count constants for GDB integration.

## Important APIs/Data Structures
The primary enum covers SH general registers, PC, PR, GBR, VBR, MACH/MACL, SR, FPUL/FPSCR, floating registers, banked registers, XF registers, SGR/DBR, DSP registers, and later bank/TBR/IBN/IBCR registers. SH64 constants define key register offsets such as SP, PC, SR, SSR, SPC, TR0, FPCSR, and FR0. Count constants describe total architectural, general, target, and floating registers for SH64.

## Control Flow
There is no local runtime flow. GDB and simulators pass enum values into register fetch/store calls and use count constants for register-cache sizing.

## Dependencies
Only C/C++ linkage guards.

## Integration Points
Used by SH/SH64 simulator implementations, GDB architecture code, floating-point/DSP register display, and banked-register handling.

## Risks
The enum spans multiple SH variants; consumers must not expose registers unsupported by the active CPU. Reserved gaps and variant-specific counts must be respected.

## Test/Build Signals
Signals include SH simulator builds, register access tests for base, FPU, banked, DSP, and SH64 registers, plus stepping tests that validate PC/PR/SR behavior.
