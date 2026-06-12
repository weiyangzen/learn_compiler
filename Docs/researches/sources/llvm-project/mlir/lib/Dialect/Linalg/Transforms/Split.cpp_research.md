# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Split.cpp

## Purpose

This file implements splitting of a `TilingInterface` operation along one iteration-space dimension. It creates two tiled parts around a split point and replaces the original op with the second part's results after threading first-part results into the second part's destinations.

## Important APIs/data structures

- `linalg::splitOp` is the public entry point and returns the first and second split `TilingInterface` operations.
- `createSplitPart` builds one tiled part using `getTiledImplementation` and inserts produced tile results back into destination tensors with `tensor.insert_slice`.
- The implementation uses `Range`, `OpFoldResult`, `tensor::getOrCreateDestinations`, and `TilingInterface::getResultTilePosition`.

## Control Flow

`splitOp` obtains the target operation's iteration domain and rejects out-of-range dimensions by returning the original op and a null second op. It computes offsets and sizes, clamps the requested split point with an affine min, then calculates the remaining size for the second part. If the remaining size is statically zero, it returns without rewriting.

The first part is built as a tile covering the original offset and clamped split size, inserting its results into the original destination tensors. The original op is then modified in place so its destination operands point to the first results. The second part is built from the updated destinations, using the offset after the first part and the remaining size. If both parts are valid, the original op is replaced by the second part's inserted results.

## Dependencies

The file depends on affine ops, Linalg transform declarations, static value utilities, affine expressions, attributes, op definitions, `TilingInterface`, and tensor slice insertion utilities.

## Integration Points

This helper is reusable by transform dialect or Linalg pipelines that need to isolate a prefix and suffix of an operation's iteration space. It relies only on `TilingInterface`, so it is not limited to concrete `LinalgOp` classes.

## Risks

The helper assumes `getTiledImplementation` returns exactly one tiled op. It mutates the original op's destination operands before creating the second part, so failure paths must be considered by callers. Dynamic zero remaining-size cases are not eliminated statically. Incorrect result tile positions would corrupt destination tensor assembly.

## Test/build signals

Build signals include linkage with tiling-interface and tensor slice APIs. Test signals should cover valid split points, split points past the iteration size, zero static remainder, out-of-range dimensions, tensor result insertion offsets, dynamic split points, and failure when a tiled implementation cannot produce a single tiled op.
