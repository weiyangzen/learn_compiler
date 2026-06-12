# Research: sources/llvm-project/mlir/lib/Dialect/ArmNeon/Transforms/LowerContractToNeonPatterns.cpp

## Purpose
This file lowers eligible `vector.contract` operations to ArmNeon matrix multiply-accumulate operations for FEAT_I8MM and BFMMLA.

## Important APIs/data structures
Core classes are `VectorContractRewriter`, `VectorContractRewriterI8MM`, `VectorContractRewriterBFMMLA`, `LowerContractionToNeonI8MMPattern`, and `LowerContractionToNeonBFMMLAPattern`. Helper APIs include `getExtOperand`, `extendSmallIntVector`, `StaticTileOffsetRange`, and ArmNeon ops such as `SmmlaOp`, `UmmlaOp`, `UsmmlaOp`, and `BfmmlaOp`.

## Control Flow
Common matching checks matrix-multiplication iterator forms, operand ranks, non-scalable vectors, and compatible M/N/K dimensions. I8MM matching accepts signed, unsigned, and mixed iN-to-i32 extensions for N no greater than 8, extends smaller inputs to i8, and chooses the correct MMLA operation and operand order. BFMMLA matching requires bf16 inputs and f32 output. Lowering tiles the contraction into supported sub-tile shapes, extracts operand slices according to indexing maps, handles vector-matrix cases by expanding rows, shape-casts to ArmNeon 1-D operand forms, emits MMLA ops, reshapes results, and inserts tiled results into the final vector.

## Dependencies
Dependencies include Arith IR, ArmNeon dialect and transforms headers, Func IR, indexing utilities, Vector IR, affine maps, and pattern matching.

## Integration Points
Public population functions add the I8MM and BFMMLA patterns with benefit 2 for use in passes or transform dialect ops.

## Risks
The patterns intentionally reject scalable vectors to avoid conflicting with SVE lowering. Correctness depends on exact shape divisibility, indexing maps, and extension provenance.

## Test/build signals
Built in `MLIRArmNeonTransforms`. Tests should cover signed/unsigned/mixed I8MM, bf16 BFMMLA, vector-matrix contractions, tiling over K, indexing-map permutations, and rejection of unsupported shapes.
