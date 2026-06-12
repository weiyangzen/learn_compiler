# Research: sources/llvm-project/mlir/include/mlir/Dialect/Utils/CMakeLists.txt

## Purpose
Generates shared dialect utility enum declarations and definitions.

## Important APIs/data structures
Sets `LLVM_TARGET_DEFINITIONS` to `StructuredOpsUtils.td`, generates `DialectUtilsEnums.h.inc` and `.cpp.inc`, and creates `MLIRDialectUtilsIncGen`.

## Control flow
CMake runs TableGen enum declaration generation, enum definition generation, then registers the generated target.

## Dependencies
Depends on `StructuredOpsUtils.td` in the same dialect utility area and MLIR TableGen macros.

## Integration points
The generated enum includes are used by dialect utility headers and dialects sharing structured operation utility enums.

## Risks
This CMake file does not define docs or ops, only enums. Downstream code must depend on `MLIRDialectUtilsIncGen` when including generated enum headers.

## Test/build signals
Successful generation of `DialectUtilsEnums.*.inc` and compilation of consumers are the main build signals.
