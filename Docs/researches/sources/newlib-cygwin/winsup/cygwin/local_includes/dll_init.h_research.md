# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/dll_init.h

## Purpose

`dll_init.h` declares Cygwin's DLL/module initialization structures and loader bookkeeping. It tracks constructors, destructors, loaded modules, fork-reload behavior, forkable hardlinks, dependency ordering, PE metadata helpers, and C++ atexit/finalize entry points.

## Important APIs and Data Structures

- `per_module` copies constructor/destructor/data/BSS/main pointers from `per_process` and runs ctors/dtors.
- `dll_type` classifies modules as self, native, linked, dynamically loaded, or wildcard.
- `dll` records list links, per-module data, module handle, reference count, destructor state, type, dependencies, image size, preferred base, module names, file identity, forkable name, and NT path.
- `dll_list` manages the loaded-DLL list, forkable support, forkable directory/mutex state, dependency sorting, fork reload, loader-lock-safe buffers, lookup, allocation, detach, reservation, and cleanup.
- `pefile` exposes helpers for DOS/NT headers, optional headers, and image data directories.
- `dlls`, `dll_global_dtors()`, `__cxa_atexit()`, and `__cxa_finalize()` are external integration points.

## Control Flow

Startup initializes the global `dlls` list, tracks the main executable and Cygwin DLL, and runs module constructors. Dynamic load paths allocate `dll` records, populate dependencies, append them to the list, and run constructors. Fork paths reserve or reload address space, optionally create forkable hardlinks, and reload modules in dependency order. Exit and detach paths run destructors once and clean forkable artifacts.

## Dependencies

The header depends on Windows module, PE, handle, file-internal-information, NT path, and image-header types; Cygwin `per_process`, `muto`, and `cygwin_shared` state; and runtime support for C++ termination APIs.

## Integration Points

It integrates the Windows loader, Cygwin fork emulation, dlopen/dlclose behavior, C++ global constructors/destructors, dependency topological sorting, and hardlink-based forkable DLL naming.

## Risks

This code operates under loader-lock-sensitive conditions and uses a static NT path buffer explicitly limited to those contexts. Fork reload ordering and preferred-base reservation are fragile; mistakes can break fork in processes with DLLs. Destructor idempotence relies on `has_dtors`. Forkable hardlink cleanup must handle partial creation and shared-process chains.

## Test and Build Signals

Build signals include successful PE type and C++ runtime linkage. Runtime signals include constructors/destructors running exactly once, stable `dlopen`/`dlclose`, fork succeeding with loaded DLLs, correct dependency ordering, no stale forkable files or mutex leaks, and C++ `__cxa_atexit` finalization working at process exit.
