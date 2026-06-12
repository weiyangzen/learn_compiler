# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_possible_truncation.rs

## Purpose
This file implements `CAST_POSSIBLE_TRUNCATION` and `CAST_ENUM_TRUNCATION`, warning when casts may or definitely do discard value bits.

## Important APIs/data structures
It uses `ConstEvalCtxt`, `Constant`, `ConversionType`-like bit-width reasoning through shared utils, `apply_reductions` for conservative expression range reductions, enum discriminant helpers, and diagnostic builders for suggestions and notes.

## Control flow
The checker computes source and target bit widths for integral and floating-point casts. It reduces apparent value range for expressions such as division, remainder, bit-and, shifts, `min`, `clamp`, and `signum`, then compares the reduced bit needs against the target. Enum casts are analyzed via discriminant ranges for definite truncation. When truncation is possible, it emits the appropriate lint and may add suggestions around `try_from` or explicit handling.

## Dependencies
The file depends on rustc type information, ABI integer layout, constant evaluation, enum discriminant utilities, HIR expression forms, and Clippy diagnostics/snippet helpers.

## Integration points
`casts/mod.rs` calls this for every cast to a numeric type before other numeric-risk lints. It uses shared `casts/utils.rs` helpers for bit widths and enum values.

## Risks
Range analysis is conservative and intentionally incomplete. Overly aggressive reductions could hide real truncation, while under-analysis can produce noisy warnings. Enum discriminant edge cases and target-dependent integer sizes are important.

## Test/build signals
Tests should cover int-to-smaller-int casts, float-to-int casts, enum truncation, constants, reductions via arithmetic methods/operators, signed and unsigned cases, and target-sized integers.
