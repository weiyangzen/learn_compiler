# Research: sources/rust/src/tools/clippy/clippy_lints/src/precedence.rs

## Purpose

Implements early lints for expressions whose mixed operators have potentially surprising precedence, including bitwise/comparison combinations.

## Important APIs/Data Structures

`Precedence` is an `EarlyLintPass`. Helpers include `get_bin_opt`, `is_bit_op`, and `lint_for`, with lint declarations PRECEDENCE and PRECEDENCE_BITS.

## Control Flow

The pass inspects AST binary expressions before type checking, collects nested binary operator patterns that are legal but visually ambiguous, distinguishes bitwise-specific cases, and emits suggestions/help to add parentheses.

## Dependencies

Depends on rustc AST expressions and binary operator kinds, early lint context, and Clippy diagnostics.

## Integration Points

Standalone early pass because precedence is syntactic. It runs outside `operators/mod.rs`, which is a late HIR/type-aware pass.

## Risks

Purely syntactic heuristics can miss semantic intent. The pass must keep its operator classification synchronized with Rust parser precedence.

## Test/Build Signals

Signals include UI tests for arithmetic/comparison mixes, bitwise precedence, already-parenthesized expressions, macro code, and both lint categories.
