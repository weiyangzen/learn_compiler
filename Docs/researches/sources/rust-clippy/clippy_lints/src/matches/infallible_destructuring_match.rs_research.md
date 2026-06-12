# Research: sources/rust-clippy/clippy_lints/src/matches/infallible_destructuring_match.rs

## Purpose
Provides helper logic for `INFALLIBLE_DESTRUCTURING_MATCH`, replacing a one-arm match used only to destructure an infallible single-field tuple variant with a direct `let`.

## Important APIs/Data Structures
The file exposes `check(cx, local) -> bool`. It uses HIR `LetStmt`, match arms, tuple-struct patterns, stripped pattern references, and snippets with applicability.

## Control Flow
`check` rejects expanded locals, then requires the initializer to be a normal `match` with exactly one unguarded arm. The arm pattern must be a tuple struct with one argument, the argument must bind a local after stripping references, and the arm body must return that binding. It suggests `let Variant(binding_prefix local_pat) = target;` and returns `true` after linting.

## Dependencies
Uses `peel_blocks`, `strip_pat_refs`, HIR pattern/path matching, diagnostic `span_lint_and_sugg`, and source snippets.

## Integration Points
This is a helper called by the broader matches lint machinery, not an independent lint pass. The boolean return lets the caller avoid duplicate diagnostics.

## Risks
Only single-field tuple-struct-like patterns are supported. More complex infallible destructuring patterns are left to avoid unsafe rewrites.

## Test/Build Signals
Tests should cover reference patterns, binding modes, guarded-arm suppression, multi-arm suppression, body identity checks, expansion suppression, and returned boolean behavior in the caller.
