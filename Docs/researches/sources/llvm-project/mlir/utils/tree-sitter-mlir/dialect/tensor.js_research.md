# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/dialect/tensor.js

## Purpose
This module adds tree-sitter parsing for selected MLIR tensor dialect operations.

## Important APIs/Data Structures
Exports `tensor_dialect`, covering empty, cast, dim, collapse/expand shape, extract/insert, slice ops, from_elements, gather/scatter, pad, reshape, splat, pack/unpack, generate, rank, and yield. Named fields identify sources, destinations, indices, offsets, sizes, strides, region bodies, attributes, and returns.

## Control Flow
Literal operation names dispatch to sequences matching the expected custom assembly syntax. Optional clauses model flags and attributes such as `unique`, `nofold`, padding values, outer dimension permutation, and inner tiling.

## Dependencies
Uses common grammar rules for value uses/lists, dense and nested index lists, attributes, regions, type and function annotations, and tensor-specific dialect attributes from `grammar.js`.

## Integration Points
Imported by `grammar.js` to parse tensor operations in custom-operation mode.

## Risks
Dynamic index lists and pack/unpack clauses are approximated. `tensor.rank` and `tensor.yield` are grouped with the same field name `tensor`, which may be semantically awkward for yield.

## Test/Build Signals
Tree-sitter tests should include slice operations, pad/generate regions, gather/scatter, pack/unpack, and simple rank/yield forms.
