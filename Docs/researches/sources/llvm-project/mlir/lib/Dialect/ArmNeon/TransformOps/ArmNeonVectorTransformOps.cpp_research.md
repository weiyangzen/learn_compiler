# Research: sources/llvm-project/mlir/lib/Dialect/ArmNeon/TransformOps/ArmNeonVectorTransformOps.cpp

## Purpose
This file implements ArmNeon transform dialect operations that populate vector contraction lowering patterns for Neon I8MM and BFMMLA.

## Important APIs/data structures
`ApplyArmNeonContractionToI8MMPatternsOp::populatePatterns` and `ApplyArmNeonContractionToBFMMLAPatternsOp::populatePatterns` add the corresponding ArmNeon rewrite patterns. `ArmNeonVectorTransformDialectExtension` derives from `transform::TransformDialectExtension`.

## Control Flow
Each transform op delegates directly to a pattern population function in `arm_neon::Transforms`. The extension declares the generated ArmNeon dialect as a dependency and registers generated transform ops from `ArmNeonVectorTransformOps.cpp.inc`. `registerTransformDialectExtension` adds the extension to a dialect registry.

## Dependencies
Dependencies include the transform op header, ArmNeon dialect, ArmNeon transform declarations, and the Transform dialect.

## Integration Points
Transform scripts can use these ops to inject ArmNeon-specific vector contraction lowering patterns into transform-driven compilation pipelines.

## Risks
The operations only populate patterns; they do not validate target features themselves. Correctness depends on the lowering patterns' match predicates and on target pipelines using the extension intentionally.

## Test/build signals
Built into `MLIRArmNeonVectorTransformOps`. Tests should load the transform extension and verify that applying each transform op enables the expected contraction-to-Neon rewrites.
