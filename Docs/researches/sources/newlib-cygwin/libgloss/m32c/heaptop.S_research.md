# Research: sources/newlib-cygwin/libgloss/m32c/heaptop.S

## Purpose
M32C simulator helper returning the top of available heap memory. Renesas M32C/R8C/M16C libgloss support: startup, simulator syscall shims, linker-script generation, vector hooks, and sample runtime code.

## Important APIs/Data Structures
Primary functions/entry labels: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion. Local macros/constants: `SYS__set_heaptop`. Includes: `m32csys.h`.

## Control Flow
The file expands `S(heaptop)`, producing a global `_heaptop` label that stores the `SYS_heaptop` service number at the monitor syscall slot and returns with `rts`.

## Dependencies
Depends on `m32csys.h`, shared `syscall.h`, generated linker scripts, simulator-reserved RAM conventions, and M32C assembly syntax. Direct includes in this file are `m32csys.h`. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `m32c/Makefile.in` into `crt0.o`, `crtn.o`, `libsim.a`, `libm32cgloss.a`, installed headers, and generated scripts.

## Risks
Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The M32C makefile builds `libsim.a`, `libm32cgloss.a`, CRT objects, and generated linker scripts; sample/simulator runs are the practical signal.
