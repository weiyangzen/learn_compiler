# Research: sources/rust-clippy/clippy_lints/src/implicit_saturating_add.rs

## Purpose

`implicit_saturating_add.rs` detects manual maximum-bound checks followed by `+= 1` and suggests `saturating_add(1)`.

## Important APIs/Data Structures

The pass is `ImplicitSaturatingAdd`. Helpers are `get_int_max`, `get_const`, and `invert_op`, using constant evaluation and integer type metadata.

## Control Flow

`check_expr` matches `if cond { target += 1 }` with no else. It extracts an integer constant comparison from the condition, accepts `!=` or `<` forms normalized by `invert_op`, checks that the constant equals the target integer type's maximum, verifies the condition target equals the assignment target under the same syntax context, and emits `target = target.saturating_add(1);`, wrapping in braces when the if is itself an else branch.

## Dependencies

Dependencies include constant evaluation utilities, HIR if/block/statement/assignment nodes, type inspection for integer max values, spanless equality, parent-expression lookup, snippets, and Clippy diagnostics.

## Integration Points

This style lint is a narrow pattern matcher and complements the more complex saturating subtraction lint.

## Risks

False negatives are expected for increments other than literal unsuffixed `1`, complex blocks, or equivalent comparisons not recognized by `get_const`. Correctness depends on matching the exact target expression and integer type maximum.

## Test/Build Signals

Tests should cover signed and unsigned integer types, `!= MAX`, `< MAX`, reversed comparisons, else-branch wrapping, suffixed literals, non-one increments, nested blocks, macro contexts, and non-integral targets.
