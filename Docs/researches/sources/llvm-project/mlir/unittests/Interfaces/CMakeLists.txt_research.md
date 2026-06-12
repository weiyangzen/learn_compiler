# Research: sources/llvm-project/mlir/unittests/Interfaces/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRInterfacesTests` unit-test executable and wires interface-related test sources into the MLIR test build.

## Important APIs and Data Structures
`add_mlir_unittest`, `target_include_directories`, and `target_link_libraries` are used with interface, dialect, parser, memory-slot utility, and test dialect libraries.

## Control Flow
CMake declares the test target from six interface test `.cpp` files, adds the generated test include directory, links MLIR interface/dialect libraries, and then links the MLIR test dialect as a dependency.

## Dependencies
Depends on generated test interface includes, `MLIRArithDialect`, `MLIRControlFlowInterfaces`, `MLIRDataLayoutInterfaces`, `MLIRDLTIDialect`, `MLIRFuncDialect`, `MLIRInfer*` interfaces, `MLIRMemorySlotUtils`, `MLIRParser`, `MLIRSideEffectInterfaces`, and `MLIRTestDialect`.

## Integration Points
This is the build integration point that makes the interface unit tests visible to LLVM's CMake and lit/gtest test runs.

## Risks
Missing libraries can cause link-only failures when tests instantiate dialects or interface external models. Missing include directories can break tests relying on generated test dialect headers.

## Test and Build Signals
A successful `MLIRInterfacesTests` build and execution of the listed interface GoogleTests are the primary signals.
