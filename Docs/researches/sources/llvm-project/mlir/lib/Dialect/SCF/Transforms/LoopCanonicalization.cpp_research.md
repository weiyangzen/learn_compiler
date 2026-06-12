# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/LoopCanonicalization.cpp

## Purpose
This file provides cross-dialect canonicalization patterns for `scf.for` loops that cannot live as ordinary canonicalizers because they depend on affine, memref, tensor, and SCF utilities. It folds dimension queries through shape-preserving loop iter args/results and canonicalizes affine min/max operations in known loop contexts.

## Important APIs/data structures
- `populateSCFForLoopCanonicalizationPatterns(RewritePatternSet &)` registers the reusable pattern set.
- `SCFForLoopCanonicalization` is the pass wrapper using greedy pattern application.
- `isShapePreserving(ForOp, int64_t)` is a conservative recursive analysis over yielded values.
- `DimOfIterArgFolder<tensor::DimOp|memref::DimOp>` rewrites `dim` of loop region iter args to the corresponding init arg.
- `DimOfLoopResultFolder<tensor::DimOp|memref::DimOp>` rewrites `dim` of loop results to the corresponding init arg.
- `AffineOpSCFCanonicalizationPattern<AffineMinOp|AffineMaxOp>` delegates to `scf::canonicalizeMinMaxOpInLoop`.

## Control Flow
The pass builds a rewrite pattern set and applies it greedily to the parent operation. Shape-preserving checks walk from a yielded value back toward the matching region iter arg, allowing `tensor.insert_slice` destinations and nested shape-preserving `scf.for` results as recognized forwarding cases. If shape preservation is proven, `tensor.dim` or `memref.dim` source operands are modified in place to use the loop init arg. Affine min/max patterns canonicalize using SCF loop-range matching utilities.

## Dependencies
The file depends on affine ops, memref and tensor dim ops, SCF IR, SCF pattern declarations, affine canonicalization utilities, MLIR pattern rewriting, greedy rewrite driver, and `llvm::TypeSwitch`.

## Integration Points
The population function lets other passes compose these canonicalizations without running the standalone pass. The pass factory `createSCFForLoopCanonicalizationPass()` exposes the patterns in pass pipelines. The canonicalizations are useful after loop tiling, loop peeling, tensor slice insertion, and other transforms that create iter args whose shapes are invariant but obscured.

## Risks
`isShapePreserving` is conservative and only recognizes a small set of forwarding forms; legal cases outside those patterns are missed. Incorrectly extending it could miscompile dynamic-shape IR by folding `dim` through an iter arg whose runtime shape changes. Greedy application may interact with other cross-dialect rewrites, so tests should check fixed-point behavior rather than single-step rewriting.

## Test/build signals
Tests should cover `tensor.dim` and `memref.dim` on region iter args and loop results, negative cases where the yield is not shape-preserving, nested shape-preserving loops, and affine min/max canonicalization under `scf.for` or `scf.parallel`. Build signals include availability of affine, memref, tensor, SCF, and transform libraries.
