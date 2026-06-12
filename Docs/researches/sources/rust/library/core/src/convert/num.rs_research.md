# Research: sources/rust/library/core/src/convert/num.rs

## Purpose

`convert/num.rs` generates the numeric `From` and `TryFrom` implementations used by `core::convert`. It covers float-to-int support for unchecked inherent methods, lossless numeric widening, bool conversions, pointer-width-sensitive integer conversions, and conversions involving `NonZero` integers.

## Important APIs and Data Structures

- Private `Sealed` prevents external implementations of `FloatToInt`.
- `FloatToInt<Int>` exposes unsafe `to_int_unchecked(self) -> Int` for `f16`, `f32`, `f64`, and `f128` to all integer targets.
- `impl_from_bool!` implements `From<bool>` for integer types.
- `impl_from!` implements lossless `From<small> for large` for selected integer, integer-to-float, and float-to-float pairs.
- `impl_float_from_bool!` implements `From<bool>` for float types, including feature-gated doctest scaffolding for `f16` and `f128`.
- `impl_try_from_unbounded`, `impl_try_from_lower_bounded`, `impl_try_from_upper_bounded`, and `impl_try_from_both_bounded` generate integer `TryFrom` impls with correct overflow error kinds.
- `impl_try_from_integer_for_bool!` implements `TryFrom<integer> for bool`.
- `impl_nonzero_int_from_nonzero_int!`, `impl_nonzero_int_try_from_int!`, and `impl_nonzero_int_try_from_nonzero_int!` cover `NonZero<T>` conversions.

## Control Flow

Unchecked float-to-int conversions delegate to `crate::intrinsics::float_to_int_unchecked`, with all safety obligations on the caller. Lossless `From` impls use casts after debug assertions that the destination bounds include the source range. Bool-to-number conversions cast false to zero and true to one.

Integer `TryFrom` impls select a generated bounds strategy. Unbounded conversions immediately return `Ok(value as Self)`. Lower-bounded conversions reject negative signed sources for unsigned targets with `NegOverflow`. Upper-bounded conversions reject values greater than the target maximum with `PosOverflow`. Both-bounded conversions check min and max. Bool `TryFrom` accepts only `0` and `1`, reporting negative or positive overflow for other signed values.

Pointer-sized conversions are generated inside `target_pointer_width` modules for 16-, 32-, and 64-bit targets. `NonZero` widening converts the inner value and rebuilds with `new_unchecked`; fallible integer-to-nonzero rejects zero; fallible nonzero-to-nonzero first converts the inner value and then rebuilds without a zero check because the source is nonzero and successful target conversion cannot produce zero.

## Dependencies

The module depends on `crate::num::{IntErrorKind, TryFromIntError}` and later `crate::num::NonZero`. It uses conversion traits from the parent module, numeric primitive constants, compiler intrinsics, target cfgs, unstable feature gates for `f16`, `f128`, `f32_from_f16`, and const conversion.

## Integration Points

`convert/mod.rs` imports this module and reexports `FloatToInt`. Numeric primitives, `NonZero` APIs, `TryFromIntError`, and rustc's intrinsic conversion support all meet here. The impl matrix is visible to user code through `From`, `TryFrom`, `Into`, and `TryInto`, including error handling through `TryFromIntError`.

## Risks

The impl matrix must stay coherent with blanket impls in `convert/mod.rs`. A wrong bounds category can silently accept truncating casts or return the wrong `IntErrorKind`. Pointer-width modules must match target integer ranges exactly. Unsafe `NonZero::new_unchecked` is sound only because nonzero-ness is preserved by successful numeric conversions. Float conversions are intentionally limited to lossless pairs; adding lossy `From` impls would violate conversion trait expectations and may disturb type inference, as noted for `f16 -> f32`.

## Test/Build Signals

Build coverage should include 16-, 32-, and 64-bit pointer-width cfgs, const conversion gates, `f16`/`f128` feature combinations, and coherence with blanket `TryFrom`. Behavioral tests should exercise boundary values for every generated `TryFrom` category, bool values below/above `0..=1`, `TryFromIntError` kinds (`NegOverflow`, `PosOverflow`, `Zero`), `NonZero` preservation, and unsafe float-to-int call sites under their required preconditions.
