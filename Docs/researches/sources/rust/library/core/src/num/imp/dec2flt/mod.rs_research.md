# Research: sources/rust/library/core/src/num/imp/dec2flt/mod.rs

## Purpose

`dec2flt/mod.rs` is the decimal-string-to-float conversion entry point and module coordinator. It documents the parsing problem, wires together fast path, Eisel-Lemire, and slow fallback algorithms, and defines the `Lemire` extension trait used by the conversion pipeline.

## Important APIs and Data Structures

- `dec2flt<F: Lemire>(&str) -> Result<F, ParseFloatError>` is the main conversion routine.
- `Lemire` extends `FloatExt` with fast-path exponent/mantissa constants, `pow10_fast_path`, and `from_u64`.
- `biased_fp_to_float` packs `BiasedFp` fields into the target float bit representation.
- `pfe_empty` and `pfe_invalid` construct internal parse errors.
- Implementations are provided for `f32`, `f64`, and conditionally `f16`.

## Control Flow

The entry point strips an optional sign, rejects empty and sign-only strings, parses either a finite number or `inf`/`nan`, then applies the sign to the parsed `Decimal`. It optionally tries the native fast path, runs `lemire::compute_float`, rechecks truncated-mantissa ambiguity when needed, falls back to `slow::parse_long_mantissa` for negative sentinel exponents, packs the float bits, and reapplies the sign.

## Dependencies

The module imports `common::BiasedFp`, `lemire`, `parse`, `slow`, `FloatExt`, and parse error types. It declares child modules including `common`, `decimal`, `decimal_seq`, `fpu`, `lemire`, `parse`, `slow`, and `table`.

## Integration Points

This is used by core numeric parsing for primitive floats. It exposes internals under the unstable `dec2flt` feature for tests, and its trait constants are consumed by `decimal.rs`, `lemire.rs`, and `slow.rs`.

## Risks

The orchestration must avoid double rounding by doing one final conversion at the target precision. Error handling must distinguish invalid syntax from special values. The `many_digits` ambiguity check is essential; skipping it can make Eisel-Lemire accept inputs whose truncated mantissa changes the rounded result.

## Test and Build Signals

Signals include parser tests for signs, empty strings, finite syntax, `inf`, `infinity`, `nan`, size-optimized builds, and all supported float widths. The comments identify `src/tools/test-float-parse` as the stronger correctness suite beyond unit tests.
