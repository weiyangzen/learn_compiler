# Research: sources/rust/src/tools/clippy/clippy_lints/src/implicit_saturating_sub.rs

## Purpose
This file implements `IMPLICIT_SATURATING_SUB` and `INVERTED_SATURATING_SUB`, detecting manual saturating subtraction patterns and suspicious inverted checked subtraction.

## Important APIs/Data Structures
`ImplicitSaturatingSub` stores `Msrv`. Key helpers are `check_manual_check`, `check_gt`, `check_subtraction`, `check_with_condition`, `subtracts_one`, and `print_lint_and_sugg`. The code uses `Sugg` and `make_binop` for expression-preserving replacements.

## Control Flow
For `if` without `else`, the lint detects conditions such as `x != 0`, `x > 0`, or comparisons with integer `MIN`/`min_value()` followed by `x -= 1` or `x = x - 1`, then suggests `x = x.saturating_sub(1)`. For `if/else` expressions, it detects unsigned comparisons followed by `big - little` with `0` in the other branch and suggests `big.saturating_sub(little)`, subject to const-context/MSRV gating. If the code subtracts in the inverted order under the guard, it emits `INVERTED_SATURATING_SUB`.

## Dependencies
The implementation depends on Clippy higher-level if parsing, expression equality, side-effect checks, integer literal detection, const-context and MSRV utilities, snippets, and typed integral information.

## Integration Points
This standalone pass registers both style and correctness lints. It complements `implicit_saturating_add.rs` and shares Clippy's MSRV configuration for const-stable `saturating_sub`.

## Risks
Manual arithmetic pattern matching is necessarily partial. Side-effect checks avoid duplicating expressions in suggestions, but complex expressions, casts, typed literals, macros, or const contexts can change applicability. The inverted-subtraction diagnostic is `MaybeIncorrect`.

## Test/Build Signals
Tests should cover simple decrement guards, `MIN` and `min_value`, signed versus unsigned values, `if/else` subtraction-to-zero forms, inverted subtraction, const contexts under different MSRVs, nested if expressions, side-effectful operands, and macro-expanded code.
