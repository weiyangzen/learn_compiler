# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/Utils/MMAUtils.h

## Purpose
Declares utilities for recognizing and lowering warp-level matrix operations from Vector dialect patterns to NVGPU/NVVM MMA-related operations.

## Important APIs/data structures
Important types include `MatMulOperandRole`, `WarpMatrixInfo`, `FragmentElementInfo`, and `LdMatrixParams`. APIs include `getUserContract`, `getWarpMatrixInfo`, `inferTileWidthInBits`, `getMmaSyncRegisterType`, lane/value affine-map builders, `getLdMatrixParams`, and `canLowerToWarpMatrixOperation` for vector transfer reads/writes.

## Control flow
Utilities inspect operation users and vector types, infer fragment/register layouts, and construct affine maps from lane/value IDs to matrix coordinates. They return `FailureOr` when an operation or type does not satisfy MMA lowering preconditions.

## Dependencies
Depends on NVVM dialect definitions, Vector ops, pattern matching, MLIR types, builders, locations, affine maps, and operation classes.

## Integration points
Used by lowering pipelines from `vector.transfer_read`, `vector.transfer_write`, and `vector.contract` to `nvgpu.ldmatrix`, `nvgpu.mma.sync`, and NVVM equivalents.

## Risks
MMA lowering is tightly coupled to PTX fragment layouts, register packing, lane ownership, and supported matrix shapes. Wrong affine maps or register type inference produce numerically incorrect code despite valid IR.

## Test/build signals
Tests should cover supported and unsupported vector transfer/contract shapes, fragment register counts, lane-coordinate maps, ldmatrix parameter inference, and end-to-end lowering to NVVM MMA instructions.
