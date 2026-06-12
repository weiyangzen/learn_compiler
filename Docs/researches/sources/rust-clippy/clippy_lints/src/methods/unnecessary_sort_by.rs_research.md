# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_sort_by.rs

## Purpose
Detects `sort_by` closures that can be replaced with `sort`, `sort_by_key`, `sort_unstable`, or `sort_unstable_by_key`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Internal structures include `LintTrigger`, `SortByKeyDetection`, `BindingSource`, `BindingKey`, `BindingValue`, and `BindingMap`. Core helpers are `mapping_of_mirrored_pats`, `mirrored_exprs`, and `detect_lint`.

## Control Flow
The module verifies the method belongs to slices and the closure has two mirrored parameters. It maps left and right bindings through potentially nested patterns, then checks for `left_expr.cmp(right_expr)` over mirrored expressions. Plain binding comparison becomes `sort`; key extraction becomes `sort_by_key`; reversed order wraps the key in `core/std::cmp::Reverse` and downgrades applicability.

## Dependencies
Uses HIR pattern/expression recursion, slice method resolution, `Ord` trait checks, copy/reference analysis, `std_or_core`, snippets, `Sugg`, and diagnostics.

## Integration Points
Emits `UNNECESSARY_SORT_BY`, with `is_unstable` selecting stable versus unstable replacement names.

## Risks
Mirrored pattern detection is complex and must avoid suggesting key extraction when borrowing, lifetimes, field moves, or non-copy values would change semantics.

## Test/Build Signals
Tests should include simple `a.cmp(b)`, key comparisons, reverse comparisons, nested tuple/struct patterns, reference patterns, non-copy fields, stable and unstable methods, and `no_std` handling.
