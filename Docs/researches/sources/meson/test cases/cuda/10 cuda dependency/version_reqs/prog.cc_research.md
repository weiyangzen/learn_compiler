# Research: sources/meson/test cases/cuda/10 cuda dependency/version_reqs/prog.cc

## Purpose
- This file provides C++ test code for Meson test case `10 cuda dependency` in the `cuda` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 29 lines, 749 bytes, content hash `4c9682a483`. Representative lines: `int cuda_devices(void) {` | `int result = 0;` | `cudaGetDeviceCount(&result);`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `cuda_devices`, `main`. macros None visible in this file. and types None visible in this file.

## Control Flow
- Compiled control flow is intentionally small: exported helper functions return fixed values or call related fixture functions; `main` functions validate linkage/runtime assumptions and use return codes as assertions.

## Dependencies
- Includes/imports visible in this file: `cuda_runtime.h`, `iostream`.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- CUDA tests depend on compiler/toolkit availability and host compiler compatibility.

## Test/Build Signals
- Return expressions such as `result`, `-1`, `0`. act as runtime pass/fail signals when linked into a test executable.
