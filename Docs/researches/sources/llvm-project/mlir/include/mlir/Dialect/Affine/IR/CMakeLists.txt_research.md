# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/IR/CMakeLists.txt

## Purpose
Configures TableGen generation for Affine dialect ops, docs, and affine memory operation interfaces.

## Important APIs/data structures
Uses `add_mlir_dialect(AffineOps affine)`, `add_mlir_doc`, `add_mlir_interface(AffineMemoryOpInterfaces)`, and an explicit dependency from `MLIRAffineOpsIncGen` to `MLIRAffineMemoryOpInterfacesIncGen`.

## Control flow
CMake generates Affine op declarations/definitions/docs, then generates memory op interface headers and ensures op generation waits for interface generation.

## Dependencies
Depends on MLIR dialect and interface TableGen CMake macros.

## Integration points
Generated op and interface include files are consumed by `AffineOps.h`, `AffineMemoryOpInterfaces.h`, and Affine dialect implementation libraries.

## Risks
The explicit dependency is necessary because Affine op definitions reference generated interface declarations. Removing it can create parallel-build races.

## Test/build signals
Parallel builds are a useful signal: generated interface files must exist before Affine op compilation. Dialect docs should update from `AffineOps.td`.
