# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/double_comparison.rs

## Purpose

Simplifies duplicated comparisons joined by `||` or `&&`, for example `x == y || x < y` into `x <= y`.

## Important APIs/Data Structures

`check` compares two child binary expressions with `eq_expr_value` and maps pairs of comparison operators to a single replacement operator.

## Control Flow

The function only proceeds when both child comparisons compare the same left and right expressions in the same syntax context. It then recognizes a fixed table of `Or` and `And` combinations and emits a machine-applicable suggestion using snippets of the original operands.

## Dependencies

Depends on Clippy diagnostics and snippets, `eq_expr_value`, rustc HIR `BinOpKind`, and the DOUBLE_COMPARISONS lint declaration.

## Integration Points

Called from `Operators::check_expr` for every binary expression. It complements `const_comparisons`, which handles double comparisons against constants.

## Risks

The rewrite table is intentionally narrow and requires operand order to match exactly. It does not reorder operands or account for side effects beyond `eq_expr_value`'s value comparison.

## Test/Build Signals

UI tests should cover all table entries, nonmatching operand order, macro contexts, and suggestion applicability.
