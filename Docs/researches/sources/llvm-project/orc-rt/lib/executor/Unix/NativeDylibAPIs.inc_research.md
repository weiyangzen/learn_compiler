# Research: sources/llvm-project/orc-rt/lib/executor/Unix/NativeDylibAPIs.inc

## Purpose
Provides Unix dynamic-library primitives included by `NativeDylibManager.cpp`.

## Important APIs and Data Structures
Important internal APIs are `hostOSLoadLibrary`, `hostOSUnloadLibrary`, and `hostOSLibraryLookup`, implemented with `dlopen`, `dlclose`, `dlsym`, and `dlerror`.

## Control Flow
Load opens a requested path and returns a handle or string error. Unload closes a handle and reports platform errors. Lookup resolves each requested symbol name from a live handle and returns address vectors or an error.

## Dependencies
Depends on ORC-RT `Error` and `<dlfcn.h>`. It is included only on supported Unix-like targets selected by the parent `.cpp`.

## Integration Points
Integrated by `NativeDylibManager` as its platform layer and indirectly by SPSCI wrappers/tests that load test dylibs.

## Risks
Risks include platform-specific symbol visibility, `dlerror` lifetime/message handling, differences between Linux and Apple loader semantics, and partial lookup behavior when one symbol fails.

## Test and Build Signals
Signals are NativeDylibManager tests that load a shared test library, look up one or more exported symbols, and exercise nonexistent library/symbol errors.
