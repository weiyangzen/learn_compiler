# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/identity_op.rs

## Purpose

Detects identity operations on integral expressions, such as `x + 0`, `x * 1`, `x & -1`, shifts by zero, division by one, and constant remainders that preserve the left operand.

## Important APIs/Data Structures

`check` is the entry point. Helpers include `is_allowed`, `is_redundant_op`, `check_remainder`, `needs_parenthesis`, `span_ineffective_operation`, `expr_is_erased_ref`, and associated-function/type-annotation guards.

## Control Flow

After type and inference guards, the lint peels references from operands, checks the operator-specific identity constant, calculates whether the replacement expression needs parentheses or dereferencing, and emits a suggestion over the full binary expression. Remainder is handled by comparing constant operand magnitudes.

## Dependencies

Uses Clippy const evaluation, integer clipping/sign extension helpers, expression-use-site analysis, snippet generation, rustc HIR parent traversal, and type checking.

## Integration Points

Called by `Operators::check_expr` for binary expressions. It coexists with ERASING_OP, modulo_one, and numeric-arithmetic lints, so operator dispatch order matters for diagnostics.

## Risks

Suggestion correctness depends heavily on parenthesization, reference coercion, and associated-function inference. The file contains targeted guards for cases where removing the identity operand would change parsing or inference.

## Test/Build Signals

Signals include UI tests for all identity operators, reference coercions, block/if/match parenthesization, associated `Default::default()` cases, remainder constants, and `1 << 0` exemption.
