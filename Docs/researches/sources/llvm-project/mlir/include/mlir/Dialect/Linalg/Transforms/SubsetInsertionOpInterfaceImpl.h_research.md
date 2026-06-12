# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/SubsetInsertionOpInterfaceImpl.h

## Purpose
This header declares registration for Linalg external models related to subset insertion interfaces.

## Important APIs/Data Structures
The public API is `mlir::linalg::registerSubsetOpInterfaceExternalModels(DialectRegistry &registry)`. It uses a forward-declared `DialectRegistry`.

## Control Flow
Clients register the models before running transformations that need to understand how Linalg ops insert or update tensor subsets. The implementation attaches external interface behavior to relevant operations.

## Dependencies
The header depends on MLIR registry infrastructure and implementation-side subset insertion interfaces. It avoids direct includes to keep the declaration lightweight.

## Integration Points
This is relevant for tensor subset rewrites, destination-passing transformations, tiling/fusion code that materializes slices, and bufferization paths that track partial tensor updates.

## Risks
Subset insertion semantics are shape- and alias-sensitive. Incorrect external models can misrepresent which slice is updated or how results relate to destinations, causing transform or bufferization miscompiles.

## Test/Build Signals
Compilation verifies the signature. Tests should cover subset insertion queries on Linalg ops used by tiling and destination-passing rewrites, including rank-reducing or slice-based cases when applicable.
