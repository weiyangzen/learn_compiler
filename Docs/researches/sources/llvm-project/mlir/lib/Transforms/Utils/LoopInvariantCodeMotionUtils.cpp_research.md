# Research: sources/llvm-project/mlir/lib/Transforms/Utils/LoopInvariantCodeMotionUtils.cpp

## Purpose
Implements core utilities for loop-invariant code motion over `LoopLikeOpInterface` regions and a specialized tensor subset hoisting transformation for loop-carried iter_args. It moves pure operations out of loop regions when their operands are loop-invariant and rewrites eligible extraction/insertion pairs around loops.

## Important APIs/data structures
Key APIs are `moveLoopInvariantCode(ArrayRef<Region *>, ...)`, `moveLoopInvariantCode(LoopLikeOpInterface)`, and `hoistLoopInvariantSubsets`. Important structures include `MatchingSubsets`, `SubsetOpInterface`, `SubsetExtractionOpInterface`, `SubsetInsertionOpInterface`, `DestinationStyleOpInterface`, and the `LoopLikeOpInterface` methods for loop regions, tied iter_args/results, moving ops, and adding yields.

## Control Flow
Generic LICM seeds a worklist with top-level loop-body ops, checks purity and operand invariance with `canBeHoisted`, moves eligible ops through caller-provided callbacks, then revisits users in the same region. Subset hoisting walks the SSA chain from a loop iter_arg to its tied yield, collects matching extraction/insertion subset ops, rejects branches, non-subset users, non-disjoint subsets, nested loop ambiguity, and variant indices, then replaces the loop with an additional yielded value and moves extraction before the loop and insertion after it.

## Dependencies
Depends on MLIR operation support, rewriter APIs, loop-like interfaces, side-effect interfaces, subset interfaces, destination-style interfaces, and LLVM debug/logging. The subset path depends heavily on interface contracts for equivalent/disjoint subset reasoning and tied loop operand/result lookup.

## Integration Points
Used by LICM-style passes and transformations that want loop-invariant motion without reimplementing loop interface logic. Dialects integrate by implementing `LoopLikeOpInterface`, pure side-effect semantics, and subset operation interfaces for tensor extraction/insertion patterns.

## Risks
Risks include moving operations with hidden effects if purity is misreported, missing nested-region operand dependencies, invalid rewrites when iter_arg/yield chains branch or swap, and subset alias/disjointness interfaces being too optimistic. The subset rewrite changes loop signatures, so downstream users must tolerate additional iter_args and results.

## Test/build signals
Build signals are successful compilation of the transform utility library with loop, side-effect, and subset interface headers. Test signals should cover normal LICM, side-effect rejection, operands defined inside nested regions, nested-loop subset traversal, failed non-disjoint subset cases, and loop signature/result rewrites from `hoistLoopInvariantSubsets`.
