# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/IntegerDivisibilityAnalysis.h

## Purpose
This header declares sparse forward data-flow analysis for integer divisibility. It infers divisors that integer SSA values are guaranteed to be multiples of.

## Important APIs/Data Structures
`IntegerDivisibilityLattice` derives from `Lattice<IntegerDivisibility>`. `IntegerDivisibilityAnalysis` derives from `SparseForwardDataFlowAnalysis<IntegerDivisibilityLattice>` and overrides `setToEntryState`, `visitOperation`, and `visitNonControlFlowArguments`.

## Control Flow
The analysis propagates divisibility facts forward. Operation visits invoke transfer functions from operations implementing `InferIntDivisibilityOpInterface`. Non-control-flow argument handling infers divisibility for loop induction variables from known lower bounds and steps when possible.

## Dependencies
It depends on `mlir/Analysis/DataFlow/SparseAnalysis.h` and `mlir/Interfaces/InferIntDivisibilityOpInterface.h`. The comments state that it depends on `DeadCodeAnalysis` in the same solver context and silently no-ops if that dependency is absent.

## Integration Points
It integrates with dialect operations that implement `InferIntDivisibilityOpInterface`, loop-like region control flow, and transformations that can use divisibility facts for simplification or legality checks.

## Risks
The silent no-op behavior when `DeadCodeAnalysis` is not loaded can surprise users who query the solver and see only pessimistic results. Precision depends on interface implementations and loop bound/step recognizers. Non-integer values or unsupported operations should remain conservatively modeled.

## Test/Build Signals
Tests should run the solver with and without `DeadCodeAnalysis`, verify operation interface transfer functions, and check induction-variable divisibility for loops with known lower bounds and steps.
