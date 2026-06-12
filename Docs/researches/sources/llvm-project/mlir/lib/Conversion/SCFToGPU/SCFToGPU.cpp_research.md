# Research: sources/llvm-project/mlir/lib/Conversion/SCFToGPU/SCFToGPU.cpp

## Purpose
Implements conversion of affine loop nests and annotated `scf.parallel` loops into `gpu.launch` operations. It maps loop induction variables to GPU block/thread IDs or sequential loops based on mapping attributes.

## Important APIs/data structures
Affine support centers on `AffineLoopToGpuConverter`, `checkAffineLoopNestMappable`, `collectBounds`, and `createLaunch`. Parallel support centers on `ParallelToGpuLaunchLowering`, `processParallelLoop`, `deriveStaticUpperBound`, `configureParallelLoopToGPULegality`, and `finalizeParallelLoopToGPUConversion`. `kVisitedAttrName` marks checked parallel ops during dialect conversion.

## Control Flow
Affine conversion verifies enough perfectly nested loops, computes loop bounds/ranges/steps before the outer loop, creates a `gpu.launch`, moves the innermost body, substitutes IVs with block/thread ID expressions, and erases the original loop. Parallel conversion starts at the outermost mapped loop, creates a launch with unit dimensions, processes mapping attributes to compute indices and launch bounds, clones body operations through a worklist, handles nested mapped loops by scope sentinels, lowers single reductions to `gpu.all_reduce`, and updates launch operands before erasing the source loop.

## Dependencies
Uses affine lowering utilities, arith, GPU dialect/transforms, memref, SCF, local alias analysis, side-effect interfaces, region utilities, dialect conversion, and debug logging.

## Integration Points
Public APIs are used by `SCFToGPUPass.cpp`. GPU mapping attributes follow `gpu::getMappingAttrName` and `gpu::ParallelLoopDimMappingAttr` conventions.

## Risks
Affine loops with iter args are rejected. Mapped bounds must be launch-independent or derivable; imprecise bounds add predication. Side effects outside the innermost scope are conservatively rejected unless alias analysis proves nested accesses safe. The temporary visited attribute must be finalized away.

## Test/build signals
Tests should cover block/thread dimensionality, non-unit affine steps, semi-affine failure, nested mapped `scf.parallel`, sequential mappings, dynamic upper-bound predication, single reductions, side-effect alias rejection, and visited-attribute cleanup.
