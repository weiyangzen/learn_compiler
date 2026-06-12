# Research: sources/llvm-project/mlir/test/python/dialects/nvgpu.py

## Purpose
This file smoke-tests NVGPU dialect Python bindings for tensor map descriptor types and `nvgpu.ldmatrix` operation construction.

## Important APIs/data structures
Important APIs are `nvgpu.TensorMapDescriptorType.get`, enum classes `TensorMapSwizzleKind`, `TensorMapL2PromoKind`, `TensorMapOOBKind`, `TensorMapInterleaveKind`, and `nvgpu.LdMatrixOp`. The test uses memrefs in memory space `3` and vector result types.

## Control flow
The helper creates a fresh module for each test. `testTypes` constructs and prints a tensor-map descriptor type. `testSmoke` creates index constants, allocates a shared-memory memref, and emits an `nvgpu.ldmatrix` op with two indices, transpose false, and four tiles.

## Dependencies
The file depends on core MLIR IR, nvgpu, arith, and memref dialect bindings.

## Integration points
It confirms that NVGPU-specific enum attributes are accessible from Python and that the op builder accepts memref operands, index lists, boolean flags, and tile counts.

## Risks
The descriptor textual form is dense and enum spelling is exact. Memory-space attribute parsing and `LdMatrixOp` argument ordering are likely failure points if bindings change.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output includes the expected `!nvgpu.tensormap.descriptor` spelling and an `nvgpu.ldmatrix` op returning `vector<4x1xf32>`.
