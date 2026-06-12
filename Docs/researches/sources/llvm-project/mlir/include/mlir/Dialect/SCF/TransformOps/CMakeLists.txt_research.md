# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/TransformOps/CMakeLists.txt

## Purpose
Configures generation and documentation for SCF transform dialect operations.

## Important APIs/Data Structures
Sets `LLVM_TARGET_DEFINITIONS` to `SCFTransformOps.td`, generates op declarations with `-gen-op-decls`, creates `MLIRSCFTransformOpsIncGen`, and generates transform op documentation under Dialects.

## Control Flow
CMake generates transform-op headers during the build generation phase; runtime behavior lives in implementation files that include the generated declarations.

## Dependencies
Depends on `SCFTransformOps.td` and MLIR TableGen op/doc generation infrastructure.

## Integration Points
Supports `SCFTransformOps.h`, transform dialect extension registration, and documentation for loop transform operations.

## Risks
Incorrect generated target wiring can cause missing `SCFTransformOps.h.inc` includes. Documentation dialect naming must match transform dialect expectations.

## Test/Build Signals
Successful generation of `MLIRSCFTransformOpsIncGen` and SCF loop transform docs. Runtime tests should parse and apply transform ops declared here.
