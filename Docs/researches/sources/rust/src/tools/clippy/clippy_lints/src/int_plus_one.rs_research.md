# Research: sources/rust/src/tools/clippy/clippy_lints/src/int_plus_one.rs

## Purpose
This file implements `INT_PLUS_ONE`, an early complexity lint that rewrites comparisons like `x >= y + 1` or `x - 1 >= y` into clearer strict comparisons like `x > y`.

## Important APIs/Data Structures
`IntPlusOne` is an `EarlyLintPass`. `LeOrGe` normalizes `<=` and `>=` handling. Helpers include `is_one`, `is_neg_one`, `as_x_plus_one`, `as_x_minus_one`, `check_binop`, and `emit_warning`.

## Control Flow
`check_expr` matches AST binary expressions with `<=` or `>=`. `check_binop` identifies one side as `x +/- 1` depending on comparison direction and returns replacement operands. `emit_warning` builds a new strict comparison using `>` for `>=` and `<` for `<=`, parenthesizing casts when needed to avoid parsing `<` as generic arguments.

## Dependencies
The implementation depends on rustc AST expression kinds, literal token conversion, parser associativity for casts, Clippy AST suggestions, and early diagnostics.

## Integration Points
This early lint runs before type checking, so it is purely syntactic and can catch simple comparison patterns independent of type information.

## Risks
Because it is AST-only, it does not check overflow semantics or operand types. It recognizes literal `1` and unary `-1` forms but not constants. Suggestions must preserve precedence and cast parsing.

## Test/Build Signals
Tests should cover all four documented forms, `1 + x`, `-1 + x`, casts on the left of `<`, literals with suffixes, non-one constants, unrelated comparisons, macro spans, and precedence-sensitive operands.
