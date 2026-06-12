# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Interfaces/CMakeLists.txt

## Purpose
This CMake file defines the build target for SPIR-V image interfaces used by the MLIR SPIR-V dialect.

## Important APIs/data structures
It creates `MLIRSPIRVImageInterfaces` with `add_mlir_library`, compiling `SPIRVImageInterfaces.cpp`. It declares `ADDITIONAL_HEADER_DIRS`, a TableGen dependency on `MLIRSPIRVImageInterfacesIncGen`, and a public link dependency on `MLIRIR`.

## Control flow
CMake configures the generated interface include dependency first, then builds the concrete C++ interface implementation into a reusable MLIR library.

## Dependencies
The target depends directly on generated interface declarations and MLIR IR support. The include directory points at the SPIR-V dialect include tree.

## Integration points
Other SPIR-V dialect targets can link this library to obtain image op interface implementations generated from TableGen declarations.

## Risks
If the `MLIRSPIRVImageInterfacesIncGen` dependency is omitted or stale, `SPIRVImageInterfaces.cpp` cannot include the generated `.cpp.inc` file reliably. Keeping the link surface minimal means additional implementation dependencies must be added here when interface methods grow.

## Test/build signals
The main build signal is successful generation and compilation of `MLIRSPIRVImageInterfaces`. Any interface TableGen change should rebuild this target and downstream users.
