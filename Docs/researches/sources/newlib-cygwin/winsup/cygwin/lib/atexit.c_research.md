# Research: sources/newlib-cygwin/winsup/cygwin/lib/atexit.c

## Purpose

`sources/newlib-cygwin/winsup/cygwin/lib/atexit.c` implements `atexit` by forwarding registrations to the Cygwin DLL through `cygwin_internal`.

## Important APIs/Data Structures

`atexit(void (*)(void))`, `cygwin_internal(CW_ATEXIT, ...)`, `GetModuleHandleA`, and a fallback registration path for the main executable.

## Control Flow

`atexit` determines the current module handle and registers the callback with the Cygwin DLL via `cygwin_internal(CW_ATEXIT, ...)`, allowing DLL-specific termination ordering instead of a flat C library list.

## Dependencies

Direct include dependencies are `stddef.h`, `sys/cygwin.h`, `windows.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Risks cluster around ABI compatibility, errno/LastError mapping, pointer or buffer lifetime, thread cancellation or signal interruption, and preserving historical behavior expected by existing Cygwin binaries.

## Test/Build Signals

Build signals are successful C/C++ compilation and link of the Cygwin runtime/libc object containing `atexit.c`; runtime signals are focused tests of the exported functions and edge-case error paths.
