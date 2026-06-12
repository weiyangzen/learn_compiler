# Research: sources/rust-clippy/clippy_lints/src/matches/wild_in_or_pats.rs

## Purpose
Warns when an or-pattern contains `_` alongside other alternatives, because `_` already covers all alternatives in that arm.

## Important APIs/Data Structures
The single entry point is `check`. It uses HIR `Expr`, `Arm`, `PatKind::Or`, and `PatKind::Wild`. Type checking is used to restrict the lint to enum-like scrutinees where the pattern readability issue is relevant.

## Control Flow
The check first verifies that the scrutinee type is an enum ADT. It then iterates arms, finds `PatKind::Or` patterns with more than one alternative and at least one wildcard, and emits a help diagnostic on the full arm pattern.

## Dependencies
Uses `clippy_utils` diagnostics and rustc HIR/type APIs. The lint symbol `WILDCARD_IN_OR_PATTERNS` is imported from the parent module.

## Integration Points
Dispatched from `matches/mod.rs` during match checking. It is independent of suggestion-producing simplifiers and gives explanatory help rather than a machine rewrite.

## Risks
The lint is intentionally narrow; applying it to non-enum contexts might be noisy. It does not attempt to rewrite because removing alternatives may interact with comments and formatting.

## Test/Build Signals
Tests should include enum or-patterns with `_`, non-enum or-patterns, single-pattern arms, comments, guards, and macro spans.
