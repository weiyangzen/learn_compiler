# Research: sources/meson/test cases/cuda/5 threads/shared/kernels.h

## Purpose
- This file declares C/C++ interfaces or fixture data for Meson test case `5 threads` in the `cuda` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 87 lines, 2202 bytes, content hash `a1b585a2b3`. Representative lines: `/* Include Guard */` | `/**` | `* Includes`.

## Important APIs/Data Structures
- Compilation-facing symbols include functions `run_tests`. macros `SHARED_KERNELS_H`, `TAG_ATTRIBUTE_EXPORT`, `TAG_ATTRIBUTE_IMPORT`, `TAG_ATTRIBUTE_HIDDEN`, `TAG_PUBLIC`, `TAG_HIDDEN`, `TAG_STATIC`. and types None visible in this file.

## Control Flow
- This file is consumed at compile/link time as declarations or helper implementation; control flow is limited to included function bodies and compile-time preprocessing.

## Dependencies
- Includes/imports visible in this file: `cuda_runtime.h`.

## Integration Points
- Integrates through Meson targets in the same fixture directory: it may be compiled into an executable, static library, shared library, generated source consumer, or header include check.

## Risks
- CUDA tests depend on compiler/toolkit availability and host compiler compatibility.
- Link order and language selection are sensitive to compiler drivers and static/shared variants.

## Test/Build Signals
- Successful inclusion is itself a build signal for header visibility and dependency propagation.
