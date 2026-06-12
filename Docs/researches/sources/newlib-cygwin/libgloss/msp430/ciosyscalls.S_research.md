# Research: sources/newlib-cygwin/libgloss/msp430/ciosyscalls.S

## Purpose
This MSP430 real-hardware fallback supplies weak syscall stubs for targets where simulator CIO/syscall interception is unavailable.

## Important APIs/Data Structures
Important symbols: `\name1`, `\name2`. Macros/constants: `ENOSYS`, `SC`. Weak symbols: `\name1`, `\name2`.

## Control Flow
Macros emit weak functions; most set `errno` to `ENOSYS` through `__errno` and return `-1`, while `_exit` loops forever, `isatty` returns true, and `getpid` returns `42`.

## Dependencies
It depends on `../syscall.h`, `memmodel.h`, and the MSP430 helper macros for calls and returns.

## Integration Points
It lets firmware link on hardware even when host-backed file operations cannot be performed.

## Risks
Most operations are deliberate failures; applications must tolerate `ENOSYS` or provide stronger board-specific replacements.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MSP430 `Makefile.inc`/CRT ordering should assemble this with the selected memory model, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
