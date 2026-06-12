# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmNeon/TransformOps/ArmNeonVectorTransformOps.h

## Purpose
This header exposes generated transform dialect operations that apply ArmNeon vector contraction lowering patterns. It also declares registration for the ArmNeon transform dialect extension.

## Important APIs/Data Structures
Generated op classes are included via `GET_OP_CLASSES` from `ArmNeonVectorTransformOps.h.inc`. The public registration API is `mlir::arm_neon::registerTransformDialectExtension(DialectRegistry &registry)`.

## Control Flow
Clients register the transform dialect extension in a `DialectRegistry`; transform scripts can then use the generated ops to request ArmNeon-specific pattern application. The ops themselves are generated from the `.td` file.

## Dependencies
It includes `TransformInterfaces.h` and `OpImplementation.h`, and forward declares `DialectRegistry`. The generated include depends on `ArmNeonVectorTransformOps.td`.

## Integration Points
This header integrates ArmNeon vector lowering with MLIR's transform dialect. It connects transform IR pattern descriptors to the rewrite pattern functions declared in `ArmNeon/Transforms.h`.

## Risks
If the extension is not registered, transform IR using these ops will not parse or apply. Generated op declarations must stay synchronized with their TableGen names and pattern implementation.

## Test/Build Signals
Build signals include generated op classes and compilation of the extension registration implementation. Tests should parse transform IR containing ArmNeon pattern ops and verify that applying them populates expected rewrite patterns.
