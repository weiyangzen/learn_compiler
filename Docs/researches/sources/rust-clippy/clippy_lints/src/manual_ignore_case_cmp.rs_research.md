# Research: sources/rust-clippy/clippy_lints/src/manual_ignore_case_cmp.rs

## Purpose
Implements `MANUAL_IGNORE_CASE_CMP`, replacing ASCII case conversion comparisons with `eq_ignore_ascii_case`.

## Important APIs/Data Structures
`MatchType` distinguishes `to_ascii_lowercase`/`to_ascii_uppercase` calls from literals. `get_ascii_type` extracts comparable operands, and `needs_ref_to_cmp` determines when the right-hand argument needs `&`.

## Control Flow
`check_expr` matches `==` or `!=` binary comparisons where both sides are compatible ASCII conversions or one side is a literal. It requires both conversion sides to use the same case direction. It then emits `left.eq_ignore_ascii_case(right)` or negates the call for `!=`, inserting a reference for char, byte, `String`, `Vec`, or `u8`-like values when needed.

## Dependencies
Uses HIR method/literal expressions, type checking, diagnostic names for standard types, `LangItem::String`, and context-aware snippets.

## Integration Points
Standalone late lint over expressions. It integrates with Clippy symbol names for ASCII methods and Rust type metadata to produce call-compatible suggestions.

## Risks
Only ASCII conversions are considered; Unicode case conversion is intentionally not treated as equivalent. Borrow insertion heuristics are type-sensitive and should be tested carefully.

## Test/Build Signals
Tests should include lower/lower, upper/upper, mixed-case suppression, literals, chars/bytes, strings/slices/vectors, negated comparisons, and snippet contexts.
