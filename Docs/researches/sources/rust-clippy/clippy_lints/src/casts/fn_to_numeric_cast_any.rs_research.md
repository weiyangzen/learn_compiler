# Research: sources/rust-clippy/clippy_lints/src/casts/fn_to_numeric_cast_any.rs

## Purpose

`fn_to_numeric_cast_any.rs` implements `FN_TO_NUMERIC_CAST_ANY`, the broad restriction lint for casting function values to any numeric type.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_from_expr, cast_from, cast_to)`. It inspects whether the source is a function definition or function pointer and whether the target is numeric.

## Control Flow

`check` emits when a function-like value is cast to a numeric type, independent of whether truncation is known. It exists for users who want to ban all such casts, while narrower function-cast lints handle common or dangerous subsets.

## Dependencies

Dependencies include Clippy diagnostics, rustc HIR expressions, type APIs, and the parent lint constant.

## Integration Points

The casts dispatcher calls this in the numeric-target branch before the pointer-sized and truncation-specific function cast checks.

## Risks

Risks are intentional low-level code patterns such as symbol-address inspection. Because this is a restriction lint, false positives are acceptable for users who opt in.

## Test/Build Signals

Build signals are successful registration in the casts pass. Tests should cover function items, function pointers, non-function expressions, numeric and nonnumeric targets, and simultaneous behavior with narrower function cast lints.
