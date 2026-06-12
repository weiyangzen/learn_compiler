# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/CMakeLists.txt

## Purpose
Configures TableGen generation for the IRDL dialect, operations, interfaces, types, attributes, enums, and documentation.

## Important APIs/data structures
The file calls `add_mlir_dialect(IRDL irdl)`, `add_mlir_doc`, and multiple `mlir_tablegen` invocations for `IRDLInterfaces.td`, `IRDLOps.td`, `IRDLTypes.td`, and `IRDLAttributes.td`. It creates generic TableGen targets such as `MLIRIRDLInterfacesIncGen`, `MLIRIRDLOpsIncGen`, `MLIRIRDLTypesIncGen`, and `MLIRIRDLAttributesIncGen`.

## Control flow
CMake first registers dialect/doc generation, then sequentially switches `LLVM_TARGET_DEFINITIONS` to each TableGen source and emits the corresponding `.inc` files for declarations and definitions.

## Dependencies
Depends on MLIR CMake macros and local TableGen files, including `IRDLOps.td` and `IRDLTypes.td` even though those are outside this work item.

## Integration points
Generated files are included by `IRDL.h` and `IRDLInterfaces.h`. Build targets compiling IRDL must depend on these generation targets.

## Risks
Generated filenames are hard-coded in headers; mismatches cause compile failures. Because attrs and enums are generated from the same `IRDLAttributes.td`, partial generation failures can break both parser/printer and enum APIs.

## Test/build signals
A clean build should generate all listed IRDL `.inc` files. Documentation builds should include `IRDLOps` dialect docs.
