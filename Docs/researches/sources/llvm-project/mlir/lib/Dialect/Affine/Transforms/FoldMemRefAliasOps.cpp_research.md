# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/FoldMemRefAliasOps.cpp

## Purpose
This file implements affine-specific folding patterns for affine loads and stores through memref aliasing/view operations. It rewrites affine accesses on `memref.subview`, `memref.expand_shape`, and `memref.collapse_shape` results into affine accesses on the underlying source memref with remapped indices.

## Important APIs/data structures
The utility `expandToUnderlyingIndices` composes an affine access map with its operands to get concrete index values. Six rewrite patterns handle load/store combinations for subview, expand_shape, and collapse_shape. The public pattern hook is `populateAffineFoldMemRefAliasOpPatterns`, and the pass wrapper is `AffineFoldMemRefAliasOpsPass`.

## Control Flow
Each load/store pattern checks whether the accessed memref is defined by the relevant alias op. If so, it expands the affine map into source-level index values, then calls the appropriate resolver: `resolveIndicesIntoOpWithOffsetsAndStrides` for subview, `memref::resolveSourceIndicesExpandShape` for expand_shape, or `memref::resolveSourceIndicesCollapseShape` for collapse_shape. The original affine load/store is replaced with a new affine load/store on the alias source. The pass populates all six patterns and applies them greedily.

## Dependencies
The file depends on affine IR, affine view-like interface utilities, affine pass declarations, arith index utility helpers, memref IR and memref index resolution utilities, affine maps, and the greedy rewrite driver.

## Integration Points
`populateAffineFoldMemRefAliasOpPatterns` can be reused by canonicalization or conversion pipelines that want affine-aware alias folding. The pass runs on the current operation and preserves affine load/store form, enabling further affine analysis after view folding.

## Risks
The patterns assume affine access indices start in bounds when resolving expand/collapse shapes, passing `startsInbounds=true`. Unsupported alias producers are ignored. Rewriting through complex dynamic shapes depends on the memref utility functions producing valid source indices. The pass ignores greedy rewrite failure, so non-convergence is not signaled.

## Test/build signals
Tests should cover affine load/store folding through subview offsets and strides, dropped dimensions, expand_shape and collapse_shape reassociation, dynamic indices, and cases with non-alias producers that must remain unchanged. Build signals require affine, memref utils, arith utils, and greedy rewriting.
