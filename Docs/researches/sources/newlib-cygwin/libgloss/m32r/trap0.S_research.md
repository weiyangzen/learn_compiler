# Research: sources/newlib-cygwin/libgloss/m32r/trap0.S

## Purpose
M32R trap #0 syscall veneer that writes returned errno and returns the monitor result. M32R libgloss support for simulator, Mon2000, UART/debug output, trap syscalls, and an embedded GDB remote stub.

## Important APIs/Data Structures
Primary functions/entry labels: `__trap0`.

## Control Flow
The veneer executes `trap #0`, tests the monitor-provided errno register, stores errno through the reentrancy pointer when nonzero, and jumps back through the link register.

## Dependencies
Uses `syscall.h`, `eit.h`, trap assembly, Mon2000 trap #15 conventions, UART-mapped addresses, and GDB remote protocol helpers. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `m32r/Makefile.inc` into `crt0.o`, `libgloss.a`, `libmon.a`, monitor specs/scripts, and standalone debug objects.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The M32R build should produce `libgloss.a`, `libmon.a`, `m32r-lib.o`, and `m32r-stub.o`; monitor/GDB sessions are key runtime signals.
