# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Utils.h

## Purpose
Declares high-level Affine dialect utilities for parallelization, affine-if hoisting, vectorization, scalar replacement, loop normalization, memref replacement/normalization, affine expression expansion, index linearization, and memory-effect checks.

## Important APIs/data structures
`VectorizationStrategy` maps loops to vector dimensions and reductions. `ReductionLoopMap` stores loop reductions. `AffineValueExpr` and `AffineBuilder` provide compact helpers for building folded affine expressions. Other APIs include `affineParallelize`, `vectorizeAffineLoops`, `normalizeAffineFor`, `replaceAllMemRefUsesWith`, `normalizeMemRef`, `expandAffineMap`, `delinearizeIndex`, and `linearizeIndex`.

## Control flow
Utilities analyze affine loops and memory uses, then rewrite IR by creating affine.parallel ops, vector transfers, normalized bounds, remapped memref accesses, arithmetic expansions, or affine.apply/min/max helpers.

## Dependencies
Includes alias analysis, affine analysis, affine ops, op definitions, and forward declarations for dominance, post-dominance, func, and memref ops.

## Integration points
Used by Affine parallelization, super-vectorization, scalar replacement, simplification, data copy/fusion utilities, and lowering passes.

## Risks
Memref replacement can fail when non-dereferencing uses escape unless allowed. Normalization and vectorization rely on affine legality assumptions; reduction vectorization is currently limited. Memory-effect checks depend on caller-provided alias reasoning.

## Test/build signals
Tests should cover affine.for to affine.parallel conversion with reductions, if hoisting/folding, vectorization strategies, scalar replacement with alias analysis, memref remapping with extra indices, and index expansion helpers.
