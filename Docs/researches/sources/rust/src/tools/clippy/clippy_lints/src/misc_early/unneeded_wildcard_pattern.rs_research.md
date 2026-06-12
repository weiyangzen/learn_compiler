# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/unneeded_wildcard_pattern.rs

## Purpose
Implements `UNNEEDED_WILDCARD_PATTERN`, removing wildcard patterns adjacent to a rest pattern in tuple, tuple-struct, slice-like, and struct patterns.

## Important APIs/Data Structures
`check(cx, pat)` matches `PatKind::TupleStruct`, `PatKind::Tuple`, and `PatKind::Struct` with `PatFieldsRest::Rest`. The local `span_lint` helper emits an empty replacement.

## Control Flow
For tuple-like patterns, it locates the `..` pattern and finds consecutive wildcards immediately before or after it. For struct patterns, it finds trailing wildcard fields before the rest marker. It emits a machine-applicable removal over the wildcard/rest-adjacent span.

## Dependencies
Uses AST pattern structures, `EarlyContext`, `Span`, `span_lint_and_sugg`, and `Applicability`.

## Integration Points
Called from `MiscEarlyLints::check_pat`; the parent handles macro-span filtering.

## Risks
The lint notes that `_, ..` can document at least one element, while `..` permits zero; removing the wildcard is usually valid but can reduce explicitness. Span selection is critical to avoid invalid punctuation.

## Test/Build Signals
Tests should cover wildcards before and after rest in tuples, tuple structs, slices, multiple wildcards, struct trailing wildcards with `..`, and non-adjacent wildcards that should not lint.
