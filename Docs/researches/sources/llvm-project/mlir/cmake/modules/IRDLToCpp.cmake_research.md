# Research: sources/llvm-project/mlir/cmake/modules/IRDLToCpp.cmake

## Purpose
Provides a small helper to generate C++ include fragments from IRDL files.

## Important APIs/Data Structures
`add_irdl_to_cpp_target(target, irdl_file)` creates a custom command and custom target producing `${irdl_file}.cpp.inc`.

## Control Flow
The helper invokes `${MLIR_IRDL_TO_CPP_EXE}` on the source IRDL file, writes the generated include into the current binary directory, and depends on both the tool target/executable and the source file.

## Dependencies
Depends on the `mlir-irdl-to-cpp` tool variables `MLIR_IRDL_TO_CPP_EXE` and `MLIR_IRDL_TO_CPP_TARGET`, plus CMake custom command/target support.

## Integration Points
Included by MLIR's top-level CMake so dialect or tool directories can request generated C++ from IRDL specifications.

## Risks
The helper assumes the tool variables are defined before use and does not add install rules or depfiles. Output naming is fixed to `.cpp.inc`.

## Test/Build Signals
Signals are successful generation of the `.cpp.inc` output and a buildable custom target depending on it.
