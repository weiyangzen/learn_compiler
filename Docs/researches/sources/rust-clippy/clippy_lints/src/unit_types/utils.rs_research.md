# Research: sources/rust-clippy/clippy_lints/src/unit_types/utils.rs

## Purpose
Provides shared helpers for unit-type lints.

## Important APIs/Data Structures
`is_unit_literal` checks whether an expression is the literal unit tuple `()`.

## Control Flow
The helper pattern-matches `ExprKind::Tup([])` and returns a boolean.

## Dependencies
Uses rustc HIR expression kinds only.

## Integration Points
Used by `unit_arg.rs` to avoid warning when callers intentionally pass `()`.

## Risks
The helper is syntactic, so aliases or constants of unit are not treated as literals.

## Test/Build Signals
Indirect tests through `UNIT_ARG` should show that literal `()` is accepted while blocks or calls returning unit are linted.
