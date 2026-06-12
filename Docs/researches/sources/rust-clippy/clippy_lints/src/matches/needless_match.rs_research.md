# Research: sources/rust-clippy/clippy_lints/src/matches/needless_match.rs

## Purpose
Detects unnecessary match or match-like if-let expressions that simply reconstruct `Option` or `Result` values, such as returning `Some(x)` for `Some(x)` and `None` for `None`.

## Important APIs/Data Structures
The module provides match and if-let check functions and uses helpers to compare variant patterns and body constructors. It works with HIR `Expr`, `Arm`, `Pat`, `PatKind`, `QPath`, and constructor/lang-item resolution for `Option` and `Result`.

## Control Flow
The lint recognizes two-arm shapes where each arm returns the same semantic variant as the pattern. It verifies binding reuse, checks for guards or side conditions that would make the match meaningful, then suggests replacing the entire expression with the scrutinee.

## Dependencies
Uses `clippy_utils` diagnostics, source snippets, expression/pattern utilities, and rustc type/lang-item APIs. It relies on the caller in `matches/mod.rs` to supply relevant match-like forms.

## Integration Points
Dispatched under `NEEDLESS_MATCH` from the main `Matches` pass. It overlaps with redundant pattern matching and manual combinator lints, so conservative recognition avoids duplicate or unsafe suggestions.

## Risks
Drop order and temporary lifetime changes are the primary semantic risks when removing match structure. Comments, guards, and macros can also make direct replacement undesirable.

## Test/Build Signals
Tests should include `Option`, `Result`, both arm orders, renamed bindings, guards, borrowed scrutinees, comments, macro spans, and cases where reconstruction is not exact.
