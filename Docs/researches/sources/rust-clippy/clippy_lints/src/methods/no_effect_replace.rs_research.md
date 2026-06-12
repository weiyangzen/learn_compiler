# Research: sources/rust-clippy/clippy_lints/src/methods/no_effect_replace.rs

## Purpose
This file implements `NO_EFFECT_REPLACE`, detecting string `replace` or `replacen` calls where the search pattern and replacement are equivalent, making the operation a no-op.

## Important APIs/Data Structures
The checker API is `pub(super) fn check(cx, expr, arg1, arg2)`. `lit_string_value` converts literal search patterns from `char` or `str` into comparable strings. The checker uses `SpanlessEq` to compare non-literal expressions in a span-insensitive way, and it uses `span_lint` for diagnostics.

## Control Flow
The checker first verifies the method receiver expression has type `str` or `String` after peeling references. It then handles literal cases: if the first argument is a string or char literal and the second argument is a string literal with the same value, it lints immediately. If literal matching does not apply, it uses `SpanlessEq` to determine whether the two argument expressions are equivalent and lints when they are.

## Dependencies
Dependencies include `clippy_utils::SpanlessEq`, `clippy_utils::diagnostics::span_lint`, `clippy_utils::res::MaybeDef`, rustc AST literal kinds, rustc HIR expression kinds, `LangItem::String`, and `super::NO_EFFECT_REPLACE`.

## Integration Points
`mod.rs` calls this checker from the `(sym::replace | sym::replacen, [arg1, arg2] | [arg1, arg2, _])` match arm. The same arm can also call `collapsible_str_replace` for repeated `replace` calls, so this lint must not consume control flow or rewrite spans. Type checking ensures it only applies to string replacement methods.

## Risks
`SpanlessEq` can identify syntactically equivalent expressions but cannot prove arbitrary semantic equality, so the lint remains conservative outside obvious expression equality. Pattern types for `replace` can include chars and strings; unsupported pattern forms may be missed. The receiver type check uses the whole method-call expression's type, which is suitable for string `replace` returning `String`, but any future API changes around replacement return types would need review.

## Test/Build Signals
Tests should cover identical string literals, char-to-equivalent-string replacement, identical variables or expressions, differing literals, non-string receivers, and `replacen`. UI diagnostics should avoid suggestions because the file only reports the issue. Build sensitivity is mainly around rustc literal representation and `SpanlessEq`.
