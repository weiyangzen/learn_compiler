# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/redundant_pattern.rs

## Purpose
Implements the helper for `REDUNDANT_PATTERN`, replacing `name @ _` with a direct binding.

## Important APIs/Data Structures
`check(cx, pat)` matches AST `PatKind::Ident(annotation, ident, Some(right))` where `right` is `PatKind::Wild`. It preserves the binding annotation prefix in suggestions.

## Control Flow
For each pattern visited by the parent pass, the helper detects the redundant wildcard subpattern and emits a machine-applicable replacement containing only the binding annotation and identifier.

## Dependencies
Uses AST pattern structures, `EarlyContext`, `span_lint_and_sugg`, and `Applicability`.

## Integration Points
Called by `MiscEarlyLints::check_pat`; `REDUNDANT_PATTERN` is declared in `misc_early/mod.rs`.

## Risks
The check is syntactic and focused. It should avoid changing semantics because `x @ _` and `x` bind the same value, but span accuracy is important for preserving `ref`/`mut`.

## Test/Build Signals
Tests should include plain, `ref`, and `mut` bindings, nested patterns, match arms, let patterns, and cases where the right-hand side is not wildcard.
