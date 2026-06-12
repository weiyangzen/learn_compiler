# Research: sources/llvm-project/mlir/lib/Conversion/TosaToTensor/TosaToTensor.cpp

## Purpose
This file implements TOSA-to-Tensor conversion patterns for reshape, slice, pad, and concat operations.

## Important APIs/data structures
The key patterns are `ReshapeConverter`, `SliceConverter`, `PadConverter`, and `ConcatConverter`. Helper functions infer intermediate reshape types, build reassociation maps, and create `tensor.collapse_shape`/`tensor.expand_shape`. The exported API is `mlir::tosa::populateTosaToTensorConversionPatterns`.

## Control Flow
Reshape lowering reads the static TOSA shape, infers cast/collapse/expand/result types, emits a collapse-expand pair, and casts to the converted result type. Slice lowering requires constant start and size tensors, converts `-1` sizes into dynamic sizes computed from `tensor.dim`, emits `tensor.extract_slice`, and removes now-dead const-shape ops. Pad lowering requires static padding, extracts the scalar pad constant, and creates `tensor.pad`. Concat lowering computes per-input axis offsets, creates a result `tensor.empty`, then inserts each operand with `tensor.insert_slice`.

## Dependencies
The file depends on Arith, Arith utilities, Tensor IR, TOSA IR, TOSA conversion utilities, pattern rewriting, dialect conversion, LLVM STL extras, and numeric utilities.

## Integration Points
`TosaToTensorPass.cpp` installs these patterns after TOSA type conversion. The broader TOSA-to-Linalg pass intentionally leaves concat/reshape/slice/pad legal so this pass can handle them.

## Risks
Reshape has special handling for 0D and dynamic shapes to avoid bufferization-hostile collapse forms. Slice and pad require static shape operands. Concat assumes ranked result type and computes dynamic result dimensions from operands.

## Test/build signals
Tests should cover 0D reshape, placeholder `-1` inference, dynamic/static reshape combinations, dynamic slice size from `-1`, dead const-shape cleanup, nonzero pad constants, and concat offsets along different axes.
