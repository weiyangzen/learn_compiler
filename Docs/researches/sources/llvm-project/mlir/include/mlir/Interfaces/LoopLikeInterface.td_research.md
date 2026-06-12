# Research: sources/llvm-project/mlir/include/mlir/Interfaces/LoopLikeInterface.td

## Purpose
This TableGen file defines `LoopLikeOpInterface`, a generic operation interface for querying and transforming loop-like operations. It supports loop-invariant code motion, loop bound manipulation, induction-variable introspection, single-iteration promotion, and loop-carried variable rewrites.

## Important APIs/Data Structures
Core methods include `isDefinedOutsideOfLoop`, `getLoopRegions`, `moveOutOfLoop`, `promoteIfSingleIteration`, induction/lower/upper/step queries, `getInitsMutable`, `getRegionIterArgs`, `getYieldedValuesMutable`, `getLoopResults`, `replaceWithAdditionalYields`, `getStaticTripCount`, induction variable type validation, and bound setters. Shared helpers tie inits, iter args, yielded values, and loop results together.

## Control Flow
Implementations expose loop body regions and optional loop-carried variable components. Defaults provide conservative failures or null optionals, while generated helpers derive single-IV/bound shortcuts and tie corresponding init, iter arg, yield, and result positions. Verification checks count consistency for exposed loop-carried components.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references MLIR `RewriterBase`, `OpFoldResult`, `APInt`, `Value`, `ResultRange`, `MutableArrayRef<OpOperand>`, and `NewYieldValuesFn` from the header.

## Integration Points
LICM, loop normalization, bound updates, loop-carried value addition, single-iteration promotion, and control-flow analyses consume this interface. Ops such as affine/scf-style loops can implement selected hooks according to their semantics.

## Risks
Loop-carried variable methods are interdependent: exposing one component requires exposing matching init and yielded components. Types need not strictly match here if `RegionBranchOpInterface` handles compatibility, so transformations must respect that division of responsibility. Bound setters default to failure and must not be assumed available.

## Test/Build Signals
Tests should cover LICM region queries, moving invariants, loop-carried count mismatch diagnostics, tie helpers, adding additional iter operands, static trip count, bound updates, and invalid induction variable types. Build success depends on generated interface code and detail verifier implementation.
