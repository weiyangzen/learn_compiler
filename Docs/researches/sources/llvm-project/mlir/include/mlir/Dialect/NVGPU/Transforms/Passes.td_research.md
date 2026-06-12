# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/Transforms/Passes.td

## Purpose
Defines the NVGPU pass catalog for generated pass declarations and documentation.

## Important APIs/data structures
The file defines `nvgpu-optimize-shared-memory` with constructor `mlir::nvgpu::createOptimizeSharedMemoryPass()`. It declares dependent dialects `memref::MemRefDialect` and `vector::VectorDialect`.

## Control flow
The pass definition is declarative. Runtime behavior is implemented by the constructor's pass source outside this file.

## Dependencies
Includes `mlir/Pass/PassBase.td` and depends on MemRef and Vector dialects for the pass body.

## Integration points
Generated declarations are included by `Passes.h`, and the pass invokes shared-memory bank-conflict optimization utilities declared in `Transforms.h`.

## Risks
The summary refers to shared memory memrefs and bank conflicts; pass correctness depends on recognizing only valid shared-memory accesses and preserving semantics of indexed memory operations.

## Test/build signals
TableGen pass generation, pass registration, and tests that show reduced bank conflicts or expected index permutation are key signals.
