# Research: sources/llvm-project/mlir/lib/Dialect/GPU/TransformOps/GPUTransformOps.cpp

## Purpose

`GPUTransformOps.cpp` implements GPU-specific transform dialect operations. It exposes conversion-pattern population, GPU rewrite pattern population, vector unrolling for subgroup MMA, barrier elimination, and transform-driven mapping of `scf.forall` loops to GPU blocks and threads.

## Important APIs/data structures

- Pattern-populating ops include `ApplyGPUToNVVMConversionPatternsOp`, `ApplyGPUWwmaToNVVMConversionPatternsOp`, `ApplyGPUSubgroupReduceToNVVMConversionPatternsOp`, `ApplyGPUToROCDLConversionPatternsOp`, `ApplyGPURewritePatternsOp`, `ApplyGPUPromoteShuffleToAMDGPUPatternsOp`, `ApplyUnrollVectorsSubgroupMmaOp`, and `EliminateBarriersOp`.
- Mapping helpers include `checkMappingAttributeTypes`, `verifyGpuMapping`, `rewriteOneForallCommonImpl`, `mapForallToBlocksImpl`, `findTopLevelForallOp`, `getThreadIdBuilder`, `mapOneForallToThreadsImpl`, and `mapNestedForallToThreadsImpl`.
- `MapForallToBlocks` and `MapNestedForallToThreads` are transform ops that rewrite normalized, static `scf.forall` operations into GPU launch/block/thread ID usage.
- `ForallRewriteResult` carries computed mapping sizes and generated mapping ID values.
- `GPUTransformDialectExtension` registers generated transform ops and declares dependent dialects.

## Control Flow

Conversion-pattern ops validate that an LLVM type converter is provided where required, configure target-specific type conversions, and populate rewrite patterns. Subgroup MMA unrolling computes native vector shapes and traversal order for contractions, reads, writes, and elementwise operations. Mapping validation ensures `scf.forall` has one consistent GPU mapping kind, no duplicates, normalized static bounds, no tensor results, compatible linear/nonlinear mode, and valid masking usage. Rewriting completes missing mapping dimensions, sorts mapping attributes, generates GPU ID ops through a `GpuIdBuilder`, predicates overprovisioned mappings, moves the forall body into the target location, replaces induction variables, and erases the forall. Block mapping can create a new `gpu.launch`, then updates grid dimensions. Thread mapping updates block dimensions, rewrites nested foralls, and optionally inserts a barrier after distribution.

## Dependencies

The file depends on conversion libraries for AMDGPU-to-ROCDL, GPU common, GPU-to-NVVM, GPU-to-ROCDL, LLVM type conversion, GPU transform utilities, GPU transforms, AMDGPU chipset parsing, arith, memref, SCF, transform dialect/interfaces, vector IR/transforms, affine/indexing utilities, dialect conversion, and generated GPU transform op definitions.

## Integration Points

This is the primary bridge from transform dialect scripts into GPU lowering mechanics. It uses `Utils.cpp` for ID builders and launch configuration helpers. It consumes GPU mapping attributes defined by the GPU dialect, rewrites `scf.forall`, invokes GPU rewrite/conversion pattern registries, and registers `registerTransformDialectExtension` for clients.

## Risks

The mapping path requires static normalized `scf.forall` bounds and bufferized loops; unsupported dynamic cases fail. Mixed mapping types, duplicate mapping attributes, mixed linear/nonlinear modes, and invalid masks are hard failures. Overprovisioning is handled by predicates, but underprovisioning beyond available resources fails. The block transform assumes a unique top-level forall. Thread mapping inserts a full `gpu.barrier`, with a TODO for more precise warp synchronization.

## Test/build signals

Build signals are successful compilation with generated transform op definitions and conversion-pattern symbols. Test signals include transform IR parsing, verification failures for invalid mappings/chipsets/type converters, successful mapping of static `scf.forall` to `gpu.launch` grid and block IDs, optional launch generation, nested thread mapping with barriers, and populated conversion/rewrite patterns applying through transform dialect drivers.

