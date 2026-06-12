# Research: sources/newlib-cygwin/libgloss/m32c/m32csys.h

## Purpose
M32C syscall assembly macro header that turns tiny `.S` files into simulator monitor service wrappers. Renesas M32C/R8C/M16C libgloss support: startup, simulator syscall shims, linker-script generation, vector hooks, and sample runtime code.

## Important APIs/Data Structures
Key macros/constants: `POUND`, `SYSCALL`, `SYS__exit`, `S`. Syscall number definitions include `SYS__exit`. Includes: `syscall.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on `m32csys.h`, shared `syscall.h`, generated linker scripts, simulator-reserved RAM conventions, and M32C assembly syntax. Direct includes in this file are `syscall.h`.

## Integration Points
Built by `m32c/Makefile.in` into `crt0.o`, `crtn.o`, `libsim.a`, `libm32cgloss.a`, installed headers, and generated scripts. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The M32C makefile builds `libsim.a`, `libm32cgloss.a`, CRT objects, and generated linker scripts; sample/simulator runs are the practical signal.
