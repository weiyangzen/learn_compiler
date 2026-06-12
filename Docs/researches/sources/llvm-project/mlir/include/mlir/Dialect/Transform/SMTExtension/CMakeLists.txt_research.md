# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/SMTExtension/CMakeLists.txt

## Purpose
Configures generated files and documentation for the Transform dialect SMT extension.

## Important APIs/data structures
Generates `SMTExtensionOps.h.inc` and `.cpp.inc`, creates public target `MLIRTransformDialectSMTExtensionOpsIncGen`, and emits op documentation.

## Control flow
CMake runs TableGen for declarations and definitions, then registers a public generated target and documentation.

## Dependencies
Depends on `SMTExtensionOps.td` and MLIR TableGen CMake helpers.

## Integration points
Generated includes are consumed by `SMTExtensionOps.h` and extension implementation code.

## Risks
This file uses `add_public_tablegen_target` rather than `add_mlir_dialect_tablegen_target`, so consumers may rely on public visibility. Changing that target kind could affect downstream builds.

## Test/build signals
Successful generation of `MLIRTransformDialectSMTExtensionOpsIncGen` and docs is the primary signal.
