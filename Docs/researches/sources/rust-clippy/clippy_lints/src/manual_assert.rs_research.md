# Research: sources/rust-clippy/clippy_lints/src/manual_assert.rs

## Purpose
Implements `MANUAL_ASSERT`, a pedantic lint that rewrites `if cond { panic!(...) }` into `assert!(!cond, ...)`.

## Important APIs/Data Structures
The pass is `ManualAssert`. It uses `higher::If`, panic macro detection (`root_macro_call`, `is_panic`), source helpers for indentation/comments, and `sugg::Sugg` for condition negation.

## Control Flow
`check_expr` matches non-expanded `if` expressions with no `else`, non-`let` condition, and a then branch that peels to a panic macro. It rejects multiline conditions and `else if` clauses. The diagnostic extracts panic arguments from source, preserves comments, negates the condition, adds a semicolon when the parent is a statement, reindents multiline output, and emits a verbose suggestion.

## Dependencies
Depends on Clippy macro utilities, source-map snippets, comment extraction, and HIR parent checks.

## Integration Points
Late lint pass over expressions. It relies on macro expansion/root macro metadata to distinguish real `panic!` calls.

## Risks
Source extraction assumes a panic-like textual call ending in `)`, so unusual formatting can suppress linting. Multiline conditions are skipped to avoid poor suggestions.

## Test/Build Signals
Tests should verify comment preservation, semicolon insertion, `else if` suppression, condition negation, and macro-expansion avoidance. This file includes no tests.
