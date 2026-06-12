# Research: sources/llvm-project/mlir/lib/Conversion/SCFToGPU/SCFToGPUPass.cpp

## Purpose
Provides pass wrappers for the SCF-to-GPU conversion helpers: one for top-level affine loop nests and one for mapped `scf.parallel` loops.

## Important APIs/data structures
Defines generated pass base specializations `ForLoopMapper` and `ParallelLoopToGpuPass`. It uses `convertAffineLoopNestToGPULaunch`, `populateParallelLoopToGPUPatterns`, `configureParallelLoopToGPULegality`, and `finalizeParallelLoopToGPUConversion`.

## Control Flow
`ForLoopMapper::runOnOperation` iterates only over top-level operations in the function body to avoid nested launches, converting each top-level `affine.for` with configured block/thread dimension counts. `ParallelLoopToGpuPass::runOnOperation` builds rewrite patterns, configures unknown operations as dynamically legal, adds SCF parallel legality rules, applies partial conversion, signals failure on conversion failure, and then removes temporary visited attributes.

## Dependencies
Includes the pass header, SCF-to-GPU helper header, affine and GPU dialects, and dialect conversion infrastructure.

## Integration Points
Generated pass definitions come from `mlir/Conversion/Passes.h.inc`. These passes are the command-line/pipeline-facing entry points for the implementation in `SCFToGPU.cpp`.

## Risks
The affine pass intentionally does not recurse, so nested loops are converted only as part of a top-level loop nest. The parallel pass calls finalization after conversion regardless of success path in the visible code after the failure check; if conversion fails, pass failure is signaled before cleanup would be useful to consumers.

## Test/build signals
Tests should check pass options for block/thread dimensions, no nested launch creation from recursive walking, conversion failure signaling, partial conversion legality for unmapped parallel loops, and removal of temporary visited attributes on successful conversion.
