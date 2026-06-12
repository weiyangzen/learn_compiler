# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/TransformOps/ArmSVEVectorTransformOps.h

## Purpose
Declares the public C++ include point for ArmSVE-specific transform dialect extension operations.

## Important APIs/Data Structures
`mlir::arm_sve::registerTransformDialectExtension(DialectRegistry &registry)` is the key exported API. The header includes generated transform op classes via `ArmSVEVectorTransformOps.h.inc`.

## Control Flow
A tool or library calls the registration function on a `DialectRegistry`; the extension then makes ArmSVE vector transform ops available inside the transform dialect.

## Dependencies
It depends on MLIR IR operation support and generated transform op declarations produced from `ArmSVEVectorTransformOps.td`.

## Integration Points
This header connects ArmSVE vector lowering patterns to the transform dialect, allowing transform scripts to request SVE-specific contraction lowering.

## Risks
The extension must be registered before parsing transform IR that references these ops. Missing generated includes or transform dialect dependencies cause compile or parse failures.

## Test/Build Signals
Build signals are generated op declaration includes and clients compiling against `registerTransformDialectExtension`. Runtime signals are transform dialect tests that parse and apply the ArmSVE transform ops.
