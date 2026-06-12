# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Transforms/Passes.h

## Purpose
Exposes Affine transform pass constructors, pass registration, fusion mode enum, and selected rewrite pattern population APIs.

## Important APIs/data structures
`FusionMode` selects greedy, producer-consumer, or sibling fusion. Constructors create passes for simplification, LICM, parallelization, memref raising, loop normalization, data copy generation, scalar replacement, coalescing, fusion, tiling, unroll, unroll-jam, DMA pipelining, and affine index expansion. `populateAffineFoldMemRefAliasOpPatterns` exposes patterns directly.

## Control flow
Clients either register generated passes, create pass instances programmatically, or add patterns to a rewrite set. Some constructors accept explicit options while overloads rely on command-line pass options.

## Dependencies
Includes function interfaces and pass infrastructure; forward-declares func and memref dialect classes plus `AffineForOp`.

## Integration points
Central C++ entry point for Affine pass pipelines and tools embedding Affine transformations.

## Risks
Several APIs return generic `std::unique_ptr<Pass>` versus operation/interface-specific pass types; callers must add them to compatible pass managers. Option defaults in constructors and `Passes.td` must remain consistent.

## Test/build signals
Pass registration should expose all pass names. Programmatic construction tests should cover overloads, and pipeline tests should validate pass behavior with generated options.
