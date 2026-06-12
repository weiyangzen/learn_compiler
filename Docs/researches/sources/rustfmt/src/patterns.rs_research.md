# Research: sources/rustfmt/src/patterns.rs

## Purpose
This file implements rewriting for Rust patterns: identifiers, ranges, tuples, tuple structs, slices, structs, refs, boxes, or-patterns, macros, and pattern fields.

## Important APIs/Data Structures
`is_short_pattern` classifies patterns for compact or-pattern layout. `RangeOperand` adapts optional range endpoints to `Rewrite`. `TuplePatField` represents normal tuple pattern fields or synthetic `..`. `can_be_overflowed_pat`, `rewrite_range_pat`, and tuple/struct helpers support overflow and list formatting.

## Control Flow
The `Rewrite for Pat` implementation dispatches on `PatKind`. It formats simple patterns directly, combines identifiers with binding modifiers and subpatterns while preserving missing comments, delegates tuples/slices to overflow formatting, formats struct patterns through list APIs, and uses macro rewriting for pattern macros.

## Dependencies
It depends on comment preservation, expression/type/path formatting, list formatting, overflow formatting, pair formatting, source-map span search, shape/rewrite traits, utilities for mutability and identifiers, and style-edition config.

## Integration Points
Expression, item, and statement formatters use pattern rewriting for `let`, `match`, parameters, and destructuring. `overflow.rs` uses `TuplePatField` and `can_be_overflowed_pat` for tuple pattern overflow.

## Risks
Pattern AST coverage is broad and edition-dependent. Comment-preserving combinations rely on precise spans around `mut`, `ref`, `pin`, `@`, and fields. Wildcard suffix condensing rewrites trailing `_` patterns into `..` only when comments allow it.

## Test/Build Signals
No local tests are embedded. Formatting fixtures should cover or-patterns, binding modes, range spacing, tuple singletons, wildcard suffix condensation, slices before/after edition 2024 behavior, struct rest patterns, and pattern macros.
