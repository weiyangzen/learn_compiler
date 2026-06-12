# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/ComposeSubView.cpp

## Purpose

This file provides a rewrite pattern that composes a `memref.subview` of another `memref.subview` into a single `memref.subview`. The goal is to simplify view chains while preserving the final slice type.

## Important APIs/data structures

- `ComposeSubViewOpPattern` is an `OpRewritePattern<memref::SubViewOp>`.
- `populateComposeSubViewPatterns` is the public pattern registration function.
- The pattern manipulates mixed offsets/sizes/strides as `OpFoldResult`.
- Dynamic composed offsets are materialized with `affine::AffineApplyOp`.
- Replacement uses `memref::SubViewOp::create` with the original result type.

## Control Flow

The pattern matches a `SubViewOp` whose source is also a `SubViewOp`. It rejects cases where the source subview is rank-reducing because the offset/size/stride lists no longer have one-to-one rank correspondence.

It then computes composed strides as the product of the two static stride lists; dynamic strides are not supported and cause failure. For each dimension, the resulting size is the outer subview's size. The resulting offset is `sourceOffset + opOffset * sourceStride`. Static offsets are folded into integer attributes, while dynamic offsets are represented by an affine apply over symbol operands.

Finally, the pattern replaces the outer subview with a new subview of the original source. The inner subview is left for dead-code elimination if unused.

## Dependencies

The file depends on MemRef IR, Affine IR for `AffineApplyOp`, builtin attributes, op definitions, pattern rewriting, and dialect conversion headers.

## Integration Points

`populateComposeSubViewPatterns` is called by MemRef transform pipelines that want subview composition. The result relies on `SubViewOp` verification and type preservation; it keeps the original result type and rewires only the source and slice parameters.

## Risks

The pattern only supports static strides and non-rank-reducing source subviews. Dynamic stride composition and rank-reducing composition are explicitly skipped. Because dynamic offsets are emitted as affine applies, downstream pipelines must accept Affine dialect ops or later lower/canonicalize them. The pattern assumes validation elsewhere prevents an outer subview from exceeding its source bounds.

## Test/build signals

Tests should cover static offset composition, dynamic offset composition through `affine.apply`, stride multiplication, rejection of dynamic strides, rejection of rank-reducing source subviews, and preservation of the original result type. Build linkage must include Affine and MemRef dialects.
