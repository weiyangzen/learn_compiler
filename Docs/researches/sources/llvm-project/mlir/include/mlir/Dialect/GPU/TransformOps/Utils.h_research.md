# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/TransformOps/Utils.h

## Purpose
Declares helper types and functions used by GPU transform ops to create launches, alter launch dimensions, check GPU limits, and build GPU id expressions for loop mapping.

## Important APIs/data structures
`IdBuilderResult` holds mapping-id replacement values, predicate values, and an error message. `GpuIdBuilder` stores accepted mapping attributes and an id-building callback. Specialized builders cover blocks, warpgroups, warps, threads, and lanes. Utility functions include `checkGpuLimits`, `createGpuLaunch`, `alterGpuLaunch`, and `findTopLevelForallOp`.

## Control flow
Transform implementations choose a builder based on mapping attributes, invoke its `idBuilder` with static mapping sizes, replace `scf.forall` induction variables, and optionally use predicate values. Launch helpers create or update `gpu.launch` operations around mapped loops.

## Dependencies
Includes `GPUDialect.h`, SCF device mapping interfaces, transform interfaces, op implementation, and pattern matching. It forward declares `gpu::LaunchOp`, `scf::ForallOp`, and mapping ids.

## Integration points
Used by `GPUTransformOps.h` helpers and generated transform op implementations. It consumes the mapping attributes from `GPUDeviceMappingAttr.td`.

## Risks
GPU limit checks are noted as CUDA-hardwired. Static-size assumptions are pervasive. Masks and linear mappings must produce predicates consistent with the selected processing unit hierarchy.

## Test/build signals
Builds should verify all mapping attr/interface types are visible. Transform tests should validate created launch operations, dimension alteration, top-level forall discovery, masks, linear mappings, and limit failures.
