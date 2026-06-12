# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmNeon/TransformOps/ArmNeonVectorTransformOps.td

## Purpose
This TableGen file defines transform dialect operations that describe ArmNeon-specific vector contraction lowering patterns.

## Important APIs/Data Structures
It defines `ApplyArmNeonContractionToI8MMPatternsOp` with operation name `transform.apply_patterns.arm_neon.vector_contract_to_i8mm` and `ApplyArmNeonContractionToBFMMLAPatternsOp` with operation name `transform.apply_patterns.arm_neon.vector_contract_to_bfmmla`. Both implement `PatternDescriptorOpInterface`.

## Control Flow
Transform dialect interpreters encounter these descriptor ops inside an apply-patterns context and use their registered extension implementation to add the corresponding rewrite patterns. The ops have only an attribute dictionary assembly format.

## Dependencies
It includes transform attributes, transform dialect definitions, and transform interfaces. The generated op declarations are configured by the local `CMakeLists.txt`.

## Integration Points
These ops are the transform-IR surface for invoking the lower-contraction-to-I8MM and lower-contraction-to-BFMMLA patterns declared in `ArmNeon/Transforms.h`.

## Risks
The operation names are textual transform IR contracts. If they drift from the implementation, transform scripts can parse but fail to apply expected patterns, or generated documentation can mislead pipeline authors.

## Test/Build Signals
Generated op declarations/definitions and docs are the build signal. Tests should parse the transform ops and check that a transform sequence lowers eligible `vector.contract` operations to ArmNeon dialect operations.
