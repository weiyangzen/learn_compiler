# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Utils/MMAUtils.cpp

## Purpose
This file implements utility functions for lowering vector-level matrix operations to NVGPU warp matrix operations. It computes fragment register types, lane/value coordinate maps, ldmatrix parameters, and legality checks for transfer ops targeting `nvgpu.mma.sync` paths.

## Important APIs/data structures
- `getUserContract(Operation *)` finds a `vector.contract` user.
- `getWarpMatrixInfo(Operation *)` infers a vector type and operand role (`A`, `B`, or `C`) from transfer, contraction, slice, or constant ops.
- `inferTileWidthInBits(const WarpMatrixInfo &)` picks 128/256/512-bit tile width based on role and element type.
- `getMmaSyncRegisterType(const WarpMatrixInfo &)` returns `FragmentElementInfo` describing register vector type, element count, register width, and register count.
- `getLaneIdAndValueIdToOperandCoord` returns an affine map from lane id and logical value id to matrix coordinates.
- `getLdMatrixParams` and `getLaneIdToLdMatrixMatrixCoord` derive ldmatrix layout and coordinate maps.
- `canLowerToWarpMatrixOperation` overloads validate `vector.transfer_read` and `vector.transfer_write` legality.

## Control Flow
The utilities first classify operand role from operation type and contract users, then derive register and tile properties from vector shape, element bit width, and whether the operand is an accumulator/result. Coordinate-map builders bind affine dims for lane and logical value ids, compute tile offsets, and combine lane group and element-in-register offsets. Ldmatrix helpers derive row/column layouts and number of 128-bit tiles from operand role, shape, element type, and transpose state. Legality checks reject masked or out-of-bounds transfers, non-static/non-2D vectors, tensor bases, non-minor-identity writes, and non-contiguous last-dimension memrefs.

## Dependencies
The file depends on NVGPU MMA utility declarations, arith, NVVM dialect layout enums, vector ops, affine map construction, and core MLIR type/operation APIs.

## Integration Points
These helpers support conversion pipelines that transform vector reads/contracts/writes into warp-level NVGPU matrix operations. They are packaged by `MLIRNVGPUUtils` and complement transform/pass code that recognizes MMA shapes or emits `nvgpu.ldmatrix`/`nvgpu.mma.sync`.

## Risks
The code assumes specific NVIDIA warp fragment layouts: four threads per row and eight rows per tile. Unsupported operation types in `getWarpMatrixInfo` emit an error rather than returning quiet failure. Transfer legality is conservative and depends on memref stride metadata; tensor sources are rejected because stride assumptions would be implicit. Shape arithmetic can produce zero tiles for small or incompatible shapes, causing failure.

## Test/build signals
Tests should cover role inference from `vector.contract`, register type inference for f16/f32/f64/int8/int4/i32 operands, lane/value coordinate maps, transposed and non-transposed ldmatrix params, and transfer-read/write legality rejection paths. Build signals come from the `MLIRNVGPUUtils` target and users linking affine/vector/NVVM dependencies.
