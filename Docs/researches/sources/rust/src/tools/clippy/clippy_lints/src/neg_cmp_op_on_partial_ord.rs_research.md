# Research: sources/rust/src/tools/clippy/clippy_lints/src/neg_cmp_op_on_partial_ord.rs

## Purpose
Warns on negated comparison operators like `!(a < b)` for types that implement `PartialOrd` but not `Ord`, where incomparability makes the meaning easy to misread.

## Important APIs/data structures
`NEG_CMP_OP_ON_PARTIAL_ORD` is a late lint. It inspects `ExprKind::Unary(UnOp::Not)` wrapping binary comparison operators and checks the left operand type against `PartialOrd` and `Ord`.

## Control flow
`check_expr` matches `!(left < right)`, `<=`, `>`, or `>=`, skips external macros, queries trait implementations, and emits a diagnostic when the type is partially ordered but not totally ordered.

## Dependencies
Uses Clippy `implements_trait`, lang item lookup for `PartialOrd`, diagnostic item lookup for `Ord`, HIR expression kinds, and lint context source-map checks.

## Integration points
Runs as a late expression lint after type checking so it can distinguish floats or other partial orders from ordinary total-order types.

## Risks
The lint gives no automated rewrite because preserving the intended handling of `None` from `partial_cmp` is semantic. Missing trait metadata prevents linting.

## Test/build signals
Tests should cover floats, custom `PartialOrd` without `Ord`, types implementing both traits, all four comparison operators, non-comparison negation, and macro-generated code.
