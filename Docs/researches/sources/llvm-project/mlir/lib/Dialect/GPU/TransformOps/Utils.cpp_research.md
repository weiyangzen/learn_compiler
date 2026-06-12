# Research: sources/llvm-project/mlir/lib/Dialect/GPU/TransformOps/Utils.cpp

## Purpose

`Utils.cpp` provides shared utilities for GPU transform ops, especially ID-builder logic for mapping transform-dialect `scf.forall` loops onto GPU blocks, warpgroups, warps, threads, or lanes, plus GPU launch creation and configuration helpers.

## Important APIs/data structures

- `buildPredicates` creates active-lane/thread predicates when fewer logical loop iterations than physical mapping resources are needed.
- `buildLinearId`, `commonLinearIdBuilderFn`, `common3DIdBuilderFn`, and `laneIdBuilderFn` construct GPU ID values and mapping predicates.
- `GpuIdBuilder`, `GpuBlockIdBuilder`, `GpuWarpgroupIdBuilder`, `GpuWarpIdBuilder`, `GpuThreadIdBuilder`, and `GpuLaneIdBuilder` pair mapping attributes with ID-construction functions.
- `checkGpuLimits` validates grid and block dimensions against hardcoded GPU limits.
- `createGpuLaunch` creates a `gpu.launch` with constant dimensions and a terminator.
- `alterGpuLaunch` rewrites existing launch grid/block operands to requested constant dimensions.

## Control Flow

ID builders either emit direct 3-D GPU ID ops or compute a physical linear ID and delinearize it into logical mapping coordinates. Multiplicity accounts for warps and warpgroups that consume multiple threads per logical mapping unit. Optional device masks in linear mode remap physical IDs to logical IDs and generate active predicates. Predicate construction rejects cases where active mapping sizes require more physical resources than available. Launch helpers first validate limits, then create or replace constant launch dimension operands.

## Dependencies

The file depends on GPU IR and transform op headers, affine and arith ops, memref, NVGPU, transform interfaces, vector ops, indexing utilities, builders, attributes, visitors, and LLVM debug/interleaving helpers.

## Integration Points

`GPUTransformOps.cpp` calls these utilities while mapping `scf.forall` to GPU blocks and threads. The generated mapping attributes come from the GPU dialect, while the emitted ID, predicate, `gpu.launch`, and `gpu.terminator` operations become payload IR for later GPU lowering pipelines.

## Risks

Device masks require linear mapping and are capped by `getMaxNumPhysicalIds`. Predicate logic rejects underprovisioned mappings instead of adding loops. Multiplicity is applied along linear IDs or the x dimension in 3-D mode; incorrect mapping sizes can silently produce unexpected logical coordinates until verification catches resource overflow. GPU limits are hardcoded with a TODO for target-specific configuration.

## Test/build signals

Build signals are successful linkage of GPU transform utilities. Test signals include mapping tests for linear and 3-D block/thread IDs, warps/warpgroups/lane mapping, masked linear mappings, predication when resources are overprovisioned, failure diagnostics when resources are underprovisioned, and launch dimension updates respecting GPU limits.

