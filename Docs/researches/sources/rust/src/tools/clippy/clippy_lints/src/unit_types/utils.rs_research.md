# Research: sources/rust/src/tools/clippy/clippy_lints/src/unit_types/utils.rs

## Purpose
This tiny utility module provides a shared predicate for recognizing the unit literal expression `()`.

## Important APIs/Data Structures
The only exported helper is `pub(super) fn is_unit_literal(expr) -> bool`.

## Control Flow
The helper returns true when the expression kind is an empty tuple expression.

## Dependencies
It depends only on rustc HIR `Expr` and `ExprKind`.

## Integration Points
`unit_arg.rs` uses it to avoid warning on explicit unit literals passed as arguments.

## Risks
The helper is intentionally syntactic. It does not treat constants, blocks returning unit, or paths to unit values as unit literals.

## Test/Build Signals
Tests should indirectly cover `()` versus `{}`, `unit_const`, and other unit-typed expressions through `UNIT_ARG`. Build risk is negligible.
