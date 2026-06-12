# Research: sources/llvm-project/mlir/include/mlir/Conversion/SCFToGPU/SCFToGPU.h

## Purpose

`SCFToGPU.h` declares utilities for converting loop constructs to GPU launch operations, covering affine loop nests and `scf.parallel` lowering.

## Important APIs and Data Structures

Key APIs are `convertAffineLoopNestToGPULaunch(affine::AffineForOp, unsigned, unsigned)`, `populateParallelLoopToGPUPatterns(RewritePatternSet &)`, `configureParallelLoopToGPULegality(ConversionTarget &)`, and `finalizeParallelLoopToGPUConversion(Operation *)`. Important structures include `affine::AffineForOp`, `scf::ForOp`, `ConversionTarget`, `RewritePatternSet`, `Operation`, `Value`, and `LogicalResult`.

## Control Flow

For affine loops, callers identify the outer loop of a perfect loop nest and specify how many outer dimensions map to GPU blocks and threads. For `scf.parallel`, clients populate patterns, configure legality so only unmapped or unconverted parallel loops remain legal as intended, apply conversion, and run finalization cleanup.

## Dependencies

The header includes `mlir/Support/LLVM.h` and forward-declares affine, SCF, conversion, and operation types. It semantically depends on affine loops, SCF parallel loops, GPU launch semantics, and dialect conversion legality.

## Integration Points

This file connects loop-level IR to GPU dialect launch operations. `SCFToGPUPass.h` exposes pass declarations that use these utilities, and later GPU lowering pipelines consume the resulting `gpu.launch` operations.

## Risks

The affine conversion explicitly does not check grid/block sizes or dependence legality; callers must strip-mine and prove parallelism before conversion. Incorrect mapping attributes or missed finalization can leave malformed launch IR or stale conversion artifacts.

## Test and Build Signals

Build signals include compilation of the GPU conversion utilities and pass wrappers. Test signals include perfect affine nests and mapped `scf.parallel` operations lowering to valid `gpu.launch` operations with expected block/thread dimensions.
