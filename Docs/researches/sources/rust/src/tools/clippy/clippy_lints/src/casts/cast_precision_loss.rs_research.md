# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_precision_loss.rs

## Purpose
This file implements `CAST_PRECISION_LOSS`, warning when integer-to-float casts may lose precision because the float mantissa cannot represent every source value.

## Important APIs/data structures
`check(cx, expr, cast_from, cast_to)` uses shared integer bit-width lookup, float type matching, and `is_isize_or_usize` handling.

## Control flow
The checker requires an integral source and `f32` or `f64` target. It returns early unless the source is pointer-sized or has at least as many bits as the target float width. It then computes mantissa width (`23` for `f32`, `52` for `f64`) and emits a diagnostic describing source width versus target mantissa capacity.

## Dependencies
It depends on rustc type predicates, `FloatTy`, Clippy type utilities, shared cast utils, and diagnostics.

## Integration points
`casts/mod.rs` calls this only after confirming both source and target are numeric.

## Risks
Pointer-sized integers are described as architecture-dependent. The lint is intentionally conservative and does not inspect value ranges or constants, so some casts are harmless in practice.

## Test/build signals
Tests should cover `u32/u64` to `f32/f64`, small integers, `usize/isize`, non-float targets, and message wording for mantissa widths.
