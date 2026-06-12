# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/TilingInterfaceImpl.h

## Purpose
This header declares registration hooks for Linalg external models of `TilingInterface`.

## Important APIs/Data Structures
The public APIs are `mlir::linalg::registerTilingInterfaceExternalModels(DialectRegistry &registry)` and `mlir::linalg::registerTilingInterfaceExternalModelsForPackUnPackOps(DialectRegistry &registry)`. The second hook is specifically for `tensor.pack` and `tensor.unpack` ops.

## Control Flow
Clients call one or both registration functions before running tiling transforms. The implementation registers external tiling models so operations can be tiled through the generic tiling interface.

## Dependencies
The header depends on the MLIR dialect registry and implementation-side tiling interface definitions. It intentionally forward-declares the registry rather than including full tiling headers.

## Integration Points
This registration is critical for Linalg transform ops such as `structured.tile_using_for`, `structured.tile_using_forall`, fusion, reduction tiling, padding through tiling interfaces, and pack/unpack tiling workflows. The pack/unpack-specific hook allows tools to opt into those models separately.

## Risks
Tiling models must preserve indexing maps, iterator types, destination operands, and result replacement semantics. Registering only the general hook when pack/unpack tiling is needed may leave those ops unsupported. Conversely, bad pack/unpack tiling models can break data layout transformations.

## Test/Build Signals
Compilation verifies declarations. Functional tests should register the models and tile representative Linalg ops plus pack/unpack ops, checking generated loops/slices, replacement handles, and failure behavior on unsupported shapes.
