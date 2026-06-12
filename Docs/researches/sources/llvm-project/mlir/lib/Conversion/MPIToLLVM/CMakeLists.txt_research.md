# Research: sources/llvm-project/mlir/lib/Conversion/MPIToLLVM/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRMPIToLLVM` conversion library that builds the MPI dialect lowering implementation in `MPIToLLVM.cpp`.

## Important APIs/data structures
The central build API is `add_mlir_conversion_library`. It lists `MPIToLLVM.cpp` as the only source, exports the conversion header directory, and declares a dependency on `MLIRConversionPassIncGen` so generated conversion pass declarations are available.

## Control flow
CMake configures the library target, attaches the additional include directory, adds the generated-pass dependency, links LLVM `Core`, and exposes MLIR dialect/conversion dependencies as public link libraries.

## Dependencies
The target links `MLIRControlFlowDialect`, `MLIRDLTIDialect`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, and `MLIRMPIDialect`. These match the source file's use of control-flow assertions, DLTI implementation selection, LLVM conversion patterns/types, LLVM dialect ops, and MPI dialect ops.

## Integration points
This target is the build-system integration point for consumers that need MPI-to-LLVM conversion patterns or the dialect conversion interface. Public link visibility means downstream MLIR tools linking this conversion library inherit the dialect and conversion dependencies.

## Risks
Missing `MLIRDLTIDialect` would break the implementation-selection query, while missing LLVM common conversion would break `ConvertOpToLLVMPattern` and the type converter integration. The file does not list a standalone pass source, so pass registration must be provided through headers/generated infrastructure or another target, not this CMake target alone.

## Test/build signals
A build signal is successful compilation of `MPIToLLVM.cpp` with generated pass includes available. Link tests should verify a tool can resolve MPI dialect, LLVM dialect, DLTI, and LLVM common conversion symbols when linking `MLIRMPIToLLVM`.
