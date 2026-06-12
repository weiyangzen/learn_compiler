# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/BlockPackMatmul.cpp

## Purpose

This file implements a Linalg transform/pass that packs matmul-like operations into blocked tensor layouts and optionally transposes outer or inner block dimensions. It supports named matmul, batch matmul, and selected generic contractions.

## Important APIs/data structures

- `linalg::blockPackMatmul` is the main transformation entry point.
- `BlockPackMatmulOptions` supplies block factors, padding policy, MNK order, padded-size multiples, and transpose controls for LHS/RHS blocks.
- `PackResult` carries pack ops, unpack ops, and the packed Linalg op.
- `PackTransposeResult` carries transposed pack/unpack/Linalg operations after layout adjustment.
- `ControlBlockPackMatmulFn` lets passes or patterns decide options per Linalg op.
- `populateBlockPackMatmulPatterns` installs rewrite patterns for `GenericOp`, `MatmulOp`, and `BatchMatmulOp`.

## Control Flow

The transform rejects batch matmul ops with user-defined maps and rejects buffer semantics. It asks the control function for options, requires exactly three block factors, and if padding is disabled verifies full divisibility of requested MNK dimensions. It then calls `packMatmulGreedily` to create pack/unpack operations and the packed Linalg op.

After initial packing, it infers contraction dimensions and retrieves indexing maps from the packed generic op. It calls `transposePackedMatmul` first for LHS and then for RHS. That helper determines whether current outer/inner block positions already match the requested layout and calls `packTranspose` with the minimal needed outer and inner permutations.

The pass implementation builds a control function from pass options, populates the rewrite patterns, and applies them greedily to the operation.

## Dependencies

The file depends on Linalg passes, Linalg IR, transform helpers, Linalg utilities, pattern rewriting, greedy rewrite driving, and LLVM containers. It also depends on generated pass definitions from `Passes.h.inc`.

## Integration Points

`blockPackMatmul` is a reusable transform utility. The pattern population function allows other passes or transform ops to install the same rewrite behavior. The `LinalgBlockPackMatmul` pass exposes the transformation through MLIR's pass infrastructure.

## Risks

The implementation currently rejects memref pack operations and only supports tensor semantics. Generic matching is intentionally narrow and recognizes only simple matmul-like indexing maps. Full-tile validation requires constant ranges and constant tile sizes, so dynamic shapes are rejected when padding is disabled. The code assumes exactly three pack ops and one unpack op after greedy matmul packing.

## Test/build signals

Tests should cover named and generic matmul patterns, batch matmul without extended maps, padding-disabled divisibility failures, LHS/RHS inner and outer transpose options, and rejected buffer-semantics cases. Build signals include generation of the Linalg block-pack pass and successful compilation of pattern population calls.
