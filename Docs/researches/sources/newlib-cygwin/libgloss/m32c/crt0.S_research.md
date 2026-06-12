# Research: sources/newlib-cygwin/libgloss/m32c/crt0.S

## Purpose
Architecture startup assembly for this target family, responsible for reset/start entry, section initialization, and handoff to C runtime/main. Renesas M32C/R8C/M16C libgloss support: startup, simulator syscall shims, linker-script generation, vector hooks, and sample runtime code.

## Important APIs/Data Structures
Primary functions/entry labels: `_start`, `_m32c_run_preinit_array`, `_m32c_run_init_array`, `_m32c_run_fini_array`, `__m32c_init`, `__m32c_fini`, `_m32c_run_inilist`, `next_inilist`, `done_inilist`. Local macros/constants: `A16`, `A`, `W`, `ALIGN`, `A24`.

## Control Flow
Startup flow begins at the exported start symbol, initializes stack/data/BSS and constructor hooks as required, prepares `argc`/`argv`/`environ` where supported, calls `main`, and routes the return value to `exit` or `_exit`.

## Dependencies
Depends on `m32csys.h`, shared `syscall.h`, generated linker scripts, simulator-reserved RAM conventions, and M32C assembly syntax. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `m32c/Makefile.in` into `crt0.o`, `crtn.o`, `libsim.a`, `libm32cgloss.a`, installed headers, and generated scripts.

## Risks
Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The M32C makefile builds `libsim.a`, `libm32cgloss.a`, CRT objects, and generated linker scripts; sample/simulator runs are the practical signal.
