# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/TransformOps/ArmSVEVectorTransformOps.td

## Purpose
Defines ArmSVE transform dialect operations that populate vector contraction lowering patterns for SVE matrix instructions.

## Important APIs/Data Structures
`ApplyArmSVELowerContractionToI8MMPatternsOp` and `ApplyArmSVELowerContractionToBFMMLAPatternsOp` are the two transform ops. They implement transform interfaces and target pattern application rather than data IR directly.

## Control Flow
A transform IR script invokes one of these ops. The generated op class dispatches to C++ implementation that appends the corresponding ArmSVE lowering patterns to the transform application.

## Dependencies
It includes transform attributes, transform dialect, and transform interface TableGen files. It depends on the ArmSVE transform C++ implementation to supply behavior.

## Integration Points
These ops are transform-dialect front doors for `populateLowerContractionToSVEI8MMPatterns` and `populateLowerContractionToSVEBFMMLAPatterns` style vector lowering.

## Risks
The ops are pattern-population controls, so they must stay synchronized with the transform interpreter and the actual rewrite pattern signatures. A parsed transform op without extension registration will fail before execution.

## Test/Build Signals
TableGen generation of `ArmSVEVectorTransformOps.h.inc` and `.cpp.inc`, transform dialect documentation, and transform tests applying the patterns are the main signals.
