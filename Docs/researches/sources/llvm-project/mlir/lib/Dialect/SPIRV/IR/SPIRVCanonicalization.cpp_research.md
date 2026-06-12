# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVCanonicalization.cpp

## Purpose
This file defines canonicalization patterns and folders for MLIR SPIR-V operations. It combines TableGen-generated rewrites from `SPIRVCanonicalization.inc` with hand-written canonicalizers for access chains, extended arithmetic, unsigned modulo chains, bitcasts, composites, arithmetic/logical/bitwise ops, comparisons, shifts, selects, and `spirv.mlir.selection`.

## Important APIs/data structures
Key local helpers are `getScalarOrSplatBoolAttr`, `extractCompositeElement`, and `isDivZeroOrOverflow`. Pattern classes include `CombineChainedAccessChain`, `ArithmeticExtendedBinaryFold`, `MulExtendedFold`, `UModSimplification`, `UMulExtendedOpXOne`, and `ConvertSelectionOpToSelect`. The file implements many `OpFoldResult <Op>::fold(FoldAdaptor)` methods and `getCanonicalizationPatterns` hooks for selected ops.

## Control Flow
The file first includes generated canonicalizers, then registers hand-written rewrite patterns per op. Folding paths usually check simple algebraic identities before attempting constant folding through MLIR common folder helpers. Arithmetic folders explicitly bail out on SPIR-V undefined behavior cases, including signed divide overflow, division by zero, and shifts greater than or equal to bit width. The `spirv.mlir.selection` rewrite validates a four-block selection shape, extracts the two stored values, creates a `spirv.SelectOp`, stores its result to the common pointer, and erases the selection region.

## Dependencies
It depends on `SPIRVOps.h`, `SPIRVTypes.h`, MLIR common folders, pattern matching/rewrite APIs, and `ub` dialect headers for poison-aware constants through included dialect definitions. Generated pattern classes come from `SPIRVCanonicalization.inc`, which is produced from the companion TableGen file.

## Integration Points
The implemented `fold` methods are invoked by MLIR canonicalization/folding infrastructure. `getCanonicalizationPatterns` methods attach patterns to specific SPIR-V ops. The generated logical-not and clamp patterns are shared with GLSL canonicalization code through the same generated include.

## Risks
Canonicalization is semantics-sensitive because SPIR-V has explicit undefined behavior for some integer operations. Incorrect folding around division, remainder, or shift edge cases would silently change IR. `ConvertSelectionOpToSelect` only supports scalar/vector select value types, preserves store attributes from the true branch, and relies on exact region layout, so changes to structured-control-flow representation need matching updates.

## Test/build signals
Build requires the generated `SPIRVCanonicalization.inc`. Useful tests are MLIR canonicalizer tests covering constants, vector splats, chained access chains, arithmetic edge cases, selection-to-select rewrites, and no-fold cases for undefined behavior. Failures should appear as canonicalizer output mismatches or verifier errors after rewrites.
