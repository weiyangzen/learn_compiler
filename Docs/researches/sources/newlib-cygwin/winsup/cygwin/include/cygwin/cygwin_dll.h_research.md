# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/cygwin_dll.h

## Purpose
Provides helper macros and prototypes for Cygwin-aware DLL entry points that must attach and detach from the Cygwin runtime around Windows `DllMain` callbacks.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `__CYGWIN_CYGWIN_DLL_H__`, `CDECL_BEGIN`, `CDECL_END`, `DECLARE_CYGWIN_DLL(Entry)`. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations.

## Control Flow
At compile time, the include path enters through the `__CYGWIN_CYGWIN_DLL_H__` guard; then imports `windows.h` before exposing local declarations; conditional blocks gate declarations on `__CYGWIN_CYGWIN_DLL_H__`, `__cplusplus`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `windows.h`; Cygwin runtime headers and Newlib type definitions; Windows API types from `windows.h`.

## Integration Points
Integrates build-time feature selection and runtime ABI compatibility with Cygwin DLL loading, exported symbols, and version negotiation.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
