# Research: sources/llvm-project/orc-rt/include/orc-rt-c/Visibility.h

## Purpose
Defines the C ABI export annotation for ORC-RT C API functions.

## Important APIs/Data Structures
Defines `ORC_RT_C_ABI` as `__attribute__((visibility("default")))` when supported, otherwise as an empty macro.

## Control Flow
Preprocessor checks `__has_attribute(visibility)` and falls back when unavailable.

## Dependencies
Depends on compiler support for `__has_attribute`; no runtime dependencies.

## Integration Points
Used by C API declarations in `orc-rt-c/Error.h` and similar headers to mark functions for shared-library export.

## Risks
Windows DLL import/export is not handled here, unlike the C++ `Compiler.h` macros. Toolchains without visibility attributes get no explicit export annotation.

## Test/Build Signals
Shared-library symbol export tests or ABI checks should confirm functions annotated with `ORC_RT_C_ABI` are visible.
