# Research: sources/llvm-project/utils/bazel/llvm-project-overlay/llvm/include/llvm/Config/llvm-config.h

## Purpose
Provides Bazel's exported LLVM configuration header for macros that can appear in public LLVM and LLVM-C headers.

## Important APIs/data structures
Defines `LLVM_ENABLE_THREADS`, `LLVM_HAS_ATOMICS`, JIT event support toggles, `LLVM_FORCE_ENABLE_STATS`, `LLVM_UNREACHABLE_OPTIMIZE`, `LLVM_ENABLE_DIA_SDK`, `LLVM_ENABLE_TELEMETRY`, and debug-location tracking toggles while leaving triples, native target names, version fields, plugins, and export annotations to Bazel defines.

## Control flow
The file is a guarded macro list with no runtime code.  Comments mark values that Bazel should inject and optional features that remain undefined.

## Dependencies
Consumed by public LLVM headers and C headers.  Depends on Bazel rules to define host/target triples, native target symbols, version macros, and export annotation settings.

## Integration points
This is the exported side of the Bazel overlay configuration, included by `config.h` and public interfaces that cannot include package-private configuration.

## Risks
Leaving version macros undefined can be correct only if Bazel defines them consistently.  Public ABI and plugin/export behavior depend on these macros, so drift from CMake affects downstream users.

## Test/build signals
Bazel builds of LLVM libraries and clients using public headers are the build signal.  `--version`, plugin, telemetry, threading, and export-symbol tests validate key macro effects.
