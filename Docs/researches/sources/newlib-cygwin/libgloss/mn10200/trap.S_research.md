# Research: sources/newlib-cygwin/libgloss/mn10200/trap.S

## Purpose
This mn10200 assembly file implements the low-level trap bridge used by C syscall wrappers.

## Important APIs/Data Structures
Important symbols: `___trap0`, `noerr`. Macros/constants: none visible in this file. Weak symbols: none visible in this file.

## Control Flow
`__trap0` preserves the required registers/frame state, executes the target syscall/trap instruction, records an error value when the return convention indicates failure, and returns to the caller.

## Dependencies
It depends on the target simulator syscall instruction, the `errno` storage symbol, and the calling convention for passing syscall number and arguments.

## Integration Points
C files include `trap.h` and call `TRAP0`, which resolves to this assembly routine at link time.

## Risks
A mismatch in error-return convention or register preservation breaks every syscall wrapper that uses `TRAP0`.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that architecture `Makefile.inc` lists the companion CRT/syscall objects for the eval/sim libraries, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
