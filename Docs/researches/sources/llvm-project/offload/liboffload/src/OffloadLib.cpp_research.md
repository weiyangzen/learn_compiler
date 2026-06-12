# Research: sources/llvm-project/offload/liboffload/src/OffloadLib.cpp

## Purpose
This file is the thin C ABI entry-point unit for liboffload. It defines global storage used by wrappers and includes generated declarations and entry point implementations.

## Important APIs/Data Structures
`errorStrs()` returns a process-global `llvm::StringSet<>` for interned error messages. `errors()` returns a process-global `ErrSetT` for stable `ol_error_struct_t` pointers. `currentCodeLocation()` returns a thread-local `ol_code_location_t *`. The file includes `OffloadImplFuncDecls.inc` in `llvm::offload` and `OffloadEntryPoints.inc` at file scope.

## Control Flow
Runtime calls enter generated functions from `OffloadEntryPoints.inc`. Those wrappers have visibility/export behavior from generation, call `_impl` declarations pulled from `OffloadImplFuncDecls.inc`, and use the shared error machinery from `OffloadImpl.hpp`.

## Dependencies
The file depends on `OffloadImpl.hpp`, generated `OffloadAPI.h`, generated `OffloadPrint.hpp`, LLVM raw streams, and generated include files from the liboffload API build.

## Integration Points
It connects the TableGen API descriptions to `OffloadImpl.cpp` without hand-writing each exported wrapper. It also provides the storage backing the error conversion helper declared in `OffloadImpl.hpp`.

## Risks
Generated includes are mandatory; missing or stale generation will break the library build. Global error storage intentionally persists for process lifetime. Thread-local code location state must be set and consumed consistently by generated wrappers.

## Test/Build Signals
The main build signal is successful generation and inclusion of `OffloadImplFuncDecls.inc` and `OffloadEntryPoints.inc`. ABI tests should verify exported functions are present, wrappers call implementations, error pointers remain stable, and thread-local code-location state does not bleed between threads.
