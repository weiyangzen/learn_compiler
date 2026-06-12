# Research: sources/rust-clippy/clippy_lints/src/loops/mut_range_bound.rs

## Purpose
This file implements `MUT_RANGE_BOUND`, warning when a mutable variable used as a for-loop range bound is mutated inside the loop body.

## Important APIs/data structures
The entry point is `check(cx, arg, body)`. `MutatePairDelegate` implements rustc's `ExprUseVisitor` delegate to detect mutation or mutable borrowing of either range bound. `BreakAfterExprVisitor` suppresses cases where a mutation is immediately followed by a break in the enclosing block.

## Control flow
The checker first parses the loop argument as a range with start and end expressions. `check_for_mutability` returns a HIR id only for local bindings declared mutable. If either bound is mutable, `check_for_mutation` walks the loop body with `ExprUseVisitor`, recording spans where the start or end bound is mutated or mutably borrowed. Each recorded span emits a lint noting that the loop range is unchanged.

## Dependencies
The module depends on `higher::Range`, HIR pattern inspection, `ExprUseVisitor`, MIR fake-read types, `get_enclosing_block`, and visitor control flow.

## Integration points
`loops/mod.rs` invokes this for every for loop after map and loop-argument checks. It is independent of range-loop simplification lints because it reports a semantic misconception rather than an idiomatic rewrite.

## Risks
Documented false positives exist when mutation is followed later by a break and with nested loops. The break suppression only checks the next expression after the mutation in the enclosing block. Only direct mutable local range bounds are analyzed.

## Test/build signals
Tests should cover mutable start and end bounds, immutable bounds, assignments, compound assignments, mutable borrows, immediate-break suppression, delayed breaks, nested loops, and non-range for-loop arguments.
