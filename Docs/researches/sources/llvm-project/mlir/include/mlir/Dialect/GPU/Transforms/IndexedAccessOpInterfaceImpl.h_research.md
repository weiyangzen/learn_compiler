# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Transforms/IndexedAccessOpInterfaceImpl.h

## Purpose
Declares registration for external indexed-access interface models for GPU operations.

## Important APIs/data structures
The public API is `mlir::gpu::registerIndexedAccessOpInterfaceExternalModels(DialectRegistry &registry)`.

## Control flow
After registration, external models describe indexed memory access behavior for GPU ops that do not directly implement the interface in ODS. Analyses and transforms can then query indexed access uniformly.

## Dependencies
Forward declares `DialectRegistry`; implementation details and concrete ops are intentionally hidden.

## Integration points
Comments in `GPUOps.td` note that subgroup MMA load/store promise indexed access behavior. This registration is the hook that makes those models available to transformations.

## Risks
If the external models are not registered, memory access analyses may miss GPU MMA load/store indexing. If op operands change, model implementations must be updated.

## Test/build signals
Build should resolve the registration function. Interface tests should verify indexed access queries for GPU MMA load/store operations after model registration.
