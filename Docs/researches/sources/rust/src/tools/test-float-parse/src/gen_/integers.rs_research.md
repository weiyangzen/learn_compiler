# Research: sources/rust/src/tools/test-float-parse/src/gen_/integers.rs

## Purpose

This module generates integer decimal strings, covering all small values around zero and selected large values around powers of two and integer type boundaries.

## Important APIs and Data Structures

Important structures are `SmallInt`, `LargeInt<F>`, `SMALL_VALUES`, `LARGE_POWERS`, `LARGE_PERTURBATIONS`, and `LargeInt::EDGE_CASES`. Both generators implement `Generator<F>` with integer write contexts.

## Control Flow

`SmallInt` iterates every `i32` value from `-2^19` through `2^19`. `LargeInt` builds bases from powers of two and notable integer limits, perturbs each base by `-256..=256`, saturates additions, and renders the resulting `i128` as decimal text.

## Dependencies

Dependencies are standard ranges, formatting, `BoxGenIter`, and the shared `Float`/`Generator` traits. Large integer coverage relies on `i128` arithmetic.

## Integration Points

It integrates with `register_float` as `large integer values` and `small integer values`. The exact rational validator then checks parser output for integer inputs across float types.

## Risks

Risks include off-by-one errors in `total_tests`, accidental removal of signed and boundary cases, and saturation hiding distinct perturbation values at `i128` extremes. Large ranges can also add runtime pressure.

## Test and Build Signals

Signals are executed-count warnings from the runner, parser failures on integer strings, and targeted runs filtered by `int small` or `int large`.
