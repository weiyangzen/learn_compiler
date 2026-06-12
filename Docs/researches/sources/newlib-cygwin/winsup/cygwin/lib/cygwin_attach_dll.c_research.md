# Research: sources/newlib-cygwin/winsup/cygwin/lib/cygwin_attach_dll.c

## Purpose

`sources/newlib-cygwin/winsup/cygwin/lib/cygwin_attach_dll.c` attaches a dynamically loaded DLL to the Cygwin runtime by constructing a `per_process` record and invoking the common CRT0 path.

## Important APIs/Data Structures

`cygwin_attach_dll`, static `NO_COPY per_process dll_data`, `_cygwin_crt0_common`, `time`, and caller-supplied `MainFunc`.

## Control Flow

`cygwin_attach_dll` stamps a static `per_process` block with the current time and passes it with the DLL main function to `_cygwin_crt0_common`, which completes runtime registration.

## Dependencies

Direct include dependencies are `winlean.h`, `time.h`, `sys/cygwin.h`, `crt0.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Risks cluster around ABI compatibility, errno/LastError mapping, pointer or buffer lifetime, thread cancellation or signal interruption, and preserving historical behavior expected by existing Cygwin binaries.

## Test/Build Signals

Build signals are successful C/C++ compilation and link of the Cygwin runtime/libc object containing `cygwin_attach_dll.c`; runtime signals are focused tests of the exported functions and edge-case error paths.
