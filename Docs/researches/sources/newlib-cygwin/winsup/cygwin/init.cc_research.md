# Research: sources/newlib-cygwin/winsup/cygwin/init.cc

## Purpose

`sources/newlib-cygwin/winsup/cygwin/init.cc` implements the Cygwin DLL entry hook and startup patching needed before normal runtime initialization.

## Important APIs/Data Structures

`dll_entry`, `threadfunc_fe`, `munge_threadfunc`, globals `_my_oldfunc`, `search_for`, `dll_finished_loading`, `alloca_dummy`, and external startup hooks `dll_crt0_0` and `_pei386_runtime_relocator`.

## Control Flow

`dll_entry` receives Windows DLL attach/detach notifications. On process attach it records the module handle, initializes low-level thread/TLS support, patches the Cygwin thread stub through `munge_threadfunc`, runs `dll_crt0_0`, and marks loading complete; the patched `threadfunc_fe` waits until DLL loading finishes before letting new threads enter the old thread function.

## Dependencies

Direct include dependencies are `winsup.h`, `cygtls.h`, `ntdll.h`, `shared_info.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

Risks cluster around ABI compatibility, errno/LastError mapping, pointer or buffer lifetime, thread cancellation or signal interruption, and preserving historical behavior expected by existing Cygwin binaries.

## Test/Build Signals

Build signals are successful C/C++ compilation and link of the Cygwin runtime/libc object containing `init.cc`; runtime signals are focused tests of the exported functions and edge-case error paths.
