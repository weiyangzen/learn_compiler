# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_arith_op.rs

## Purpose
Implements three arithmetic rewrites that replace integer arithmetic operators with method calls: checked, saturating, and wrapping arithmetic.

## Important APIs/data structures
- `replace_arith_with_checked`, `replace_arith_with_saturating`, and `replace_arith_with_wrapping` are assist entry points.
- `replace_arith(acc, ctx, kind)` contains shared logic.
- `parse_binary_op(ctx)` extracts `(lhs, op, is_assign, rhs)` from binary arithmetic or compound assignment syntax.
- `is_primitive_int(ctx, expr)` requires both operands to have integer or unsigned integer type.
- `ArithKind` stores the operation family and provides `assist_id`, `label`, and `method_name`.
- `utils::wrap_paren` protects receiver precedence before method-call generation.

## Control flow
1. Each public entry point calls `replace_arith` with its `ArithKind`.
2. Shared logic requires an empty selection and a binary expression at the cursor.
3. Accepts `+`, `-`, `*`, `/` and their compound assignment forms, rejecting other operators.
4. Uses semantic type information to require primitive integer operands.
5. Registers a grouped rewrite assist under "Replace arithmetic...".
6. Builds `lhs.<family>_<op>(rhs)` via syntax factory.
7. For compound assignments, wraps the method call in `lhs = <method_call>`.
8. Replaces the original binary expression with the generated expression.

## Dependencies
- Depends on HIR type inference through `ctx.sema.type_of_expr`.
- Depends on AST binary operator parsing and syntax factory method-call construction.
- Uses assist grouping so the checked/saturating/wrapping alternatives appear together.

## Integration points
- Assist ids are `replace_arith_with_checked`, `replace_arith_with_saturating`, and `replace_arith_with_wrapping`.
- Integrates with integer-overflow refactor workflows and likely appears as manual assists rather than diagnostics.

## Risks
- Only primitive integer operands are supported; custom `Add` implementations are intentionally rejected.
- Compound assignments duplicate the left-hand side as both receiver and assignment target; this can change evaluation for complex LHS expressions if not constrained by syntax/type assumptions.
- Checked arithmetic changes result type to `Option`, so the assist is not guaranteed compilation-preserving in all contexts.
- Division by zero and overflow semantics become explicit method semantics chosen by the user.

## Test/build signals
- Tests cover method-name mapping, simple operators, compound assignments, primitive integer gating, unsupported operators, non-empty selection rejection, and parenthesized receiver needs.
- Build signal is semantic assist tests requiring type inference in fixtures.
