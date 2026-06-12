# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/TransformOps/CMakeLists.txt

## Purpose
Builds generated declarations, definitions, and documentation for ArmSVE transform dialect operations.

## Important APIs/Data Structures
The file calls `mlir_tablegen` for `ArmSVEVectorTransformOps.h.inc` and `.cpp.inc`, registers `MLIRArmSVEVectorTransformOpsIncGen`, and emits transform dialect op docs.

## Control Flow
CMake configures TableGen jobs from `ArmSVEVectorTransformOps.td`; generated includes are then used by the C++ transform extension implementation.

## Dependencies
It depends on MLIR transform dialect TableGen support and the local transform op `.td` file.

## Integration Points
The generated target is a build dependency of the ArmSVE transform ops library and documentation target.

## Risks
Incorrect target names or missing generated definitions break consumers that include `ArmSVEVectorTransformOps.h.inc` or `.cpp.inc`.

## Test/Build Signals
Successful generation of both include files and documentation under the transform dialect docs validates this CMake file.
