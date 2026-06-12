# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_ref_pats.rs

## Purpose
Suggests moving repeated `&` pattern prefixes onto the matched expression, or removing redundant `&` on both expression and patterns.

## Important APIs/Data Structures
Exports generic `check(cx, scrutinee, pats, expr)` over an iterator of patterns. `has_multiple_ref_pats` determines whether patterns are composed only of reference patterns and wildcards, with more than one reference pattern.

## Control Flow
The checker ignores cases without multiple ref patterns and never-typed scrutinees. If the scrutinee is already an immutable address-of expression in the same context, it suggests removing that `&` and stripping `&` from each pattern. Otherwise, it suggests dereferencing the scrutinee and stripping reference patterns. It emits a multipart suggestion across the scrutinee and each reference pattern.

## Dependencies
Uses source snippets, context walking, `Sugg` deref rendering, HIR borrow and pattern nodes, and the parent lint `MATCH_REF_PATS`.

## Integration Points
Called by the match lint driver for pattern collections. It relies on caller-provided pattern iterators so it can work across match arms.

## Risks
Only all-reference-or-wildcard pattern sets are handled. The lint avoids never type scrutinees and syntax-context mismatches, reducing invalid suggestions around macros.

## Test/Build Signals
Tests should cover multiple ref patterns, wildcards, already-borrowed scrutinees, deref suggestions, never type, mixed non-ref patterns, macro contexts, and multipart replacement spans.
