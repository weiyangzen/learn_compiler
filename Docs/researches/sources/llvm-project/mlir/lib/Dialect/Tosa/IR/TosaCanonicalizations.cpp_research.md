# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/IR/TosaCanonicalizations.cpp

## Purpose
This file implements TOSA operation canonicalization patterns and fold methods. It simplifies padding around convolution/pooling, reduces no-op layout and elementwise operations, consolidates compatible operation chains, and folds constant tensor and shape computations.

## Important APIs/data structures
- Canonicalization pattern registration methods are defined for conv, depthwise conv, adaptive pooling, max pool, concat, transpose, clamp, slice, cast, and block-scaled cast ops.
- Pattern structs include `FoldPadToTensorOp`, adaptive pool conversions, `MaxPool2dIsNoOp`, `ConcatOptimization`, `ConsolidateTransposeOptimization`, `TransposeIsReshape`, `ClampIsNoOp`, `ClampClampOptimization`, `ConcatSliceOptimization`, `PadSliceOptimization`, `SliceDynamicSizeCanonicalization`, `NonNarrowingCastsOptimization`, and `CancellingBlockScaledCastsOptimization`.
- Folder helpers include `binaryFolder`, `unaryFolder`, arithmetic adaptor structs, `mulBinaryFolder`, shape-fold helpers, `foldToInputIfTypeMatches`, and zero/one splat predicates.
- Fold methods cover arithmetic, comparisons, cast, const, reductions, reshape, pad, resize, reverse, slice, select, tile, transpose, negate, abs, concat, reciprocal, dim, and TOSA shape ops.

## Control Flow
Canonicalization patterns first match structural opportunities, validate legality constraints, and rewrite to simpler TOSA or Tensor ops. Padding folds absorb `tosa.pad` into conv or max-pool pads when padding constants and kernel restrictions are compatible. Layout patterns remove single-input concat, combine consecutive transposes, or replace transpose with reshape when memory layout is unchanged. Slice patterns push slices through concat or pad when static slice metadata permits it and canonicalize inferable dynamic sizes. Cast patterns remove non-narrowing intermediate casts while avoiding TOSA-illegal type combinations and cancel matching block-scaled conversions.

## Dependencies
The file depends on Quant IR, Tensor IR, TOSA ops, TOSA conversion and quant utilities, dialect traits, builtin type interfaces, matchers, pattern rewriting, fold utilities, inlining utilities, and LLVM APFloat/APInt. It uses MLIR dense attributes, ranked tensor types, TOSA constant shape helpers, broadcast trait utilities, and quantized storage type helpers.

## Integration Points
Operation-specific `getCanonicalizationPatterns` methods are picked up by canonicalization passes for the corresponding TOSA ops. Fold methods are queried by MLIR folding and canonicalization infrastructure. The file is compiled into `MLIRTosaDialect`, making these simplifications available wherever the TOSA dialect is loaded.

## Risks
Many folds are intentionally conservative around dynamic shapes, non-static constants, unsupported element types, overflow, divide-by-zero, illegal fp8/bfloat/fp16 cast pairs, and TOSA version compatibility concerns. Some fold methods mutate operands in place, such as reshape-of-reshape and concat-of-concat, which relies on canonicalization infrastructure handling the returned result. Constant folding dense tensors is limited mostly to splats or static small cases to avoid uncontrolled IR growth.

## Test/build signals
Tests should cover pad absorption into conv/pool, adaptive pool conversion, max-pool no-op, concat and transpose simplifications, clamp no-op and clamp-chain merging, slice-through-concat/pad, dynamic slice size canonicalization, cast-chain legality, block-scaled cast cancellation, arithmetic and comparison constant folds, reshape/pad/resize/reverse/slice/select/tile/transpose/negate/abs/concat/reciprocal folds, and shape-op folds. Build coverage is through `MLIRTosaDialect` and requires the TOSA utility and Tensor/Quant dependencies declared by CMake.
