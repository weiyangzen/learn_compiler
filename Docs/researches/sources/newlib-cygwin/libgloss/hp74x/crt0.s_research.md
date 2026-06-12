# Research: sources/newlib-cygwin/libgloss/hp74x/crt0.s

## Purpose
HP PA-RISC startup object that initializes data/bss, calls `main`, and provides a fallback `_exit` spin path. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Primary functions/entry labels: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion. Local macros/constants: `IMM`, `imm`.

## Control Flow
Startup flow begins at the exported start symbol, initializes stack/data/BSS and constructor hooks as required, prepares `argc`/`argv`/`environ` where supported, calls `main`, and routes the return value to `exit` or `_exit`.

## Dependencies
Local HP PA-RISC monitor contracts dominate: PDC/IODC calls, `hppa-defs.h`, IVA/vector setup, linker symbols, and HP tool commands in the makefile. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Integrated by the hp74x makefile into `crt0.o`, `hppa.o`, boot/test images, and the remote debugger path used by PA-RISC target firmware.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The hp74x makefile has `test`, `checksum`, and `boot` targets that link `test`, produce a raw image, and manipulate an HP LIF volume.
