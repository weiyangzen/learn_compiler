# Research: sources/newlib-cygwin/winsup/cygwin/lib/dll_main.cc

## Purpose

`sources/newlib-cygwin/winsup/cygwin/lib/dll_main.cc` provides the default Windows `DllMain` and forwards process/thread attach-detach notifications to weak user-overridable hooks.

## Important APIs/Data Structures

`DllMain`, `dll_process_attach`, `dll_process_detach`, `dll_thread_attach`, and `dll_thread_detach`.

## Control Flow

`DllMain` switches on the Windows reason code and calls the corresponding weak hook. It returns `TRUE` after process/thread attach and detach handling.

## Dependencies

Direct include dependencies are `winlean.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Risks cluster around ABI compatibility, errno/LastError mapping, pointer or buffer lifetime, thread cancellation or signal interruption, and preserving historical behavior expected by existing Cygwin binaries.

## Test/Build Signals

Build signals are successful C/C++ compilation and link of the Cygwin runtime/libc object containing `dll_main.cc`; runtime signals are focused tests of the exported functions and edge-case error paths.
