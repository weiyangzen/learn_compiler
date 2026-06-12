# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/dynamic_l0/L0DynWrapper.cpp

## Purpose
This file implements the dlopen-based Level Zero loader wrapper used when the plugin is not linked directly against `ze_loader`. It resolves all Level Zero core and Sysman symbols needed by the plugin at runtime.

## Important APIs/Data Structures
The file uses `DLWRAP_INITIALIZE`, `DLWRAP`, `DLWRAP_INTERNAL`, and `DLWRAP_FINALIZE` from `DLWrap.h` to generate symbol-pointer storage and forwarding functions. `loadLevelZero()` owns the symbol-resolution sequence. The wrapper resolves APIs such as `zeDriverGet`, `zeDeviceGet`, module, command-list, memory, event, kernel, fence, and Sysman memory functions.

## Control Flow
Most wrapped functions are declared through macros. The public `zeInit` wrapper is special: it calls `loadLevelZero()` before forwarding to `dlwrap_zeInit`. `loadLevelZero()` attempts to open `ze_loader.dll` on Windows or `libze_loader.so` on other platforms, then on non-Windows retries with a major-version suffix based on the required loader version. It validates the library handle, iterates over the dlwrap symbol table, resolves each symbol, stores the function pointer, and returns success only after every required symbol is present.

## Dependencies
Dependencies include the local or system `level_zero/ze_api.h` and `zes_api.h`, LLVM `DynamicLibrary`, `DLWrap.h`, and shared debug logging. The minimum loader compatibility note is tied to `zeCommandListHostSynchronize`, listed as requiring loader 1.10.0/API 1.6.0.

## Integration Points
`level_zero/CMakeLists.txt` adds this file when direct `ze_loader` linkage is unavailable or disabled. The rest of the Level Zero plugin can call Level Zero API names normally; those names are backed by the dynamically resolved wrappers.

## Risks
Loading is all-or-nothing: any missing symbol causes `zeInit` to return `ZE_RESULT_ERROR_UNKNOWN`, even if the current runtime path would not use that symbol. The required symbol list must stay synchronized with plugin code and the local subset headers. The dynamic library handle is intentionally permanent; there is no unload path. Error reporting is debug-log oriented, so user-visible diagnostics may be sparse without debug output.

## Test/Build Signals
Build signals include successful compilation in dlopen mode against `dynamic_l0` headers. Runtime signals are debug messages showing library attempts, symbol bindings, and `zeInit` forwarding. Tests should cover missing-loader behavior, versioned `.so` fallback on Linux, and failure when a required symbol cannot be resolved.
