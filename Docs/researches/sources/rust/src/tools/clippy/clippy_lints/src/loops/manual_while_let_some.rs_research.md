# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/manual_while_let_some.rs

## Purpose
This file implements `MANUAL_WHILE_LET_SOME`, identifying `while !vec.is_empty()` loops that immediately pop from the same `Vec` with `unwrap` or `expect`.

## Important APIs/Data Structures
The entry point is `check(cx, full_cond, body, loop_span)`. `PopStmt` records whether the `pop().unwrap()` expression is assigned to a local pattern or appears as an anonymous call argument, which changes the suggestion shape.

## Control Flow
The check requires the condition to be `!recv.is_empty()` where `is_empty` resolves to `Vec::is_empty`. It examines the first body statement only. If the statement is `let pat = recv.pop().unwrap()` or `.expect(...)`, it suggests `while let Some(pat) = recv.pop()` and deletes the local statement. If a call/method argument contains the pop unwrap directly, it suggests an `element` placeholder and replaces the offending expression with that name.

## Dependencies
It uses method diagnostic items (`vec_is_empty`, `vec_pop`, `option_unwrap`, `option_expect`), `SpanlessEq` to ensure the receiver is the same vector, and snippet/diagnostic utilities.

## Integration Points
`loops/mod.rs` invokes this for `higher::While` loops alongside immutable-condition, float-condition, and spin-loop checks.

## Risks
Only the first statement is inspected, so later pops are false negatives. Anonymous replacement introduces a placeholder-like identifier but is marked machine-applicable for the matched shape. Receiver equality is spanless, so complex aliasing is not handled.

## Test/Build Signals
Tests should cover `unwrap`, `expect`, local pattern assignment, direct call argument replacement, mismatched receivers, non-Vec methods named `pop`, and multi-statement bodies.
