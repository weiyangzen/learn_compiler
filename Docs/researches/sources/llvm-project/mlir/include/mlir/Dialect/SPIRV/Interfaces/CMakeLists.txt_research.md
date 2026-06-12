# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Interfaces/CMakeLists.txt

## Purpose
Registers TableGen generation for SPIR-V image operation interfaces.

## Important APIs/data structures
- `add_mlir_interface(SPIRVImageInterfaces)` is the only build rule and expands to generated interface declaration/definition targets for `SPIRVImageInterfaces.td`.

## Control flow
During CMake configuration, MLIR's build macros discover the interface TableGen file and produce `.inc` files consumed by `SPIRVImageInterfaces.h` and implementation builds.

## Dependencies
Depends on MLIR's CMake TableGen/interface macros and the adjacent `SPIRVImageInterfaces.td` file.

## Integration points
The generated target feeds the SPIR-V dialect interface build and any C++ code including `mlir/Dialect/SPIRV/Interfaces/SPIRVImageInterfaces.h`.

## Risks
Because this file has a single macro invocation, the main risk is naming drift between the CMake target, `.td` file, and included generated `.inc` paths. Missing this rule breaks generated-interface includes.

## Test/build signals
The primary signal is a successful CMake/TableGen build that creates `SPIRVImageInterfaces.h.inc` and related implementation includes. Interface users compiling without missing generated headers validates the rule.
