# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/IR/CMakeLists.txt

## Purpose
This CMake file defines the TableGen generation pipeline for the Vector dialect IR: dialect declarations, operation declarations/definitions, generated operation docs, enum declarations, and attribute definitions.

## Important APIs/Data Structures
It calls `add_mlir_dialect(Vector vector)` and `add_mlir_doc(VectorOps VectorOps Dialects/ -gen-op-doc -dialect=vector)`. With `VectorOps.td` as `LLVM_TARGET_DEFINITIONS`, it generates `VectorOps.h.inc` and `VectorOps.cpp.inc`, grouped under `MLIRVectorOpsIncGen`. With `VectorAttributes.td`, it generates `VectorEnums.h.inc`, `VectorEnums.cpp.inc`, `VectorAttributes.h.inc`, and `VectorAttributes.cpp.inc`, grouped under `MLIRVectorAttributesIncGen`.

## Control Flow
CMake first registers the dialect and docs, then switches target definitions to the op TableGen file, emits op includes, and creates a generic TableGen target. It then switches target definitions to the attribute TableGen file and emits enum/attribute include pairs.

## Dependencies
The file depends on MLIR CMake macros such as `add_mlir_dialect`, `mlir_tablegen`, `add_mlir_generic_tablegen_target`, and `add_mlir_doc`. It depends on `VectorOps.td` and `VectorAttributes.td` being valid TableGen sources.

## Integration Points
Generated files from this CMake file are included by `VectorOps.h` and by Vector dialect implementation sources. Documentation generation feeds dialect reference docs for Vector operations.

## Risks
Changing generated filenames breaks includes in headers and implementation files. Attribute generation is separate from op generation; missing either target can cause compile errors despite successful parsing of the other TableGen file.

## Test/Build Signals
Successful TableGen generation of all six generated files is the main build signal. Operation parser/printer/verifier tests and dialect documentation builds exercise the generated definitions.
