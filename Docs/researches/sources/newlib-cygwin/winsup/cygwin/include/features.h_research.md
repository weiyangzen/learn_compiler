# Research: sources/newlib-cygwin/winsup/cygwin/include/features.h

## Purpose
Provides the public feature-test include shim that pulls in Cygwin/Newlib cdefs and feature visibility macros.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants none declared. The header role is public C/POSIX compatibility include.

## Control Flow
At compile time, the include path enters through the `_FEATURES_H` guard; then imports `sys/cdefs.h`, `sys/features.h` before exposing local declarations; conditional blocks gate declarations on `_FEATURES_H`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `sys/cdefs.h`, `sys/features.h`.

## Integration Points
Integrates build-time feature selection and runtime ABI compatibility with Cygwin DLL loading, exported symbols, and version negotiation.

## Risks
feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present.
