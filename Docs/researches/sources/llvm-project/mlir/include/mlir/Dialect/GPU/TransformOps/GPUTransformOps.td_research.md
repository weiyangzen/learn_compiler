# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/TransformOps/GPUTransformOps.td

## Purpose
Defines transform dialect operations that collect GPU conversion/rewrite patterns and map structured parallel loops to GPU execution dimensions.

## Important APIs/data structures
Pattern descriptor ops include GPU-to-NVVM, WMMA-to-NVVM, subgroup-reduce-to-NVVM, GPU-to-ROCDL, GPU rewrite patterns, vector unroll for subgroup MMA, barrier elimination, and AMDGPU shuffle promotion. Mapping ops include `transform.gpu.map_nested_forall_to_threads` and `transform.gpu.map_forall_to_blocks`.

## Control flow
Pattern ops implement descriptor interfaces consumed by transform dialect pattern application. Mapping ops consume transform handles, apply rewrites to each target, and return updated handles. Options such as `block_dims`, `grid_dims`, `warp_size`, `sync_after_distribute`, and `generate_gpu_launch` control the rewrite.

## Dependencies
Includes transform dialect TableGen definitions, transform interfaces, side-effect interfaces, and `OpBase.td`.

## Integration points
Generated declarations are included by `GPUTransformOps.h`. Implementations call helper functions from `GPUTransformOps.h` and `Utils.h`, and pattern descriptor ops connect to GPU transform/pass pattern population APIs.

## Risks
The mapping ops only support bufferized `scf.forall`, static trip counts, and up to three dimensions for several modes. Incorrect handle consumption or ignored non-launch targets can surprise transform scripts.

## Test/build signals
TableGen should generate transform op classes and docs. Transform dialect tests should parse each op, verify type converter requirements, apply mappings, and check failure modes for tensors or dynamic bounds.
