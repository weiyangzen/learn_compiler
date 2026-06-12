# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/invalid_upcast_comparisons.rs

## Purpose

Finds comparisons where a value is upcast to a wider integer type and compared to a constant outside the original type's bounds, making the comparison always true or false.

## Important APIs/Data Structures

`check` normalizes comparisons using `clippy_utils::comparisons`. `numeric_cast_precast_bounds` computes the min/max of the pre-cast integer type. `upcast_comparison_bounds_err` applies relation-specific bound checks.

## Control Flow

The lint normalizes the relation and operands, obtains pre-cast bounds for each side independently, constant-evaluates the other side, then determines whether `Eq`, `Ne`, `<`, or `<=` is impossible or guaranteed. It reports the original cast expression's source snippet.

## Dependencies

Depends on layout size queries to distinguish true widening from same-size casts, `FullInt`, rustc integer type bounds, comparison normalization, snippets, and diagnostics.

## Integration Points

Called by `Operators::check_expr` for binary comparisons. It complements absurd-extreme comparisons by focusing on explicit casts.

## Risks

Same-size casts are skipped because signedness wrapping can invalidate range reasoning. `isize`/`usize` bounds use the current compilation target.

## Test/Build Signals

Signals include UI tests for signed and unsigned upcasts, same-size casts, each comparison relation, target pointer width, and constants on either side.
