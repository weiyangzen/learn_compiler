# Research: sources/llvm-project/mlir/include/mlir/Transforms/WalkPatternRewriteDriver.h

## Purpose
Declares a lightweight walk-based pattern rewrite driver for applying frozen rewrite patterns without fixpoint iteration.

## Important APIs/Data Structures
`walkAndApplyPatterns(Operation *op, const FrozenRewritePatternSet &patterns, RewriterBase::Listener *listener = nullptr)` applies the highest-benefit matching patterns while walking nested operations.

## Control Flow
The driver skips the root operation itself, skips unreachable blocks, applies patterns during a walk, and does not revisit modified or newly replaced operations. It does not fold and does not perform dead-code elimination.

## Dependencies
Depends on MLIR visitors, `FrozenRewritePatternSet`, and `RewriterBase::Listener`.

## Integration Points
Useful for passes that need a single cheap rewrite sweep rather than greedy canonicalization. Listeners allow external infrastructure to observe rewrite events.

## Risks
Because it does not iterate to a fixpoint or revisit replacements, dependent rewrites may be missed. No folding or DCE means cleanup passes may still be needed. Patterns must tolerate walk-order behavior.

## Test/Build Signals
Tests should check root skipping, nested rewrite application, benefit ordering, no revisit of new ops, unreachable-block skipping, and listener notification behavior.
