# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Transforms/SPIRVWebGPUTransforms.h

## Purpose
Declares SPIR-V rewrite pattern population utilities for preparing SPIR-V code for WebGPU/WGSL constraints.

## Important APIs/data structures
- `populateSPIRVExpandExtendedMultiplicationPatterns` expands extended multiplication/addition style ops into regular arithmetic.
- `populateSPIRVExpandNonFiniteArithmeticPatterns` expands `IsNan` and `IsInf` under fast-math assumptions that floating-point values are finite.

## Control flow
The WebGPU preparation pass creates a `RewritePatternSet`, calls these functions, and applies the patterns to replace unsupported operations before translation to WGSL-compatible SPIR-V/WGSL paths.

## Dependencies
Depends only on MLIR pattern matching declarations in this header; implementations depend on SPIR-V arithmetic ops.

## Integration points
Used by `spirv-webgpu-prepare` and any custom pipeline targeting WebGPU.

## Risks
The non-finite arithmetic expansion relies on fast-math assumptions. If input programs rely on NaN/Inf detection semantics, replacing those ops changes behavior.

## Test/build signals
Pattern tests should verify supported rewrites for extended multiplication/addition and `IsNan`/`IsInf`, including absence of unsupported ops after WebGPU preparation.
