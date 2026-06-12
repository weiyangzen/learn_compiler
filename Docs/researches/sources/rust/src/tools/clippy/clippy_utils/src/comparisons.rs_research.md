# Research: sources/rust/src/tools/clippy/clippy_utils/src/comparisons.rs

## Purpose
This small module normalizes comparison operators so lints can reason about comparisons in a common left-to-right form.

## Important APIs/Data Structures
`Rel` is a normalized relation enum with `Lt`, `Le`, `Eq`, and `Ne`. `normalize_comparison` maps a `BinOpKind` and two HIR expressions into an optional `(Rel, lhs, rhs)` tuple.

## Control Flow
`normalize_comparison` returns `<` and `<=` unchanged, flips operands for `>` and `>=`, and maps equality/inequality to `Eq`/`Ne`. Non-comparison operators return `None`.

## Dependencies
The file depends only on `rustc_hir::{BinOpKind, Expr}` and derives standard comparison/debug traits for `Rel`.

## Integration Points
Lints that inspect comparison expressions can call this helper to avoid duplicating operator normalization logic.

## Risks
The equality case returns `(Rel::Eq, rhs, lhs)` rather than preserving operand order. That is semantically fine for equality but callers that care about original source order must inspect the original expression separately.

## Test/Build Signals
Tests should validate each supported operator, operand flipping for `Gt`/`Ge`, and `None` for arithmetic/logical operators.
