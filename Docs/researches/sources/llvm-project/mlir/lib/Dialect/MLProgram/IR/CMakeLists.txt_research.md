# Research: sources/llvm-project/mlir/lib/Dialect/MLProgram/IR/CMakeLists.txt

## Purpose
This file defines the `MLIRMLProgramDialect` library. It compiles MLProgram operation and dialect implementation sources and declares generated TableGen headers and linked MLIR interface libraries.

## Important APIs/data structures
The central API is `add_mlir_dialect_library`. It registers `MLProgramOps.cpp` and `MLProgramDialect.cpp`, declares `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/MLProgram` as an additional header directory, and depends on `MLIRMLProgramOpsIncGen`, `MLIRMLProgramAttributesIncGen`, and `MLIRMLProgramTypesIncGen`.

## Control Flow
During configuration, CMake creates a dialect library target. During build, TableGen-generated op, attribute, and type include files must be available before compiling the two C++ sources.

## Dependencies
The library links publicly against `MLIRDialect`, `MLIRControlFlowInterfaces`, `MLIRFunctionInterfaces`, `MLIRInferTypeOpInterface`, `MLIRTransforms`, and `MLIRIR`. These dependencies reflect MLProgram's function-like ops, symbol handling, generated op interfaces, and dialect registration.

## Integration Points
Downstream MLProgram transforms and tools link this library to access the dialect, generated ops, attributes, and types. It also exports dependencies needed by consumers through public linkage.

## Risks
Missing an `IncGen` dependency can cause parallel build races when generated `.inc` files are included before creation. Missing a public link library can surface as compile or link failures in consumers that include MLProgram headers or instantiate op interfaces.

## Test/build signals
The build signal is successful compilation of `MLProgramOps.cpp` and `MLProgramDialect.cpp` with generated includes. Dialect parser/printer and verifier tests indirectly validate that the target contains the generated op, attribute, and type implementations.
