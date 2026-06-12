# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/memref.js

## Purpose
This module adds parsing rules for many MLIR memref dialect operations.

## Important APIs/Data Structures
Exports `memref_dialect`, covering alignment, allocation, casts, copy, shape transforms, dealloc, dim, load/store, prefetch, rank, realloc, reinterpret cast, reshape, subview, and view. Named fields capture memrefs, indices, dynamic sizes, reassociation, offsets, sizes, strides, and return types.

## Control Flow
Each operation is matched by literal name and parsed according to a hand-written custom assembly sequence. Optional clauses such as symbol operands and dynamic result size are represented with `optional(...)`.

## Dependencies
Uses common rules for value uses, parenthesized value lists, dense index lists, nested index lists, attributes, function/type annotations, and prefetch attributes.

## Integration Points
Imported by `grammar.js`, allowing memref-heavy MLIR to parse with structured fields.

## Risks
Several custom forms are simplified; for example dynamic index list syntax is approximated by `_dense_idx_list`. Operation syntax changes in MLIR can quickly make these hand-written rules stale.

## Test/Build Signals
Tree-sitter tests should cover allocation, load/store, subview, reinterpret cast, prefetch, and shape-changing ops with optional clauses.
