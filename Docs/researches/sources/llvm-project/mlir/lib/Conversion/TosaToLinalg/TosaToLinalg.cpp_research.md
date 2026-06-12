# Research: sources/llvm-project/mlir/lib/Conversion/TosaToLinalg/TosaToLinalg.cpp

## Purpose
This file implements generic TOSA-to-Linalg lowering patterns for non-named operations and operations best represented as `linalg.generic`, tensor, arith, math, index, and SCF constructs. It covers elementwise ops, reductions, rescale, resize, identity, reverse, tile, argmax, gather, table lookup, and FFT/RFFT forms.

## Important APIs/data structures
The exported API is `mlir::tosa::populateTosaToLinalgConversionPatterns`. Major pattern classes include `PointwiseConverter`, `RescaleConverter`, `GenericResizeConverter`, `ResizeUnaryConverter`, `MaterializeResizeBroadcast`, `IdentityNConverter`, `ReduceConverter`, `ReverseConverter`, `TileConverter`, `ArgMaxConverter`, `GatherConverter`, `TableConverter`, `RFFT2dConverter`, and `FFT2dConverter`. Important helpers compute elementwise bodies, dynamic broadcast shapes, reduction initial values, reduction bodies, dynamic dimensions, quantized zero-point extension, and affine maps.

## Control Flow
Elementwise lowering first validates ranked operands/results, computes a target broadcast shape, materializes dynamic broadcasts with `scf.if` and `linalg.generic` where necessary, then emits a final `linalg.generic` body selected by the concrete TOSA op. Reduction lowering creates initialized tensors and reduction iterator maps, then expands back to TOSA's keep-dimension result shape. Rescale builds a generic op over input, multiplier, shift, and dynamic zero-point operands, emits `tosa.apply_scale`, clamps, and truncates. Resize has multiple patterns with different benefits for degenerate 1x1, broadcast-materialization, and general nearest/bilinear cases. FFT lowerings build reduction-style `linalg.generic` operations with sine/cosine math.

## Dependencies
The file depends on Arith, Index, Linalg, Math, SCF, Tensor, TOSA IR, TOSA conversion utilities, reshape/static value utilities, matchers, and dialect conversion.

## Integration Points
`TosaToLinalgPass.cpp` installs these patterns after type conversion. Several lowerings intentionally leave or create operations consumed by later passes, such as `tosa.apply_scale`, `tosa.cast`, tensor reshapes, and canonicalization opportunities.

## Risks
Broadcasting and dynamic shape handling are complex and can introduce dominance or shape-cast issues. Quantized rescale depends on exact rounding, zero-point, signedness, and saturation semantics. Resize requires compile-time constant scale/offset/border values. FFT implementations are direct generic computations and may be expensive compared with specialized libraries.

## Test/build signals
Build signals come from `MLIRTosaToLinalg` and its dialect links. Tests should cover ranked-only failure cases, dynamic broadcasting, integer and floating elementwise bodies, NaN modes, all reduction initial values, quantized rescale variants, resize degenerate/general cases, gather/table indexing, and FFT result shapes.
