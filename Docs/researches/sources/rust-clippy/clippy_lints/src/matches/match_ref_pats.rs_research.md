# Research: sources/rust-clippy/clippy_lints/src/matches/match_ref_pats.rs

## Purpose
Finds matches or if-let patterns where all relevant arms use `&` patterns and suggests dereferencing the scrutinee instead. It also handles the case where both the scrutinee and patterns redundantly add references.

## Important APIs/Data Structures
The entry point is generic `check`, parameterized over an iterator of HIR `Pat`s. `has_multiple_ref_pats` determines whether enough reference patterns are present. The code uses `Sugg`, `walk_span_to_context`, HIR `BorrowKind`, `Mutability`, and `PatKind`.

## Control Flow
The lint first verifies that patterns are only reference patterns or wildcards and that more than one reference pattern exists. It skips never-typed scrutinees. It then either removes an existing `&` from the scrutinee or prefixes the scrutinee with `*`, and removes `&` from each pattern through a multipart suggestion.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, and suggestion formatting. Rustc HIR/typeck APIs supply scrutinee type and span context checks.

## Integration Points
Invoked from the `Matches` pass for `MATCH_REF_PATS` on match and if-let constructs. It receives pattern iterators from the caller instead of walking whole expressions itself.

## Risks
Span context mismatches and macro expansions can make multipart suggestions unsafe. Dereferencing never type is invalid, so that case is explicitly skipped.

## Test/Build Signals
Tests should cover normal match arms, wildcard arms, if-let, scrutinee `&x`, macro spans, never type, and mixed non-reference patterns. Build sensitivity is HIR `PatKind::Ref` and span-context behavior.
