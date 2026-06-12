# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/ResolveShapedTypeResultDims.cpp

## Purpose
This file implements patterns and passes that resolve `memref.dim` and `tensor.dim` of operation results into shape computations from the defining operation. It supports both older `InferShapedTypeOpInterface` reification and `ReifyRankedShapedTypeOpInterface`-based dimension reification.

## Important APIs/data structures
Pattern templates include `DimOfShapedTypeOpInterface` and `DimOfReifyRankedShapedTypeOpInterface`. `IterArgsToInitArgs` rewrites `tensor.dim` on `scf.forall` shared output block arguments to the tied init value. Population hooks are `populateResolveRankedShapedTypeResultDimsPatterns` and `populateResolveShapedTypeResultDimsPatterns`.

## Control Flow
For interface-based result dims, the pattern requires the dim source to be an op result and the dim index to be constant. The `InferShapedTypeOpInterface` path calls `reifyReturnTypeShapes` and extracts the requested index from the result shape tensor. The ranked reify path calls `reifyDimOfResult`, cleans up any IR inserted during a failed reification attempt to preserve rewrite invariants, and replaces the dim with a constant or SSA index. The passes apply these patterns greedily and optionally fail when the iteration limit is hit.

## Dependencies
The file depends on Affine IR, Arith IR and utilities, MemRef IR and transforms, SCF, Tensor IR, infer type interfaces, and the greedy rewrite driver.

## Integration Points
Two generated passes are defined: `ResolveRankedShapeTypeResultDimsPass` and `ResolveShapedTypeResultDimsPass`. The broader shaped-type pass includes both ranked and older shaped-type patterns. The tensor dim TODO indicates some functionality may eventually move to the Tensor dialect.

## Risks
Only constant dimension indices are handled. Some reification implementations may create temporary ops before failing, which is why rollback cleanup is explicit and delicate. `IterArgsToInitArgs` is limited to `scf.forall`, not generic loop-like interfaces, because loop-carried tensor shapes can change.

## Test/build signals
Tests should check memref and tensor dim replacement, failed reification cleanup, pattern iteration limit diagnostics, `scf.forall` shared_outs forwarding, and non-constant index rejection. Build signals include SCF and Tensor dependencies in the MemRef transforms library.
