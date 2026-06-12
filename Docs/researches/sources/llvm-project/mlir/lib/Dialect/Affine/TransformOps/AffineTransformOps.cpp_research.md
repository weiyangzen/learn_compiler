# Research: sources/llvm-project/mlir/lib/Dialect/Affine/TransformOps/AffineTransformOps.cpp

## Purpose
This file implements affine transform dialect operations that expose affine simplification and vectorization utilities as transform dialect payload transformations. It registers the affine transform extension and provides the runtime behavior for bounded min/max simplification, generic min/max simplification, and affine loop super-vectorization.

## Important APIs/data structures
Key transform ops are `SimplifyBoundedAffineOpsOp`, `SimplifyMinMaxAffineOpsOp`, and `SuperVectorizeOp`. `SimplifyBoundedAffineOpsOp` builds a `FlatAffineValueConstraints` object from transform handles, lower bounds, and exclusive upper bounds, then uses a local `SimplifyAffineMinMaxOp` rewrite pattern over `AffineMinOp` and `AffineMaxOp`. `SimplifyMinMaxAffineOpsOp` delegates to `mlir::affine::simplifyAffineMinMaxOps`. `SuperVectorizeOp` delegates to `vectorizeChildAffineLoops`. The file also defines `AffineTransformDialectExtension`, which registers generated transform ops and declares the affine and vector dialects.

## Control Flow
Verification first checks structural option consistency: bounded values must have matching lower and upper bound counts, and the fastest-varying pattern must match the vector size list. In `SimplifyBoundedAffineOpsOp::apply`, payload bounded-value handles are resolved to single-result index operations, constraints are built with inclusive MLIR Presburger bounds, and target payload ops are required to be affine min/max ops. The pass then creates canonicalization patterns plus constrained min/max simplification patterns and applies them greedily to existing and newly created ops. `SimplifyMinMaxAffineOpsOp::apply` similarly validates targets and reports a silenceable failure when no op changes. `SuperVectorizeOp::apply` vectorizes child affine loops for each target that is not already nested under an `AffineForOp`.

## Dependencies
The implementation depends on affine analysis (`FlatAffineValueConstraints`, `AffineValueMap`), affine transforms/utilities, transform dialect state/effects, vector dialect registration, and the greedy pattern rewrite driver. It also relies on generated transform op declarations from `AffineTransformOps.cpp.inc`.

## Integration Points
`registerTransformDialectExtension` installs the extension into a `DialectRegistry`. Transform effects declare handle consumption or read-only access and payload modification, which is important for transform dialect scheduling and verification. The ops integrate with the standalone affine simplification implementation in `SimplifyAffineMinMax.cpp` and the affine/vector loop utilities used by super-vectorization.

## Risks
The bounded simplification assumes bounded handles resolve to index-typed single-result operations and rejects target ops that are themselves constrained values. Upper bounds are interpreted as exclusive in the transform op but converted to inclusive Presburger bounds by subtracting one, so off-by-one mistakes in clients would directly affect simplification correctness. Greedy rewriting can fail to converge, which is surfaced as a definite transform failure.

## Test/build signals
Build coverage comes through `MLIRAffineTransformOps` and generated transform op includes. Useful tests should exercise verifier failures, no-change silenceable failures, constrained min/max replacement with `affine.apply`, listener-aware greedy rewrites, and vectorization option validation.
