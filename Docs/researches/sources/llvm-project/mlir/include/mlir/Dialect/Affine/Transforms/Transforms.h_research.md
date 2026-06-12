# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Transforms/Transforms.h

## Purpose
Declares lower-level Affine rewrite and materialization helpers used by passes and transform ops.

## Important APIs/data structures
APIs lower affine index ops, populate expansion/simplification patterns, reorder affine.apply operands by hoistability, decompose affine.apply, reify value/dimension bounds, materialize computed bounds, and simplify affine min/max ops.

## Control flow
Pattern-population functions fill rewrite sets. Lowering functions replace high-level affine index ops with arithmetic or affine.apply forms. Bounds helpers query `ValueBoundsConstraintSet` and materialize results as Affine dialect IR.

## Dependencies
Uses `ValueBoundsOpInterface`, MLIR support classes, rewrite infrastructure, affine map/value forward declarations, and Presburger bound types.

## Integration points
Used by Affine index expansion passes, simplify-with-bounds, transform dialect affine simplification ops, and canonicalization-oriented pipelines.

## Risks
Bounds reification depends on stop conditions and external interface implementations; unsupported owners lead to failure. Decomposition can be undone by canonicalization that recomposes affine.apply chains.

## Test/build signals
Tests should cover lowering to arithmetic and affine.apply, simplify-with-bounds patterns, hoistability ordering, computed-bound materialization, and min/max simplification convergence/failure.
