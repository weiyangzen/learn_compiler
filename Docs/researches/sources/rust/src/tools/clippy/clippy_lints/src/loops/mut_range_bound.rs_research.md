# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/mut_range_bound.rs

## Purpose
This file implements `MUT_RANGE_BOUND`, warning when a `for` loop's range bound is a mutable local variable that is mutated inside the loop body.

## Important APIs/Data Structures
The entry point is `check(cx, arg, body)`. `MutatePairDelegate` implements `ExprUseVisitor`'s `Delegate` to observe mutable borrows and mutations of the low and high bound locals. `BreakAfterExprVisitor` suppresses mutations immediately followed by a break in the enclosing block.

## Control Flow
The check matches a range with both start and end expressions. `check_for_mutability` returns bound `HirId`s only for mutable local bindings. If either bound is mutable, `check_for_mutation` walks the body with `ExprUseVisitor` and records mutation spans for the corresponding locals unless a break follows the expression. Each recorded span emits a note that the loop range is unchanged.

## Dependencies
It relies on `higher::Range`, HIR binding inspection, `ExprUseVisitor`, MIR borrow-kind data, enclosing-block discovery, and visitor control flow.

## Integration Points
`Loops::check_for_loop` invokes this for every for-loop argument, independent of the manual memcpy suppression. It reports the lint declared in `loops/mod.rs`.

## Risks
Known false positives remain when mutation is followed by non-immediate break or nested-loop structure changes interpretation. The analysis is local to simple mutable range-bound variables and does not model all control paths.

## Test/Build Signals
Tests should include start-bound mutation, end-bound mutation, mutable borrow, immediate break suppression, nested loops, immutable bounds, and non-range for-loop arguments.
