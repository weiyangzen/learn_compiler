# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/op.rs

## Purpose

This file infers types for unary and binary operators. It combines builtin operator typing with trait-based overloaded operator resolution, records selected operator methods, applies autoref adjustments for by-reference operators, and guides inference for ambiguous numeric and shift operations.

## Important APIs and Data Structures

- `infer_binop_expr` handles non-assignment binary operators, including short-circuit boolean operators.
- `infer_assign_op_expr` handles compound assignment such as `+=` and validates that the lhs is assignable.
- `infer_overloaded_binop` performs the common trait-operator path and returns lhs, rhs, and operator result types.
- `infer_user_unop` resolves overloadable unary operators `!` and unary `-`.
- `lookup_op_method` maps an operator to a lang-item trait method and queries method resolution through the inference table.
- `BinOpCategory` classifies operators as short-circuit, shift, math, bitwise, or comparison.
- `is_builtin_binop`, `is_op_by_value`, and `deref_ty_if_possible` provide builtin operator recognition and compatibility adjustments.

## Control Flow

`infer_binop_expr` special-cases logical `&&` and `||`: both operands are coerced to `bool`, and rhs divergence is suppressed because short-circuiting may skip it. Other operators first call `infer_overloaded_binop` as if the operation might be overloaded. Once lhs and rhs are known, the code checks whether the operation is actually builtin. If so, it enforces builtin relationships and equates the overloaded return type with the builtin return type to improve inference.

`infer_assign_op_expr` follows the same overloaded path for compound assignment. For builtin compound assignment it returns `()`, while overloaded assignment returns the method output. It then calls `check_lhs_assignable`.

`infer_overloaded_binop` infers the lhs. For ordinary binops it coerces lhs to a fresh type variable to avoid unnecessarily strict lifetime equality in trait matching. It creates a fresh rhs type variable, looks up the operator method before fully checking rhs, then checks rhs against that variable. On successful method lookup, it records autoref adjustments for assignment operators and comparison-like by-reference operators, writes method resolution, and returns the method output. On failure it returns the error type after ensuring rhs is still inferred where useful.

`lookup_op_method` resolves the operator trait and method lang items, then calls `lookup_method_for_operator` with not-yet-defined opaques treated as inference variables. If lookup fails, it constructs and evaluates a trait obligation for error information and optionally infers the rhs against its placeholder.

Unary operator inference resolves user overloads for `Not` and `Neg`; builtin numeric, bool, and integral cases keep the operand type to improve inference. Deref itself is not handled as an overloadable unary operator here.

## Dependencies

This file depends on syntax-level operator enums, HIR expression IDs, lang item lookup, method resolution, `Adjustment` and `AutoBorrow` recording, `Expectation` and `ExprIsRead` from expression inference, next-solver trait obligations, and the inference table. It depends on expression inference for recursively checking operands and on `expr.rs` for assignment lhs validation.

## Integration Points

Operator inference is called from `expr.rs` for `Expr::BinaryOp` and unary operations. It writes method resolutions used by later analysis and IDE features. It also writes expression adjustments for autoref operands, which are later revisited by `mutability.rs` when mutable operator variants may be required. Builtin operator typing feeds the same unification and coercion machinery used elsewhere, so operator choices affect fallback and trait obligation selection.

## Risks

The file intentionally treats all non-short-circuit binary operators as potentially overloaded first; changing this can degrade inference for generic or custom operator cases. Builtin recognition special-cases one immutable reference layer and scalar categories, so mismatches with rustc operator semantics can show up as false errors or wrong return types. The rhs placeholder design is important for cases like `String + &String`; changing lookup order can reduce coercion quality. Autoref adjustment insertion has a deliberate hack for rhs reborrows, so adjustment-chain invariants are fragile.

## Test and Build Signals

Tests should cover arithmetic, bitwise, shift, comparison, bool short-circuiting, compound assignment, overloaded `Add`/`Sub`/`PartialEq`/assignment traits, unary `!` and `-`, reference operands, shift result typing, and operator error recovery. Build signals include clean compilation and stable expression adjustments plus method resolutions for operator expressions.
