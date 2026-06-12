# Research: sources/newlib-cygwin/libgloss/m32r/sbrk.c

## Purpose
Provides the m32r heap-growth wrapper, matching newlib's expected exported symbol while translating to that target's monitor, trap, or fallback behavior. M32R libgloss support for simulator, Mon2000, UART/debug output, trap syscalls, and an embedded GDB remote stub.

## Important APIs/Data Structures
Primary functions/entry labels: `_sbrk`. Includes: `sys/types.h`, `sys/stat.h`, `syscall.h`, `eit.h`, `stdlib.h`.

## Control Flow
Control flow is intentionally narrow: the exported libc syscall symbol is entered, applies target-specific constants or minimal validation, invokes the monitor/trap/fallback behavior, and returns the target ABI result.

## Dependencies
Uses `syscall.h`, `eit.h`, trap assembly, Mon2000 trap #15 conventions, UART-mapped addresses, and GDB remote protocol helpers. Direct includes in this file are `sys/types.h`, `sys/stat.h`, `syscall.h`, `eit.h`, `stdlib.h`.

## Integration Points
Built by `m32r/Makefile.inc` into `crt0.o`, `libgloss.a`, `libmon.a`, monitor specs/scripts, and standalone debug objects. This file specifically satisfies the newlib `sbrk` syscall surface for that target or fallback library.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The M32R build should produce `libgloss.a`, `libmon.a`, `m32r-lib.o`, and `m32r-stub.o`; monitor/GDB sessions are key runtime signals.
