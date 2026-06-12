# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/infallible_destructuring_match.rs

## Purpose
Detects a `let` initializer that uses a single-arm normal `match` only to destructure an infallible one-field tuple variant, and suggests a direct `let` pattern.

## Important APIs/Data Structures
The module exports `check(cx, local) -> bool` for the parent match lint. It uses HIR `LetStmt`, `ExprKind::Match`, `MatchSource::Normal`, `PatKind::TupleStruct`, and binding-mode prefixes.

## Control Flow
The function requires a non-expanded local with an initializer that is a single-arm unguarded normal match. The arm pattern must be a tuple struct variant with exactly one argument, and that argument must bind the value returned by the arm body. It then suggests `let Variant(binding_prefix local_pat) = target;` and returns `true` to signal that it handled the local.

## Dependencies
Uses `strip_pat_refs`, `peel_blocks`, source snippet utilities, and the parent lint `INFALLIBLE_DESTRUCTURING_MATCH`.

## Integration Points
This submodule is invoked from the broader matches lint code when checking local statements. Returning `true` allows callers to avoid duplicate diagnostics.

## Risks
The recognizer is intentionally narrow: one arm, one tuple field, no guard, normal match source. It does not handle struct variants, tuple variants with multiple fields, or more complex body transformations.

## Test/Build Signals
Tests should cover direct tuple variant destructuring, reference patterns, guarded/non-normal matches, multiple fields, body not equal to binding, macro expansion, and snippet applicability.
