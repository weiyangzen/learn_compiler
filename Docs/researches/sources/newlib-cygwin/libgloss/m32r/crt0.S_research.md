# Research: sources/newlib-cygwin/libgloss/m32r/crt0.S

## Purpose
Architecture startup assembly for this target family, responsible for reset/start entry, section initialization, and handoff to C runtime/main. M32R libgloss support for simulator, Mon2000, UART/debug output, trap syscalls, and an embedded GDB remote stub.

## Important APIs/Data Structures
Primary functions/entry labels: `_start`.

## Control Flow
Startup flow begins at the exported start symbol, initializes stack/data/BSS and constructor hooks as required, prepares `argc`/`argv`/`environ` where supported, calls `main`, and routes the return value to `exit` or `_exit`.

## Dependencies
Uses `syscall.h`, `eit.h`, trap assembly, Mon2000 trap #15 conventions, UART-mapped addresses, and GDB remote protocol helpers. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `m32r/Makefile.inc` into `crt0.o`, `libgloss.a`, `libmon.a`, monitor specs/scripts, and standalone debug objects.

## Risks
Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The M32R build should produce `libgloss.a`, `libmon.a`, `m32r-lib.o`, and `m32r-stub.o`; monitor/GDB sessions are key runtime signals.
