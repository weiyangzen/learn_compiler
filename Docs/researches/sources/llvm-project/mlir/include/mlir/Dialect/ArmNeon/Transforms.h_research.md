# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmNeon/Transforms.h

## Purpose
This header declares ArmNeon rewrite-pattern population APIs for lowering vector contractions to target-specific NEON matrix/dot-product operations.

## Important APIs/Data Structures
The APIs are `mlir::arm_neon::populateLowerContractionToNeonI8MMPatterns(RewritePatternSet &patterns)` and `populateLowerContractionToNeonBFMMLAPatterns(RewritePatternSet &patterns)`.

## Control Flow
Passes or transform dialect descriptors call these functions to append rewrite patterns to a `RewritePatternSet`. The patterns then match eligible vector contraction forms and rewrite them to ArmNeon dialect ops.

## Dependencies
It forward declares `RewritePatternSet` and has no heavy includes. Semantically it depends on the vector dialect, ArmNeon ops, and pattern infrastructure.

## Integration Points
This header is consumed by transform dialect extension code and conversion passes that want FEAT_I8MM or FEAT_BF16 lowering. It connects generic vector IR to `arm_neon.intr.*` operations.

## Risks
Patterns must only rewrite contractions whose shapes and element types match the ArmNeon op constraints. Overmatching can generate invalid target ops; undermatching misses hardware acceleration opportunities.

## Test/Build Signals
Tests should apply the pattern sets to valid and invalid vector contractions and check resulting ArmNeon ops. Build coverage comes from pattern implementation and extension users including this header.
