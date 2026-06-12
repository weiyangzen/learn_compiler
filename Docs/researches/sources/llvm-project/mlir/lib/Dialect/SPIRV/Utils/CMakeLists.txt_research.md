# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Utils/CMakeLists.txt

## Purpose
This CMake file defines the SPIR-V utility library.

## Important APIs/data structures
It declares `MLIRSPIRVUtils` via `add_mlir_dialect_library`, compiling `LayoutUtils.cpp` and exposing the SPIR-V include directory.

## Control flow
CMake builds the utility implementation and links it publicly against `MLIRSPIRVDialect`.

## Dependencies
The only direct public dependency is the SPIR-V dialect library, which provides the types used by layout utilities.

## Integration points
`MLIRSPIRVTransforms` links this utility target for layout decoration and ABI lowering. Other SPIR-V components can depend on it for layout-related helpers.

## Risks
As the utility library grows, this file must be updated with new source files and link dependencies. Keeping layout logic in a separate target is useful but makes missing linkage visible only at build time.

## Test/build signals
Successful build of `MLIRSPIRVUtils` and downstream transform linking validates the target. Layout behavior should be tested through passes and direct utility users.
