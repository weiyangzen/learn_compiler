# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/WrapInZeroTripCheck.cpp

## Purpose
This file implements rotation of an `scf.while` loop behind an `scf.if` zero-trip check. It evaluates the original before-region condition once before the loop and moves the loop into the then branch only when at least one iteration should execute.

## Important APIs/data structures
- `mlir::scf::wrapWhileLoopInZeroTripCheck(scf::WhileOp, RewriterBase &, bool)` is the public transform API.
- `IRMapping` maps original before-block arguments and cloned values while cloning the precondition.
- `scf::WhileOp`, `scf::ConditionOp`, `scf::IfOp`, and `scf::YieldOp` form the rewritten control flow.

## Control Flow
Unless `forceCreateCheck` is true, the helper returns the input while op unchanged when the after body is already pass-through `scf.yield`, which represents a do-while form that does not need wrapping. Otherwise, it maps before-region arguments to loop init values and clones all before-region operations up to the `scf.condition` before the original loop. It captures the cloned condition and condition arguments. It then creates a rotated `scf.while` initialized with the condition arguments: the original after block is merged first into the new before block, then the original before block is merged after the original yield results, and the new after block simply yields its arguments. Finally it creates an `scf.if`; the then branch runs the new loop and yields its results, while the else branch yields the precondition values. The original while is replaced by the if results, and the new while op is returned.

## Dependencies
The file depends on SCF IR, SCF transform declarations, `IRMapping`, and pattern rewriting utilities.

## Integration Points
`RotateWhileLoop.cpp` uses this helper in a rewrite pattern. Other transforms can call it directly when they need a zero-trip check around a while loop while avoiding double evaluation of the condition. The output exposes an `scf.if` plus a rotated while loop for later canonicalization or lowering.

## Risks
The helper currently lacks a conventional failure path for do-while loops and returns the original op unchanged. Cloning before-region operations assumes single-block dominance order: each definition needed by later cloned ops appears earlier in the block. Moving and merging regions is invasive, so the original while region structure must match SCF invariants. The transformation can duplicate side-effecting before-region operations into the precheck path; this is semantically intended for loop conditions but should be considered by callers.

## Test/build signals
Tests should cover basic zero-trip wrapping, do-while no-op behavior with `forceCreateCheck = false`, forced wrapping, result-yield preservation, before-region clone order, and rotated loop structure. Build coverage needs SCF IR and transform utility declarations.
