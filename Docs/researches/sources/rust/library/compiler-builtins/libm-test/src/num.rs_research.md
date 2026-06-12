# Research: sources/rust/library/compiler-builtins/libm-test/src/num.rs

## Purpose

Supplies numeric utilities used by generators and validators: ULP stepping, NaN payload constants, representational distance, and evenly spaced float/integer iterators.

## Important APIs/Data Structures

`FloatExt` extends `Float` with `next_up`, `n_up`, `next_down`, `n_down`, `TINY_BITS`, and `consts`. `Consts<F>` constructs canonical positive/negative quiet and signaling NaN patterns. `ulp_between` measures representational distance while treating signed zero specially. `logspace` returns a float iterator spaced by ULP distance, and `linear_ints` returns an integer iterator over a range. `full_range` produces `MIN..=MAX` for integer-like types.

## Control Flow

ULP stepping manipulates raw float bits while saturating at infinities and preserving NaNs. `n_up`/`n_down` optimize repeated single-ULP moves, including zero crossing behavior. `logspace` computes the ULP span between endpoints, derives a spacing from requested steps, and repeatedly calls `n_up`. `linear_ints` computes integer spacing from the absolute range and requested count, using wrapping addition after yielding each item.

## Dependencies

The file depends on `libm::support::Float` and re-exported integer traits `Int`/`MinInt`. Its functions are consumed by `edge_cases.rs`, `spaced.rs`, and precision validation logic. The internal tests use the local `f8` type to exhaustively exercise stepping on a tiny float domain.

## Integration Points

Generators rely on this module for deterministic domain coverage. Edge-case generation uses `next_up`, `next_down`, and NaN constants; spaced generation uses `logspace`, `linear_ints`, and `full_range`; validation logic uses ULP-style bit comparisons.

## Risks

The most sensitive behavior is around signed zero and infinities. `logspace` tends to skip negative zero, so callers must include signed zeros explicitly. Integer spacing requires at least two requested steps and can panic if callers pass a bad count.

## Test/Build Signals

This file contains unit tests for next-up/down behavior, batched stepping, ULP distance, and log spacing using `f8`. Broader build signals come from generator tests that would fail counts or miss edge values if these helpers regress.
