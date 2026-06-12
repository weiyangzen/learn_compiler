# Research: sources/llvm-project/mlir/lib/Dialect/Transform/LoopExtension/LoopExtensionOps.cpp

## Purpose
This file implements loop-specific Transform dialect extension operations. The visible implementation hoists loop-invariant subsets for payload operations implementing `LoopLikeOpInterface`.

## Important APIs/data structures
- Generated operation classes are included from `LoopExtensionOps.cpp.inc`.
- `HoistLoopInvariantSubsetsOp::applyToOne` accepts a `LoopLikeOpInterface` target.
- Uses `hoistLoopInvariantSubsets` from MLIR loop invariant code motion utilities.
- Effects mark the target handle as read-only and the payload as modified.

## Control flow
- For each target loop-like op, `applyToOne` invokes `hoistLoopInvariantSubsets(rewriter, loopLikeOp)`.
- The transform succeeds unconditionally after the utility call.
- No transform results are produced by the operation implementation shown here.

## Dependencies
- Loop extension op declarations.
- `mlir/Transforms/LoopInvariantCodeMotionUtils.h`.
- Transform dialect interfaces for `DiagnosedSilenceableFailure`, `TransformRewriter`, and effects.

## Integration points
- Runs through the generic transform op application path and the apply-to-each trait machinery.
- Depends on payload operations implementing `LoopLikeOpInterface`, allowing dialect-agnostic loop handling.
- Registered by `LoopExtension.cpp`.

## Risks
- The operation assumes the LICM subset utility can safely mutate the target loop through the provided rewriter.
- It does not perform additional payload/transform separation checks locally; safety relies on generic transform infrastructure and op traits.
- Since the transform always reports success, utility-internal inability to move subsets is treated as a no-op rather than a failure.

## Test/build signals
- Build signal is successful compilation of `MLIRTransformLoopExtension`.
- Tests should apply the op to loop-like payload IR and verify invariant subset movement, effect modeling, and rejection of non-loop-like handles through type/interface constraints.
