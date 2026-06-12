# Research: sources/rust/library/core/src/char/convert.rs

## Purpose

`char/convert.rs` implements conversions between `char`, integer types, and string parsing. It provides the validation logic for Unicode scalar values and the error types used by `char` conversion APIs.

## Important APIs/Data Structures

- `from_u32` returns `Option<char>` after validating a `u32` as a Unicode scalar value.
- `from_u32_unchecked` transmutes a `u32` to `char` after an unsafe-precondition check.
- `From<char>` is implemented for `u32`, `u64`, and `u128`.
- `TryFrom<char>` is implemented for `u8`, `u16`, and `usize` with `TryFromCharError`.
- `From<u8> for char` maps bytes directly to the same U+0000..=U+00FF scalar values.
- `ParseCharError` distinguishes empty strings from strings with too many chars for `FromStr for char`.
- `CharTryFromError` reports failed `u32` to `char` validation.
- `from_digit` maps numeric values below a radix to ASCII digit or lowercase ASCII letter chars.

## Control Flow

Safe `u32` conversion delegates to `char_try_from_u32`. That helper performs a compact range check that rejects values above U+10FFFF and surrogate code points U+D800..=U+DFFF by permuting the surrogate range with XOR and using one unsigned comparison. Valid values are converted with `transmute`.

Unchecked conversion wraps the same operation in `assert_unsafe_precondition`, preserving const and UB-check diagnostics while leaving the safety contract to the caller. Integer widening conversions from `char` use direct casts. Narrowing conversions first convert `char` to `u32`, then delegate to the target integer's `TryFrom`.

`FromStr for char` advances a `chars()` iterator twice: no first item is `EmptyString`, exactly one item succeeds, and any second item is `TooManyChars`. `from_digit` panics for radix above 36, returns `None` when `num >= radix`, and otherwise maps `0..=9` to `'0'..='9'` and larger digits to `'a'..='z'`.

## Dependencies

The file depends on `crate::char::TryFromCharError`, `crate::error::Error`, formatting, `mem::transmute`, `str::FromStr`, and UB precondition checking. It is called by public wrappers in `char/mod.rs` and inherent methods in `char/methods.rs`.

## Integration Points

This module backs `char::from_u32`, `char::from_u32_unchecked`, `char::from_digit`, `TryFrom<u32> for char`, `FromStr for char`, and numeric conversions exposed through core and std. It also supplies conversion error types re-exported by `char/mod.rs`.

## Risks

The highest-risk boundary is constructing a `char` from raw bits. `char_try_from_u32` must exactly reject surrogate and out-of-range values; any mistake can create invalid `char` values and language UB. `from_u32_unchecked` depends on caller correctness despite debug precondition checks. `TryFrom<char> for usize` is target-width dependent, so tests must account for small pointer-width targets.

## Test/Build Signals

Doctests cover integer widening sizes, narrowing success and failure, `From<u8>`, parsing empty/single/multiple chars, `from_u32` invalid values, and `from_digit` radix behavior. Build signals include const conversion gates, unsafe precondition instrumentation, and platform-specific `usize` conversion behavior. Edge tests should include U+D7FF, U+D800, U+DFFF, U+E000, U+10FFFF, and U+110000.
