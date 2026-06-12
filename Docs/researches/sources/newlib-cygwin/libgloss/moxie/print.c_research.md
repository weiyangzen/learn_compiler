# Research: sources/newlib-cygwin/libgloss/moxie/print.c

## Purpose
This Moxie file implements ``_print`` for the Moxie libgloss support libraries.

## Important APIs/Data Structures
Important symbols: `_print`. Data structures/macros: none visible in this file.

## Control Flow
It emits a NUL-terminated string one byte at a time through `write` or the low-level output path used in the file.

## Dependencies
It includes `glue.h`.

## Integration Points
The Moxie make fragment places this object in `libsim.a`, `libqemu.a`, or both depending on whether the implementation is simulator-generic or QEMU-specific.

## Risks
The implementation is minimal and target-hosted; callers expecting full OS behavior should check return values and errno.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Moxie `Makefile.inc` places related objects in `libsim.a` or `libqemu.a`, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
