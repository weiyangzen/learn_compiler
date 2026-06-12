# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/InlineScalarOperands.cpp

## Purpose
This file inlines scalar-like Linalg generic input operands into the body of the `linalg.generic`. A scalar operand is represented here as a DPS input whose indexing map is constant. Removing such operands can simplify generic signatures and expose constant tensor element extraction directly in the payload.

## Important APIs/data structures
The central pattern is `InlineScalarOperands`, an `OpRewritePattern<GenericOp>`. The exported population function is `mlir::linalg::populateInlineConstantOperandsPatterns`, and the pass is `LinalgInlineScalarOperandsPass`.

The rewrite uses constant affine maps, `arith::ConstantIndexOp`, `tensor::ExtractOp`, cloned Linalg regions, and block argument erasure.

## Control Flow
The pattern only applies to pure tensor `GenericOp`s. It scans input operands and records those whose indexing map is constant. Non-scalar inputs and all outputs are copied into new operand and indexing-map lists. It creates a new `GenericOp`, clones the old region into it, then walks scalar operand indices in reverse so argument numbering remains stable. For tensor scalar operands, it creates constant index values from the map and emits `tensor.extract`; for non-tensor scalar operands, it uses the operand value directly. It replaces uses of each scalar block argument and erases the argument, then replaces the old op with the new results.

## Dependencies
The file depends on Linalg passes, arith, func, Linalg IR, transform declarations, affine map/expr APIs, and greedy pattern rewrite infrastructure.

## Integration Points
This pass is a cleanup/normalization utility for tensor Linalg generics. It can run before fusion, canonicalization, or lowering to avoid carrying constant-index scalar inputs through the operation interface.

## Risks
It handles only pure tensor semantics. Because the region is cloned before argument erasure, reverse-order removal is required to keep indices correct. For ranked tensor operands, constant map results must be valid extraction indices for the scalar value being used.

## Test/build signals
Tests should cover tensor scalar extraction, scalar non-tensor operands, multiple scalar operands with reverse argument erasure, and preservation of output maps/results. Negative tests should include buffer semantics and non-constant input indexing maps.
