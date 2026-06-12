# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Transforms/Simplify.h

## Purpose
Declares Shard simplification pattern population and provides a reusable template for all-reduce endomorphism simplification.

## Important APIs/data structures
- `populateAllReduceEndomorphismSimplifyPatterns<AlgebraicOp>` transforms algebraic operations over matching `all_reduce` results into an `all_reduce` of the algebraic operation.
- `populateSimplifyPatterns` and `populateFoldingPatterns` add Shard-specific rewrite/folding patterns.
- Uses `EndomorphismSimplification` with lambdas that identify all-reduce input/result and algebraic op operands/result.

## Control flow
Pattern population installs rewrites into a `RewritePatternSet`. During greedy application, matching all-reduce users are rewritten only when reductions, attributes, element types, and one-use constraints align.

## Dependencies
Depends on Shard ops, pattern matching, generic endomorphism simplification, LLVM casting, and standard utility headers.

## Integration points
Used by the `shard-simplify` pass and by clients that want Shard folding patterns in custom pipelines.

## Risks
The template refuses all-reduce ops with additional uses to avoid duplicating semantics, so optimization opportunities may be missed. Symbol-defining ops must not be changed while using cached `SymbolTableCollection`.

## Test/build signals
Tests should verify sum/min/max/product-like endomorphism rewrites, non-rewrite cases with extra uses or mismatched attributes, and folding patterns such as static grid shape folding.
