# Research: sources/llvm-project/mlir/lib/Dialect/Quant/Transforms/LowerQuantOps.cpp

## Purpose
This file implements the `LowerQuantOps` pass, rewriting `quant.qcast` and `quant.dcast` into lower-level arith, tensor, shape, linalg, and `quant.scast` operations.

## Important APIs/data structures
Important APIs include helpers for scalar/tensor shape/type handling, unranked tensor flatten/restore, materializing per-channel and sub-channel scales/zero-points, `clampScalarOrTensor`, float/integer conversion helpers, `quantizeValue`, `dequantizeValue`, `convertRanked`, `convertPerLayer`, `convertPerChannel`, `convertSubChannel`, `convertQuantized`, conversion patterns for `DequantizeCastOp` and `QuantizeCastOp`, `LowerQuantOps::runOnOperation`, and `populateLowerQuantOpsPatterns`. Key data structures include `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `UniformQuantizedSubChannelType`, `OpFoldResult` shapes, `DenseElementsAttr`, `linalg::GenericOp`, `tensor::ReshapeOp`, and MLIR dialect conversion targets.

## Control Flow
The pass registers conversion patterns, marks the Quant dialect illegal except `StorageCastOp`, and applies partial conversion. `qcast` conversion computes stored integer values by dividing by scale, adding zero point when nonzero, converting float to signed/unsigned integer, and clamping to explicit storage bounds. `dcast` conversion storage-casts the quantized input to storage type, converts integer to float, subtracts zero point when needed, and multiplies by scale. Per-layer lowering uses scalar constants splatted for tensors. Per-axis lowering uses a `linalg.generic` indexed by the channel axis. Sub-channel lowering uses affine floor-div expressions from block sizes to index scale/zero-point tensors. Unranked per-layer/per-channel tensors are reshaped to ranked forms and restored afterward.

## Dependencies
The implementation depends on Arith, Func, Linalg, Quant IR/types, generated Quant pass declarations, Shape, Tensor, matchers, pattern rewriting, and dialect conversion.

## Integration Points
This is the bridge from abstract Quant cast operations to executable primitive operations. It relies on Quant op/type verification for shape correctness and leaves `quant.scast` legal as the boundary between quantized and storage representations.

## Risks
The lowering assumes ranked input for sub-channel quantization and only has explicit unranked handling for per-layer and per-channel paths. Integer conversion semantics use direct `arith.fptosi/fptoui` without explicit rounding mode control beyond the op semantics. Per-axis and sub-channel `linalg.generic` indexing must match verifier-enforced scale shapes. Storage bound clamping only occurs when bounds differ from storage defaults.

## Test/build signals
Tests should cover qcast and dcast lowering for scalar, ranked tensor, unranked tensor, per-layer, per-axis, and sub-channel cases; signed and unsigned storage; nonzero and zero zero-points; explicit storage bounds; dynamic shapes; and illegal leftover Quant ops after conversion. Build signals include availability of generated pass definitions and linked Arith/Linalg/Shape/Tensor dialects.
