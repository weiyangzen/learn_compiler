# Research: sources/rust-clippy/clippy_lints/src/operators/verbose_bit_mask.rs

## Purpose
Suggests `trailing_zeros` for masks like `x & 0b1111 == 0` when the mask is a run of low bits above a configured threshold.

## Important APIs/Data Structures
`check` matches the full comparison shape and receives `threshold` from configuration.

## Control Flow
The lint requires equality to zero, a left-side bit-and expression, an integer mask literal, a zero right literal, and a mask whose zero/one pattern indicates contiguous low ones. It suggests `x.trailing_zeros() >= count_ones`.

## Dependencies
Uses literal HIR, `Pu128`, `Sugg`, `Applicability::MaybeIncorrect`, and `span_lint_and_then`.

## Integration Points
Called by `operators/mod.rs` for binary expressions with `verbose_bit_mask_threshold` from `Conf`.

## Risks
Only one operand ordering is recognized. The suggestion is maybe incorrect because integer type and semantic intent can matter.

## Test/Build Signals
Tests should cover threshold behavior, contiguous and non-contiguous masks, zero comparison, reversed expressions, and suggestion text.
