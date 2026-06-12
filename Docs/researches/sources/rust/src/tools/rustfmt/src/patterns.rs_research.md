# Research: sources/rust/src/tools/rustfmt/src/patterns.rs

## Purpose
This file implements `Rewrite` for Rust patterns and pattern fields, including tuple, struct, slice, range, identifier, macro, and or-pattern formatting.

## Important APIs/data structures
`RangeOperand` wraps optional range endpoints. `TuplePatField` represents tuple pattern entries or synthesized `..`. `is_short_pattern`, `rewrite_range_pat`, `rewrite_struct_pat`, `rewrite_tuple_pat`, and `can_be_overflowed_pat` are the main helpers.

## Control flow
`Pat::rewrite_result` dispatches by `PatKind`. It rewrites simple prefixes directly, delegates lists to overflow/list helpers, formats struct fields through itemized lists, rewrites ranges through `rewrite_pair`, and preserves unsupported guard patterns through the original snippet.

## Dependencies
This file depends on comment preservation, expression formatting, macro rewriting, overflow formatting, pair formatting, path rewriting, list formatting, `Shape`, `Spanned`, and many config options.

## Integration points
Expression, match, let/local, parameter, macro, and type-related formatting rely on pattern rewriting. `overflow.rs` uses `TuplePatField` and `can_be_overflowed_pat` when deciding list overflow behavior.

## Risks
Pattern syntax evolves with rustc, so unhandled variants can produce `Unknown`. Comment preservation around binding modifiers and `@` patterns is span-sensitive. Wildcard suffix condensation must avoid removing comments.

## Test/build signals
Useful tests include or-patterns, tuple and tuple-struct patterns, struct rest patterns, range spacing, slice patterns across style editions, macro patterns, pinned/ref/mut bindings, and wildcard suffix condensation.
