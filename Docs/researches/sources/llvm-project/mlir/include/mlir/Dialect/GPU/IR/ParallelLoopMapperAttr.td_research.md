# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/IR/ParallelLoopMapperAttr.td

## Purpose
Defines legacy-style mapping attributes that guide conversion from `scf.parallel` loops to `gpu.launch` hardware dimensions.

## Important APIs/data structures
`ProcessorEnum` enumerates `block_x`, `block_y`, `block_z`, `thread_x`, `thread_y`, `thread_z`, and `sequential`. `ParallelLoopDimMappingAttr` stores the target processor plus an affine preprocessing map and an affine bound map. `ParallelLoopMappingAttr` is an array attribute over per-dimension mappings.

## Control flow
Loop mapping utilities attach a `ParallelLoopMappingAttr` to `scf.parallel`. Later conversion reads each dimension mapping, substitutes hardware ids using `map`, and computes launch or loop bounds using `bound`.

## Dependencies
Includes `GPUBase.td` and MLIR enum attributes. Depends on affine map support through the parameter type.

## Integration points
`Transforms/ParallelLoopMapper.h` exposes `getMappingAttrName` and `setMappingAttr` for producing these attributes. GPU mapping passes in `Passes.td` consume the mapping to generate launch structure.

## Risks
The mapping must contain one entry per loop dimension and avoid mapping multiple loops to the same processor. Incorrect affine maps can cause wrong indexing or bounds, and sequential dimensions need lowering support distinct from hardware dimensions.

## Test/build signals
TableGen should emit the enum and attr classes. Unit or pass tests should verify valid mappings, duplicate processor rejection, sequential mapping behavior, and parser/printer round trips for `#gpu.loop_dim_map`.
