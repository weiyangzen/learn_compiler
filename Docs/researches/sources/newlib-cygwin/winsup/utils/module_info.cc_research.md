# Research: sources/newlib-cygwin/winsup/utils/module_info.cc

## Purpose
`module_info.cc` provides a helper for resolving the full path of a module loaded in another process by matching a module base address. It is written for dumper-style process inspection.

## Important APIs/Data Structures
- `psapi_get_module_name(HANDLE hProcess, LPVOID BaseAddress)` is the only exported function in this file.
- It uses `MODULEINFO`, `HMODULE` arrays, and PSAPI functions to enumerate and inspect process modules.

## Control Flow
The function first calls `EnumProcessModules` with a one-module buffer to discover the required buffer size, allocates that buffer, enumerates modules again, then loops over them. For each module it calls `GetModuleInformation` and `GetModuleFileNameExA`; when `mi.lpBaseOfDll` equals the requested base address it returns a duplicated module path. Any failure returns NULL.

## Dependencies
The file depends on Win32 and PSAPI with `PSAPI_VERSION 1`. Callers must pass a process handle with sufficient query/read rights.

## Integration Points
The function is a helper-style API rather than a standalone command: callers provide a process handle and module base address, and the function returns an allocated module path.

## Risks
The function returns allocated memory that the caller must free. It uses ANSI `GetModuleFileNameExA`, so paths outside the active code page may be lossy. Module lists can change while enumerating a live process, causing failure or stale results.

## Test/Build Signals
Source-visible build signals are the `<windows.h>` and `<psapi.h>` includes with `PSAPI_VERSION 1`. Runtime validation should inspect a process with known loaded DLLs and verify that a base address from module enumeration resolves to the expected path.
