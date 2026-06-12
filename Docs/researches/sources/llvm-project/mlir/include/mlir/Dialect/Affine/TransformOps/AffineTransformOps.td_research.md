# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/TransformOps/AffineTransformOps.td

## Purpose
Defines Transform dialect operations that invoke Affine simplification and vectorization transforms.

## Important APIs/data structures
Declares concrete op type handle `Transform_AffineForOp` and transform ops `transform.affine.simplify_bounded_affine_ops`, `transform.affine.simplify_min_max_affine_ops`, and `transform.affine.super_vectorize`.

## Control flow
Transform ops consume or read handles, validate attributes, and delegate to Affine simplification/vectorization implementations. The bounded simplifier uses supplied lower/upper bounds for handle-mapped index values.

## Dependencies
Includes Transform dialect definitions, transform interfaces/types, side-effect interfaces, and op base definitions.

## Integration points
Lets transform scripts target affine.min/max and affine.for operations without hard-coding C++ pass pipelines.

## Risks
Handle payload expectations are strict: target ops must match supported op kinds and bounded values must be single-result index operations. Attribute lengths for vector sizes and bounds require verifier coverage.

## Test/build signals
Tests should cover parsing assembly formats, verifier errors, transform success/silent failure/definite failure modes, and vectorization generation of vector dialect operations.
