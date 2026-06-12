# Research: sources/rust-clippy/clippy_lints/src/pattern_type_mismatch.rs

## Purpose
Restricts implicit reference matching in patterns by reporting when pattern structure does not explicitly match the scrutinee type.

## Important APIs/Data Structures
Defines `PATTERN_TYPE_MISMATCH`, `DerefPossible`, and `Level`. Helpers are `apply_lint` and `find_first_mismatch`.

## Control Flow
The pass checks let statements, match arms, let expressions, and function parameters. It walks patterns, finds the first pattern adjustment whose source type is a reference, and emits a help message indicating whether dereferencing the expression is possible.

## Dependencies
Uses rustc pattern adjustments from type checking, HIR pattern walking, lint context source maps for macro exclusion, and diagnostic helpers.

## Integration Points
Standalone late lint pass over statements, expressions, and functions.

## Risks
It is a restriction lint and intentionally enforces a verbose style. It reports only the first mismatch per pattern to limit noise.

## Test/Build Signals
Tests should include lets, matches, `if let`/let expressions, function params, nested patterns, or-patterns, mutable references, macro exclusions, and top-vs-lower-level messaging.
