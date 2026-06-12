# Research: sources/newlib-cygwin/libgloss/m32r/eit.h

## Purpose
M32R trap/EIT helper header declaring the `TRAP0` calling boundary. M32R libgloss support for simulator, Mon2000, UART/debug output, trap syscalls, and an embedded GDB remote stub.

## Important APIs/Data Structures
Key macros/constants: `TRAP0`. Includes: `reent.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Uses `syscall.h`, `eit.h`, trap assembly, Mon2000 trap #15 conventions, UART-mapped addresses, and GDB remote protocol helpers. Direct includes in this file are `reent.h`.

## Integration Points
Built by `m32r/Makefile.inc` into `crt0.o`, `libgloss.a`, `libmon.a`, monitor specs/scripts, and standalone debug objects. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly.

## Test/Build Signals
The M32R build should produce `libgloss.a`, `libmon.a`, `m32r-lib.o`, and `m32r-stub.o`; monitor/GDB sessions are key runtime signals.
