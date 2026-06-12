# Research: sources/newlib-cygwin/libgloss/moxie/stat.c

## Purpose
This Moxie `_stat` is an unsupported filesystem metadata stub.

## Important APIs/Data Structures
Important symbols: `_stat`. Data structures/macros: `struct stat`.

## Control Flow
It sets `errno` to `EIO` and returns `-1`.

## Dependencies
It includes `sys/stat.h`, `errno.h`, `glue.h`.

## Integration Points
The Moxie make fragment places this object in `libsim.a`, `libqemu.a`, or both depending on whether the implementation is simulator-generic or QEMU-specific.

## Risks
The implementation is minimal and target-hosted; callers expecting full OS behavior should check return values and errno.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Moxie `Makefile.inc` places related objects in `libsim.a` or `libqemu.a`, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
