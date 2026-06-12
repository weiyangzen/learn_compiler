# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/LoopRangeFolding.cpp

## Purpose
This file implements a pass that folds simple arithmetic on an `scf.for` induction variable into the loop bounds and step. It normalizes loops where the induction variable is immediately transformed by addition or multiplication and used as the effective loop index.

## Important APIs/data structures
- `ForLoopRangeFolding` is the pass implementation generated from `SCFForLoopRangeFoldingBase`.
- The pass walks `scf::ForOp` operations and inspects the induction variable's single user.
- `IRMapping` is used to clone the arithmetic op with the induction variable replaced by lower bound, upper bound, or step.
- `getConstantIntValue` validates positive multiplication factors.

## Control Flow
For each `scf.for`, the pass repeatedly tries to fold while the induction variable has exactly one use. The only foldable users are `arith.addi` and `arith.muli`, and all operands must be defined outside the loop or be the induction variable. For addition, cloned add operations produce new lower and upper bounds. For multiplication, the multiplier must be a known strictly positive constant; cloned multiply operations produce the lower bound, upper bound, and step. The arithmetic user is replaced by the original induction variable and erased, then the loop is reconsidered until no further fold applies.

## Dependencies
The file depends on SCF pass and transform declarations, arith integer ops, SCF IR and utilities, static value utilities, and `IRMapping`.

## Integration Points
The factory `createForLoopRangeFoldingPass()` exposes the pass. The folded loops feed later canonicalization, affine reasoning, unrolling, and lowering by moving index arithmetic into loop metadata rather than leaving it in the body.

## Risks
The transformation is deliberately narrow: it requires the induction variable to have one use and only recognizes add/mul. Multiplication by zero or negative constants is rejected to preserve the `scf.for` positive-step invariant. Folding signed arithmetic into bounds can expose overflow or comparison subtleties already implicit in the IR, so tests should verify behavior only for forms MLIR considers valid.

## Test/build signals
Tests should include add folding, positive-constant multiply folding, chained fixed-point folding, rejection when the induction variable has multiple uses, rejection of negative/zero/dynamic multipliers, and preservation of loop body uses after replacement. Build signals are SCF transform library compilation with arith and static value utilities.
