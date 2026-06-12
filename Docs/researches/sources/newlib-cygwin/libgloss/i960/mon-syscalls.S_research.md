# Research: sources/newlib-cygwin/libgloss/i960/mon-syscalls.S

## Purpose
i960 assembly syscall veneers that load mon960 service numbers and issue `calls` through `g13`. Intel i960 mon960 runtime support: crt0 registration, simulator/monitor syscall veneers, and simple libc glue.

## Important APIs/Data Structures
Primary functions/entry labels: `_exit`, `_sys_open`, `_sys_read`, `_sys_write`, `_sys_lseek`, `_sys_close`. Includes: `asm.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on mon960 syscall numbers, `asm.h` entry macros, monitor `calls` conventions, and linker-provided heap end symbols. Direct includes in this file are `asm.h`. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `i960/Makefile.inc` into `crt0.o`, `mon960.ld`, and `libmon960.a` for i960 monitor/simulator targets.

## Risks
Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The i960 build should produce `crt0.o` and `libmon960.a`; monitor smoke tests are read/write/open/close/lseek calls through mon960 veneers.
