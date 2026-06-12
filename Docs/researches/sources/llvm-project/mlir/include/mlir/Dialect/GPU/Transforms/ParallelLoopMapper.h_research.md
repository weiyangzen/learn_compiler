# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Transforms/ParallelLoopMapper.h

## Purpose
Declares utilities for attaching GPU processor mapping attributes to `scf.parallel` loops.

## Important APIs/data structures
`getMappingAttrName()` returns the attribute name used by loop mappers. `setMappingAttr(scf::ParallelOp, ArrayRef<ParallelLoopDimMappingAttr>)` validates and stores per-loop-dimension GPU mappings.

## Control flow
A mapping pass builds `ParallelLoopDimMappingAttr` entries, calls `setMappingAttr`, and later conversion passes read the attribute to lower loop dimensions to blocks, threads, or sequential loops.

## Dependencies
Includes `GPUDialect.h`, MLIR support utilities, and LLVM `StringRef`. Forward declares `AffineMap`, `Operation`, `Region`, and `scf::ParallelOp`.

## Integration points
Works with `ParallelLoopMapperAttr.td` and the `gpu-map-parallel-loops` pass from `Passes.td`.

## Risks
Validation must reject mismatched mapping counts and duplicate processors; otherwise lowering can generate invalid launches. The mapping attribute name is a cross-pass contract.

## Test/build signals
Build should resolve `ParallelLoopDimMappingAttr` from generated GPU attrs. Tests should cover valid attachment, mismatched rank, duplicate processor mappings, and pass-driven loop mapping policies.
