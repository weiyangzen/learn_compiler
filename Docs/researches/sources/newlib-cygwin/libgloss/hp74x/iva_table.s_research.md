# Research: sources/newlib-cygwin/libgloss/hp74x/iva_table.s

## Purpose
Implements the HP PA-RISC interruption-vector table and per-trap dispatch stubs for the debugger. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Primary functions/entry labels: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion. Local macros/constants: `HoldPtr`, `SavePtr`, `StrPtr`, `Count`, `Hold_Hold`, `Hold_Save`, `Hold_Str`, `Hold_Count`, `Hold_rp`. Includes: `diagnose.h`, `iva_table.h`.

## Control Flow
Assembly flow enters from a processor trap/vector, saves architectural state into the expected register area, dispatches through debugger or vector helper routines, then restores state or transfers to a continue/single-step path.

## Dependencies
Local HP PA-RISC monitor contracts dominate: PDC/IODC calls, `hppa-defs.h`, IVA/vector setup, linker symbols, and HP tool commands in the makefile. Direct includes in this file are `diagnose.h`, `iva_table.h`. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Integrated by the hp74x makefile into `crt0.o`, `hppa.o`, boot/test images, and the remote debugger path used by PA-RISC target firmware.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths. Debugger protocol and exception-vector code directly touches target memory/register state; packet parsing or vector mistakes can make debugging impossible.

## Test/Build Signals
The hp74x makefile has `test`, `checksum`, and `boot` targets that link `test`, produce a raw image, and manipulate an HP LIF volume.
