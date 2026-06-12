# Research: sources/llvm-project/mlir/include/mlir/Transforms/LoopInvariantCodeMotionUtils.h

## Purpose
Declares reusable utilities for loop-invariant code motion and loop-invariant tensor subset hoisting.

## Important APIs/Data Structures
`moveLoopInvariantCode` has a callback-based region form and a `LoopLikeOpInterface` convenience form. The callback form accepts region lists plus functions for detecting values defined outside a region, deciding whether an operation may move, and performing the move. `hoistLoopInvariantSubsets` rewrites loop-like operations through `RewriterBase`.

## Control Flow
Generic LICM scans operations in loop regions and moves an operation if all operands are invariant under the supplied predicate and the operation is movable. Subset hoisting matches extraction/insertion pairs, creates new loop iter_args, moves extraction before the loop, moves insertion after the loop, and rewires loop body uses.

## Dependencies
Depends on `LoopLikeOpInterface`, `RewriterBase`, `Region`, `Operation`, `Value`, and LLVM small-vector/support utilities.

## Integration Points
Loop-like dialects can use the interface overload if they expose loop movement hooks. Transform passes can call the callback form for custom region constructs. Subset hoisting integrates with subset extraction/insertion interfaces such as tensor slice operations.

## Risks
Moving side-effecting or region-dependent operations is invalid, so callback correctness is critical. Subset hoisting is blocked by overlapping or unknown subset users, and non-subset operations may conservatively prevent transformation. Rewriter-based loop replacement must preserve yields and result ordering.

## Test/Build Signals
Tests should cover basic LICM, nested loops, operations with side effects, values defined by block arguments, subset extraction/insertion pairs, overlapping subsets, and loop result/iter_arg rewiring.
