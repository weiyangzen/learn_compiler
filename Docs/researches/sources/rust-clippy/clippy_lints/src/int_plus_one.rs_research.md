# Research: sources/rust-clippy/clippy_lints/src/int_plus_one.rs

## Purpose
`int_plus_one.rs` implements `INT_PLUS_ONE`. It simplifies comparisons such as `x >= y + 1`, `x - 1 >= y`, `x + 1 <= y`, and `x <= y - 1` into strict inequalities.

## Important APIs/data structures
`LeOrGe` abstracts `<=` and `>=` so the same matching logic can handle both directions. Helper methods recognize literal `1`, literal `-1`, `x + 1`, `1 + x`, `x - 1`, and `-1 + x`.

## Control flow
As an early pass, `check_expr` inspects AST binary expressions. `check_binop` identifies one of the supported plus/minus-one patterns and returns the rewritten left and right expressions. `emit_warning` builds a suggestion using Clippy `Sugg`, changing `>=` to `>` or `<=` to `<`; it parenthesizes cast expressions before `<` to avoid parser ambiguity.

## Dependencies
The lint depends on rustc AST expression/literal nodes, parser associativity helpers, Clippy suggestion builders, and diagnostic applicability.

## Integration points
`lib.rs` registers `IntPlusOne` in the early pass array. Running early lets it preserve syntactic forms before type lowering but also means it does not verify integer types.

## Risks
The lint is syntactic and may match non-integer overloaded operators in source, although the lint's style intent is integer comparisons. Suggestion correctness depends on precedence handling and source reconstruction.

## Test/build signals
Tests should cover both comparison directions, `1 + x`, `-1 + x`, casts on the left of `<`, nonmatching literals, nested expressions, and macro cases. Build signals include AST `BinOpKind`, literal token, or `Sugg` API changes.
