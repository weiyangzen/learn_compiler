# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Transforms/SPIRVWebGPUTransforms.cpp

## Purpose
This file implements SPIR-V rewrites needed for WebGPU/WGSL-oriented lowering, especially expansion of operations not supported directly by WGSL.

## Important APIs/data structures
Public pattern population APIs are `populateSPIRVExpandExtendedMultiplicationPatterns` and `populateSPIRVExpandNonFiniteArithmeticPatterns`. Rewrite patterns include `ExpandSMulExtendedPattern`, `ExpandUMulExtendedPattern`, `ExpandAddCarryPattern`, `ExpandSubBorrowPattern`, `ExpandIsInfPattern`, and `ExpandIsNanPattern`. `WebGPUPreparePass` applies these pattern groups greedily.

## Control flow
Extended multiplication is lowered by splitting i32 values into 16-bit digits, multiplying and carrying through four result digits, then constructing low/high result components. Add-with-carry and subtract-with-borrow compute the arithmetic result and a flag via unsigned comparisons. `IsInf` and `IsNan` are replaced with false constants under a finite-value assumption.

## Dependencies
The file depends on SPIR-V ops, generated pass definitions, builtin attributes, locations, pattern rewriting, type utilities, LLVM array/STL helpers, and formatting.

## Integration points
This pass is part of SPIR-V transform pipelines targeting WebGPU, where certain SPIR-V extended arithmetic or non-finite tests must be expressed in more primitive operations.

## Risks
The arithmetic expansions assume 32-bit integer element types. Non-finite checks are lowered to false by assumption, which is semantically valid only for pipelines that guarantee finite values. The multiplication algorithm relies on later folding/CSE to simplify some paths.

## Test/build signals
Tests should verify scalar and vector i32 extended multiply, signed versus unsigned behavior, carry/borrow flag correctness, rejection of non-i32 operands, and exact false replacement for `IsInf`/`IsNan`.
