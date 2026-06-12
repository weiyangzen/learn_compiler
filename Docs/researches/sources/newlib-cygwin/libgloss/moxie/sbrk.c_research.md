# Research: sources/newlib-cygwin/libgloss/moxie/sbrk.c

## Purpose
This Moxie `_sbrk` grows the heap from linker symbol `_end` while checking against the current stack address.

## Important APIs/Data Structures
Important symbols: `_sbrk`. Data structures/macros: `RAMSIZE`.

## Control Flow
It initializes a static heap pointer, returns the old heap pointer, advances by the requested increment, and calls `_write` plus `abort` if the heap crosses the stack estimate.

## Dependencies
It depends on `_end`, `_write`, `abort`, and the current stack address.

## Integration Points
The Moxie make fragment places this object in `libsim.a`, `libqemu.a`, or both depending on whether the implementation is simulator-generic or QEMU-specific.

## Risks
The collision check is approximate and assumes a contiguous heap/stack layout.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Moxie `Makefile.inc` places related objects in `libsim.a` or `libqemu.a`, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
