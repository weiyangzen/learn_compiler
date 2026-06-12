# Research: sources/llvm-project/utils/bazel/llvm_configs/llvm-config.h.cmake

## Purpose
CMake template for exported LLVM configuration macros that are safe for public LLVM and LLVM-C headers.

## Important APIs/data structures
Defines target and host triples, native target initializer names, threading/atomic support, version numbers and string, optional dependencies such as z3/curl/httplib/zlib/zstd/tflite, shared-library/export settings, plugins, telemetry, DIA SDK, IO sandboxing, and debug-location tracking toggles.

## Control flow
CMake resolves `#cmakedefine`, `#cmakedefine01`, and direct `#define` substitutions into a guarded public header.  Native target initializer macros are synthesized from `LLVM_NATIVE_ARCH`.

## Dependencies
Depends on LLVM CMake variables and feature checks.  Public users include this header, so generated macros must not conflict with project-local private config macros.

## Integration points
Feeds LLVM public headers, C APIs, tools, and clients that need version, target, threading, plugin, and optional dependency information.

## Risks
Incorrect version or target macros can break client feature detection and native target initialization.  Export annotation and shared-library toggles directly affect ABI visibility.

## Test/build signals
CMake-generated header inspection, public-header client compilation, `llvm-config`/tool version output, plugin/shared-library builds, and optional dependency tests validate this template.
