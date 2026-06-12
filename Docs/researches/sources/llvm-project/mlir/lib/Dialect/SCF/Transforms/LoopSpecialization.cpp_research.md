# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/LoopSpecialization.cpp

## Purpose
This file specializes `scf.parallel` and `scf.for` loops for unrolling/vectorization and implements loop peeling helpers for `scf.for`. It creates fast paths for affine-min upper bounds with constant alternatives and splits loops with partial iterations or front iterations.

## Important APIs/data structures
- `specializeParallelLoopForUnrolling(ParallelOp)` clones a parallel loop into an `scf.if` fast/slow path when all upper bounds are `affine.min` values with constant candidates.
- `specializeForLoopForUnrolling(ForOp)` performs the equivalent one-dimensional `scf.for` specialization.
- `mlir::scf::peelForLoopAndSimplifyBounds` peels a final partial iteration and rewrites affine min/max users.
- `mlir::scf::peelForLoopFirstIteration` peels the first iteration into a separate loop.
- `ForLoopPeelingPattern` is the greedy pattern used by the peeling pass.
- Marker attributes `__peeled_loop__` and `__partial_iteration__` prevent repeated peeling and optionally skip nested peeling inside partial loops.

## Control Flow
Specialization searches affine min upper bounds for a minimum constant, builds comparisons against those constants, and creates an `scf.if` whose then branch clones the loop with bound values mapped to constants and whose else branch clones the original loop. Peeling computes a split bound using affine expressions, clones the original loop for the partial iteration, wires iter args/results between the main and partial loops, and adjusts bounds. After end peeling, affine min/max operations inside both pieces are simplified through SCF affine utilities. Front peeling clones the first iteration range and updates the original loop lower bound and iter args. The peeling pass applies the pattern greedily and drops temporary marker attributes afterward.

## Dependencies
The file depends on affine analysis and ops, arith ops, SCF IR, SCF transforms, affine canonicalization utilities, static value utilities, `IRMapping`, pattern rewriting, and the greedy rewrite driver.

## Integration Points
Pass factories expose parallel specialization, for-loop specialization, and for-loop peeling. Public peeling helpers are reusable by other SCF and loop optimization passes. The emitted `scf.if`, cloned loops, affine apply ops, and rewritten affine min/max ops are intended to be cleaned up by later canonicalization and folding passes.

## Risks
Specialization increases code size by cloning loops. It only recognizes affine min bounds with explicit constant expressions. Peeling currently rejects unsigned loops in the pattern and notes that zero-step loops are invalid input. Result and iter-arg rewiring is sensitive: incorrect replacement can break loop-carried dependencies. The `skipPartial` option reduces code growth but may miss profitable nested partial loops.

## Test/build signals
Tests should cover fast/slow specialization for `scf.for` and `scf.parallel`, no-op cases without constant affine mins, final-iteration peeling with result values, front peeling, affine min/max simplification after peeling, unsigned-loop rejection, and marker cleanup. Build coverage requires affine, arith, SCF, static value, and greedy rewrite components.
