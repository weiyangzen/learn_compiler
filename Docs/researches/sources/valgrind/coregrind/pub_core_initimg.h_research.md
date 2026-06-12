# Research: sources/valgrind/coregrind/pub_core_initimg.h

## Purpose
Declares client image creation/finalization and OS-specific bundles used to map the executable, stack, environment, auxv, and initial guest state.

## Important APIs/Data Structures
Exports `VG_(ii_create_image)` and `VG_(ii_finalise_image)`. Defines `IICreateImageInfo` and `IIFinaliseImageInfo` variants for Linux/FreeBSD, Darwin, and Solaris.

## Control Flow
Startup gathers OS-specific inputs, calls `ii_create_image` to construct as much of the client image as possible, then calls `ii_finalise_image` just before running the root thread.

## Dependencies
Includes `pub_core_basics.h` and `libvex.h`.

## Integration Points
Bridges launcher/main startup, address-space manager, loader, client stack setup, auxv handling, and initial VEX guest register setup.

## Risks
The structs are OS-specific and contain arch-specific fields such as TOC, thread pointer, or Mach loader addresses. Wrong initialization breaks process startup.

## Test/Build Signals
Platform builds validate guarded layouts. Runtime tests should launch static/dynamic programs, inspect auxv/argv/env, and verify initial IP/SP and stack bounds.
