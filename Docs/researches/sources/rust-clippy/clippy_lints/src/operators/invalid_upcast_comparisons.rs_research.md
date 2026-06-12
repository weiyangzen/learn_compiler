# Research: sources/rust-clippy/clippy_lints/src/operators/invalid_upcast_comparisons.rs

## Purpose
Detects comparisons that are always true or false because an integer was widened before comparison with an out-of-range constant.

## Important APIs/Data Structures
`check` normalizes comparisons. `numeric_cast_precast_bounds` derives original integer bounds. `upcast_comparison_bounds_err` decides whether the relation is constant.

## Control Flow
The lint normalizes operands and relation, computes bounds for casts on either side, evaluates the opposite operand as a full integer, and reports based on equality or ordering bounds.

## Dependencies
Uses `clippy_utils::comparisons`, `ConstEvalCtxt`, `FullInt`, layout sizes, integer type enums, snippets, and diagnostics.

## Integration Points
Called by `operators/mod.rs` on non-expanded binary expressions and emits `INVALID_UPCAST_COMPARISONS`.

## Risks
Same-size casts are skipped because sign changes can wrap. Target-dependent `isize`/`usize` bounds can affect diagnostics.

## Test/Build Signals
Tests should include signed and unsigned casts, both operand positions, each comparison relation, same-size cast suppression, and pointer-width-sensitive cases.
