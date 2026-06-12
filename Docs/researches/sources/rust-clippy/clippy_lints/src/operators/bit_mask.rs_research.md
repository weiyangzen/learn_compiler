# Research: sources/rust-clippy/clippy_lints/src/operators/bit_mask.rs

## Purpose
Detects comparisons involving `&` or `|` bit masks that are impossible or ineffective, emitting `BAD_BIT_MASK` or `INEFFECTIVE_BIT_MASK`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helpers include `invert_cmp`, `check_compare`, `check_bit_mask`, `check_ineffective_lt`, `check_ineffective_gt`, and `fetch_int_literal`. Constant values are represented through `clippy_utils::consts::Constant`.

## Control Flow
`check` only handles comparison operators. It finds the integer literal side, normalizes reversed comparisons, recognizes a nested binary bit operation, masks comparison constants down to primitive integer width, and applies operator-specific arithmetic tests for bad or removable masks.

## Dependencies
Uses `ConstEvalCtxt` for literal evaluation, `is_from_proc_macro` to avoid macro-origin masks, `LateContext` type information, and Clippy diagnostic helpers.

## Integration Points
Called from `operators::Operators::check_expr` for every binary expression. It relies on lint declarations in `operators/mod.rs`.

## Risks
Correctness depends on constant evaluation and integer-width clipping. Pointer-sized integral types are intentionally excluded from width clipping, so target-width behavior can affect edge cases.

## Test/Build Signals
Regression tests should cover `&`, `|`, reversed comparisons, signed/unsigned widths, proc-macro spans, and power-of-two thresholds for ineffective masks.
