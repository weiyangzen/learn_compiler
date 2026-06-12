# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/IR/GPUDeviceMappingAttr.td

## Purpose
Defines GPU device mapping attributes used by SCF/device mapping infrastructure to express how loop dimensions map onto GPU blocks, warpgroups, warps, threads, lanes, masks, and memory spaces.

## Important APIs/data structures
`MappingIdEnum` contains 3D ids (`x`, `y`, `z`) and linear ids (`linear_dim_0` through `linear_dim_9`). Attribute classes include `GPUBlockMappingAttr`, `GPUWarpgroupMappingAttr`, `GPUWarpMappingAttr`, `GPUThreadMappingAttr`, `GPULaneMappingAttr`, `GPUMappingMaskAttr`, and `GPUMemorySpaceMappingAttr`.

## Control flow
The attributes are declarative handles. Transform and lowering utilities inspect `DeviceMappingAttrInterface` or `DeviceMaskingAttrInterface`, choose 3D or linear mapping mode, and emit corresponding GPU id arithmetic and predicates.

## Dependencies
Includes `GPUBase.td`, MLIR enum attributes, and `SCF/IR/DeviceMappingInterface.td`. Memory-space mapping reuses `GPU_AddressSpaceEnum`.

## Integration points
Consumed by transform ops such as mapping `scf.forall` to GPU ids and by utilities in `TransformOps/Utils.h`. These attributes are also attached to SCF operations via device mapping interfaces.

## Risks
The file intentionally multiplexes grid and linear modes into one enum because optional enum parameters are unavailable; transforms must distinguish modes carefully. Linearization formulas and masks must match generated id arithmetic or predication will be wrong.

## Test/build signals
TableGen should emit attr interface methods. Transform tests should cover 3D and linear mappings, lane-only linear mapping, masks, memory-space mappings, and invalid duplicate or unsupported mappings.
