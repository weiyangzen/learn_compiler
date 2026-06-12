# Research: sources/rust-clippy/clippy_lints/src/matches/match_str_case_mismatch.rs

## Purpose
Detects string matches where the scrutinee applies a case-changing method but string-literal arms are not in the corresponding case. It suggests rewriting the mismatched literal.

## Important APIs/Data Structures
The entry point is `check`. `CaseMethod` classifies `to_lowercase`, `to_ascii_lowercase`, `to_uppercase`, and `to_ascii_uppercase`. `MatchExprVisitor` walks the scrutinee expression, and `verify_case` scans arm literals.

## Control Flow
The check first confirms the scrutinee type is `&str`. The visitor finds a case-altering method call on a `String` or `str` receiver. `verify_case` applies method-specific case predicates to string literal patterns and returns the first mismatched span/symbol. `lint` emits a literal replacement.

## Dependencies
Depends on `clippy_utils` diagnostics, diagnostic symbols, `MaybeDef`, and rustc HIR visitor APIs. Rustc type APIs identify `String`/`str` receivers and literal pattern nodes.

## Integration Points
Called from `matches/mod.rs` under `MATCH_STR_CASE_MISMATCH` during match expression checks. It specifically complements string-pattern logic rather than general match simplification.

## Risks
Unicode case conversion can be subtle, especially for `to_lowercase` and `to_uppercase` where character mappings may be multi-character. The implementation uses a per-character first-codepoint predicate, so tests must guard intended behavior.

## Test/Build Signals
Tests should cover ASCII and Unicode case methods, compliant and non-compliant literals, non-literal patterns, nested scrutinee method calls, and non-string receivers. Build risk is low outside HIR visitor/type API changes.
