# Research: sources/rust-clippy/clippy_lints/src/ifs/same_functions_in_if_cond.rs

## Purpose

`same_functions_in_if_cond.rs` detects consecutive if conditions with the same function-call shape even when the expressions are not value-identical enough for `IFS_SAME_COND`.

## Important APIs/Data Structures

The public helper is `check(cx, conds)`. It groups expressions with `search_same` and `hash_expr`, using a custom equality closure that compares spanless expression shape after excluding exact value equality.

## Control Flow

`check` skips macro-expanded condition pairs, avoids duplicating `IFS_SAME_COND` by returning false for `eq_expr_value`, then uses `SpanlessEq` to find conditions containing the same function calls or call-shaped structure. Matching groups are reported with all condition spans.

## Dependencies

Dependencies include Clippy diagnostics, spanless equality, value equality, expression hashing/search helpers, HIR expressions, late lint context, and root syntax context.

## Integration Points

It is called by `ifs/mod.rs` immediately after the exact repeated-condition check, giving a pedantic signal for suspicious repeated calls with potential side effects.

## Risks

The lint is intentionally more heuristic than `IFS_SAME_COND`. It can flag intentional repeated side-effecting calls, so it is pedantic and avoids macro-expanded conditions and exact duplicates already covered elsewhere.

## Test/Build Signals

Tests should cover repeated function calls with different comparisons, exact duplicate conditions suppressed by sibling lint, macro-expanded conditions, method calls, nested call expressions, and multi-branch groups.
