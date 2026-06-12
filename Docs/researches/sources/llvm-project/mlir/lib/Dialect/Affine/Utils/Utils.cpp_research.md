# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Utils/Utils.cpp

## Purpose

This file implements miscellaneous transformation utilities for the MLIR Affine dialect. Its scope is broad: affine expression expansion into `arith` operations, affine loop normalization and parallelization, affine.if hoisting, scalar replacement over affine memory accesses, memref layout normalization, memref use remapping, affine computation slicing, and index linearization/delinearization helpers. The file is a utility implementation layer behind `mlir/Dialect/Affine/Utils.h`; it is not a standalone pass, but provides reusable building blocks consumed by affine transforms and other dialect utilities.

## Important APIs/data structures

The main exported APIs are `expandAffineExpr`, `expandAffineMap`, `affineParallelize`, `hoistAffineIfOp`, `substWithMin`, `normalizeAffineParallel`, `normalizeAffineFor`, `hasNoInterveningEffect`, `affineScalarReplace`, both overloads of `replaceAllMemRefUsesWith`, `createAffineComputationSlice`, `normalizeMemRef`, `normalizeMemRefType`, `getDivMod`, `delinearizeIndex`, and `linearizeIndex`.

Important local helpers include `AffineApplyExpander`, which recursively lowers `AffineExpr` trees to `arith` operations; `promoteIfBlock`, `getOutermostInvariantForOp`, and the local `hoistAffineIfOp` helper for affine.if movement; dependence helpers such as `mustReachAtInnermost` and `mayHaveEffect`; memory optimization helpers `forwardStoreToLoad`, `findUnusedStore`, and `loadCSE`; tiled-layout helpers such as `getTileSizePos`, `isNormalizedMemRefDynamicDim`, and `createNewDynamicSizes`; and `composedAffineMultiply` for folded affine arithmetic over `OpFoldResult`.

The file works heavily with `AffineMap`, `AffineExpr`, `AffineValueMap`, `IntegerSet`, `FlatAffineValueConstraints`, `MemRefAccess`, `AffineReadOpInterface`, `AffineWriteOpInterface`, `AffineMapAccessInterface`, `MemoryEffectOpInterface`, `DominanceInfo`, `PostDominanceInfo`, `AliasAnalysis`, `OpFoldResult`, and `SmallVector`.

## Control Flow

Affine expression expansion flows through `AffineApplyExpander::visit*Expr`. Add, multiply, and constants lower directly to `arith` ops. Mod, floor-div, and ceil-div are expanded with signed remainder/division plus correction selects and reject statically known non-positive divisors. `expandAffineMap` applies that visitor to every map result and fails if any result cannot be expanded.

Loop utilities first test cheap success or bailout conditions. `normalizeAffineParallel` skips min/max bounds and already-normal loops, computes ranges as upper-lower, rewrites IV uses through `affine.apply`, then resets lower bounds to zero and steps to one. `normalizeAffineFor` optionally promotes single-iteration loops, requires a single lower-bound result, computes new upper bounds from the lower/upper difference and original step, rewrites the IV through an affine.apply, and normalizes lower bound and step.

`hoistAffineIfOp` canonicalizes the affine.if first, detects whether it folded away, finds the highest affine loop/if parent whose IVs are not used by the condition, clones the crossed subtree into an else branch, promotes the relevant then/else blocks, and greedily canonicalizes the result.

Scalar replacement walks a function three times: store-to-load forwarding, dead-store elimination, then load CSE. Each transformation filters candidates by equivalent `MemRefAccess`, dominance/postdominance, dependence reachability, type equality, alias analysis, and absence of intervening memory effects.

Memref replacement and normalization are staged. `replaceAllMemRefUsesWith` collects eligible users, rewrites dereferencing operations by composing old maps and remapping indices into a new memref layout, and handles non-dereferencing users only when allowed. `normalizeMemRef` creates an identity-layout replacement allocation or reinterpret cast, rewrites uses through the old layout map, and erases the old op on success. Index helpers build affine div/mod or stride-based linearization/delinearization chains.

## Dependencies

The implementation depends on Affine analysis and IR headers, Affine loop utilities, Arith utilities, Func and MemRef dialect IR, indexing utilities, affine expression visitors, dominance/postdominance, IR mapping, integer sets, greedy pattern rewriting, and LLVM ADT helpers. It uses `arith` operations as the concrete lowering target for expanded affine arithmetic and relies on Presburger/affine constraint machinery for dependence and layout-shape reasoning.

## Integration Points

The file integrates Affine utilities with loop transformation code, memref layout normalization, affine scalar replacement, and dialects that expose affine read/write/map-access interfaces. `affineParallelize` bridges affine.for reductions into affine.parallel. `normalizeMemRef` and `replaceAllMemRefUsesWith` are key for transforms that change memref layout while preserving indexing semantics. `hasNoInterveningEffect` is templated and explicitly instantiated for read-effect checks, making it reusable by other affine optimizations.

## Risks

Many transformations are intentionally conservative and may fail rather than rewrite when aliasing, non-affine users, unsupported dynamic layouts, unknown bounds, or non-normalizable users are present. The expression expander assumes affine division/modulo positive RHS semantics; a missed non-positive dynamic divisor would rely on upstream affine validity. Scalar replacement depends on exact access equivalence plus dominance/postdominance and may miss valid optimizations, while any bug in memory-effect traversal or alias callbacks could create miscompiles. Memref normalization assumes one-to-one layout maps and only supports dynamic memrefs for recognized tiled-layout maps, so broadening it requires care. Rewriting operations by reconstructing `OperationState` is sensitive to operand order, map attributes, and operations with multiple memref uses.

## Test/build signals

Build coverage comes from compiling the Affine dialect utilities library that owns this source. Runtime test signals should include affine loop normalization tests, affine.if hoisting/canonicalization tests, affine scalar replacement/load-store forwarding tests with aliasing and nested affine scopes, memref layout normalization tests for static and tiled dynamic layouts, and index linearization/delinearization tests. Important negative tests include non-positive affine div/mod expansion, non-normalizable memref escapes, multiple dereferencing memref uses in one op, unsupported dynamic layout maps, and side-effecting operations between candidate loads/stores.
