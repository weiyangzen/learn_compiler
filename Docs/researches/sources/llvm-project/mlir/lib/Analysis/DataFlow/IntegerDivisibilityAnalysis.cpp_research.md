# Research: sources/llvm-project/mlir/lib/Analysis/DataFlow/IntegerDivisibilityAnalysis.cpp

## Purpose
Implements sparse integer divisibility inference using `InferIntDivisibilityOpInterface` and loop-bound information.

## Important APIs/data structures
`IntegerDivisibilityAnalysis` works with `IntegerDivisibilityLattice` and `IntegerDivisibility` values. It uses `InferIntDivisibilityOpInterface`, `LoopLikeOpInterface`, and `ConstantIntDivisibility`.

## Control Flow
Entry state is the minimum divisibility. For operations implementing the inference interface, operand lattice values are collected and passed to `inferResultDivisibility`; inferred op results are joined into result lattices. If a yielded result changes after initialization, it is conservatively joined with minimum divisibility to avoid indefinite loop-variant ratcheting. Loop induction variable arguments infer divisibility from lower bound and step divisibility using a GCD-like union.

## Dependencies
Depends on integer divisibility analysis headers, static value utilities, loop-like interface, and LLVM debug support.

## Integration Points
Dialects opt into precision by implementing `InferIntDivisibilityOpInterface`. Loop-like ops provide induction variables, lower bounds, and steps for special entry-block argument inference.

## Risks
Unknown or non-interface operations become minimum divisibility. Loop handling only applies when loop interface methods return induction variables, lower bounds, and steps. The yielded-result fallback sacrifices precision to guarantee convergence.

## Test/build signals
Tests should cover interface-based result inference, non-inferrable operations, static and dynamic loop lower bounds/steps, unsigned and signed divisibility, yielded loop-variant results, and convergence on loops.
