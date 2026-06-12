# Research: sources/newlib-cygwin/winsup/cygwin/autoload.cc

## Purpose

`autoload.cc` implements Cygwin's lazy dynamic loading layer for selected Windows DLL exports. It emits x86_64 assembly trampolines that load a DLL and resolve a function on first call, then patch the function-address slot so subsequent calls jump directly to the target.

## Important APIs/Data Structures

- Macro family: `LoadDLLprime`, `LoadDLLfunc`, `LoadDLLfuncEx`, `LoadDLLfuncEx2`, and `LoadDLLfuncEx3`.
- Assembly helpers: `dll_func_load`, `dll_chain`, `_std_dll_init`, and `_wsock_init`.
- C helper structures: `struct dll_info`, `struct func_info`, and `union retchain`.
- Loader helpers: `dll_load`, `std_dll_init`, and `wsock_init`.
- Global state: `wsock_started`.
- Export list covers functions from DLLs such as `advapi32`, `authz`, `dnsapi`, `iphlpapi`, `kernel32`, `KernelBase`, `ntdll`, `wldap32`, `mpr`, `netapi32`, `ole32`, `psapi`, `secur32`, `shell32`, `gdi32`, `user32`, `userenv`, `winmm`, `ws2_32`, and `pdh`.

## Control Flow

Each `LoadDLLfunc*` invocation emits a named wrapper and metadata containing the DLL info pointer, optional-not-implemented flag, fallback error value, resolved function address slot, and function name.

On first call, the wrapper jumps through a slot initially pointing at local loader code. The loader calls `std_dll_init` through an assembly wrapper. `std_dll_init` serializes initialization with an interlocked field, loads the DLL using `dll_load`, retries transient `ERROR_NOACCESS` and `ERROR_DLL_INIT_FAILED` failures, preserves/restores the FPU environment around loading, and returns a `retchain` that drives `dll_chain`.

`dll_func_load` then calls `GetProcAddress`. On success, it stores the absolute function address into the wrapper's address slot and jumps back through the wrapper. On failure, the `noload` assembly path either returns the configured fallback value with `ERROR_PROC_NOT_FOUND` for optional functions, or calls `api_fatal`.

Winsock functions use a primed `ws2_32` block whose extra initializer is `wsock_init`. That initializer directly finds `WSAStartup`, calls it once for version 2.2, logs returned `WSADATA`, and then chains into ordinary function resolution.

## Dependencies

- Windows dynamic loading: `LoadLibraryW`, `GetProcAddress`, `SetLastError`, and system-directory path state.
- Cygwin fatal/debug helpers: `api_fatal`, `debug_printf`, and `yield`.
- Floating-point environment preservation through `<fenv.h>`.
- Winsock declarations from `<winsock2.h>`.
- x86_64-specific assembly ABI details and Cygwin's `.data_cygwin_nocopy` sections.

## Integration Points

- Provides runtime symbols named like the Windows APIs, plus `_win32_<name>` aliases, for other Cygwin code to call without explicitly loading DLLs.
- Uses `windows_system_directory` initialized by startup code to prefer full-path DLL loading and reduce DLL search-order risk.
- Optional functions allow newer Windows features to be probed without making older systems fatal.
- The `no_resolve_on_fork` macro parameter marks selected functions, especially multimedia functions, for fork-related resolution policy.

## Risks

- The implementation is architecture-specific; non-x86_64 targets are explicitly unimplemented in this file.
- Self-modifying/trampoline behavior depends on exact instruction layout and ABI stack conventions.
- Loader serialization uses spin/yield loops and must avoid recursion, especially for Winsock startup.
- Optional functions return small configured fallback values; callers must check availability or error status correctly.
- DLL load failures become `api_fatal` unless explicitly marked optional.

## Test/Build Signals

- Assembly must build cleanly for x86_64 with expected section names and exported symbols.
- Runtime smoke tests should call an autoloaded function twice and verify first-call loading plus second-call direct dispatch.
- Older-Windows compatibility tests should exercise optional APIs such as pseudo-console or `IsWow64Process2`.
- Winsock tests should confirm `WSAStartup` runs once before socket function calls and `wsock_started` is set.
