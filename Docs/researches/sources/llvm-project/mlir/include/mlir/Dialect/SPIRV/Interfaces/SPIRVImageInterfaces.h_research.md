# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Interfaces/SPIRVImageInterfaces.h

## Purpose
Provides the public C++ include wrapper for SPIR-V image operation interfaces generated from TableGen.

## Important APIs/data structures
- Includes `mlir/IR/OpDefinition.h` for operation interface support.
- Includes generated `SPIRVImageInterfaces.h.inc`, which declares interfaces such as sampling, explicit/implicit LOD, and image fetch interfaces.

## Control flow
No direct control flow exists. C++ users include this header to make generated interface classes available.

## Dependencies
Depends on MLIR op definition infrastructure and the generated include created from `SPIRVImageInterfaces.td`.

## Integration points
SPIR-V image op definitions attach the generated interfaces, while verifiers/transforms can query image operation families uniformly through this header.

## Risks
The header is only valid when the TableGen target has run. Generated include path drift or CMake target omission causes build failures.

## Test/build signals
Builds that compile SPIR-V image ops and transformations using image interfaces are the main signal. Interface method tests should instantiate relevant image ops and query generated methods.
