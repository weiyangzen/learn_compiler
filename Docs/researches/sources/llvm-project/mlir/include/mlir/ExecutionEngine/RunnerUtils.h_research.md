# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/RunnerUtils.h

## Purpose

`RunnerUtils.h` declares C++ runtime debugging utilities for printing and verifying MLIR vectors and memrefs during execution-engine tests and demos.

## Important APIs and Data Structures

Templates include metadata printers for dynamic/ranked/unranked memrefs, vector data printers, memref data printers, and `MemRefDataVerifier`. Exported C ABI functions print memref shapes/data for common element types and ranks, return nanosecond timing, and verify actual versus expected memrefs.

## Control Flow

JITed code calls `_mlir_ciface_*` print or verify functions. The helpers convert unranked/ranked descriptors to `DynamicMemRefType`, recursively print nested data using sizes/strides, or recursively compare values with exact integer/complex equality and relative error for floats.

## Dependencies

It depends on C assertions, math, complex numbers, iostream formatting, `CRunnerUtils.h`, `Float16bits.h`, and platform export attributes.

## Integration Points

This file is linked by runner utilities and MLIR execution tests using `vector.print`, memref print calls, or result verification callbacks.

## Risks

Output formatting is test-sensitive. Floating-point tolerances are fixed and may be inappropriate for some kernels. Shape verification compares rank, offset, sizes, and strides before data, so equivalent differently-strided views fail. This header is less retargetable than `CRunnerUtils.h` because it requires a C++ runtime.

## Test/Build Signals

Signals include runner utility compilation, golden-output tests for memref/vector printing, verifier tests for integer and floating-point data, rank-specific C interface tests, and timing symbol resolution tests.
