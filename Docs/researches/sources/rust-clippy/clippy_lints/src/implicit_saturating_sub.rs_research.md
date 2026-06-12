# Research: sources/rust-clippy/clippy_lints/src/implicit_saturating_sub.rs

## Purpose

`implicit_saturating_sub.rs` detects two subtraction patterns: manual lower-bound checks before decrementing and if/else arithmetic checks that should use `saturating_sub`; it also flags inverted checks that still underflow.

## Important APIs/Data Structures

The pass is `ImplicitSaturatingSub` with MSRV state. Important helpers are `check_manual_check`, `check_gt`, `check_subtraction`, `check_with_condition`, `subtracts_one`, and `print_lint_and_sugg`. It declares `IMPLICIT_SATURATING_SUB` and `INVERTED_SATURATING_SUB`.

## Control Flow

`check_expr` skips expansions and decomposes if expressions. For if/else expressions with unsigned numeric comparisons, `check_manual_check` normalizes greater/lesser operands, rejects side-effecting operands, and looks for `if big > little { big - little } else { 0 }` patterns or inverted `little - big` mistakes. For if-without-else, `check_with_condition` looks for `x != 0`, `x > MIN`, or `x < MIN`-style guards followed by `x -= 1` or `x = x - 1` and suggests `x.saturating_sub(1)`.

## Dependencies

Dependencies include Clippy MSRV and const-context utilities, HIR if/binary/assignment/path/literal nodes, spanless/value equality, side-effect checks, snippets and `Sugg`, integer literal helpers, diagnostic symbols for `MIN` and `min_value`, and type information.

## Integration Points

This file integrates as the subtraction counterpart to `implicit_saturating_add.rs`, with extra correctness coverage for inverted subtraction.

## Risks

Risk lies in preserving evaluation order and const behavior. The code rejects side-effecting operands, gates const suggestions by MSRV, handles untyped integer literal suffixing, and uses maybe-incorrect applicability for the inverted-underflow diagnostic.

## Test/Build Signals

Tests should cover decrement guards, assignment and assign-op forms, unsigned zero and signed exclusions, associated `MIN` and `min_value`, if/else saturating subtraction, inverted subtraction, side-effecting operands, const contexts with MSRV, nested if composition, and suggestion formatting.
