# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/union_expr_must_have_exactly_one_field.rs

## Purpose
This handler reports union literals with zero fields or more than one field.

## Important APIs/data structures
It consumes `hir::UnionExprMustHaveExactlyOneField`, uses `d.expr` for the syntax pointer, and emits rustc hard error `E0784`.

## Control flow
The entry point directly creates a stable diagnostic with the fixed message `union expressions should have exactly one field`. No fixes are provided because choosing the correct field/value is user intent.

## Dependencies
The file depends only on crate diagnostic types. Union literal arity detection is performed upstream.

## Integration points
The diagnostic mirrors rustc behavior and is part of the HIR diagnostics bridge.

## Risks
Range correctness depends on the expression pointer. No quick fix is safe for multi-field unions because deleting fields may change semantics.

## Test/build signals
The local test verifies a valid one-field union literal and invalid empty and two-field literals.
