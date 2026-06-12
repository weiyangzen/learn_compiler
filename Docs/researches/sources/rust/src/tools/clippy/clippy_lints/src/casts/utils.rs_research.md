# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/utils.rs

## Purpose
This file provides shared numeric and enum helper logic for cast lints.

## Important APIs/data structures
`int_ty_to_nbits` maps integral types to bit widths using target pointer size for `isize`/`usize`. `enum_value_nbits` computes the bits needed for explicit enum values. `enum_ty_to_nbits` walks enum variants and discriminants to find the required representation range. `CastTo` and `is_signedness_cast` classify same-width signedness conversions.

## Control flow
The helpers are pure computations over rustc types and enum definitions. Enum range calculation tracks explicit discriminants, relative discriminants, signed and unsigned values, and overflow fallback. Signedness classification compares bit widths and sign status to decide whether a cast is to signed or unsigned.

## Dependencies
It depends on rustc middle type definitions, `TyCtxt`, enum `AdtDef`, discriminant metadata, and Clippy enum-value reading utilities.

## Integration points
Multiple cast modules call these helpers, including truncation, lossless, wrap, sign-loss, precision, and function-pointer numeric casts.

## Risks
Incorrect bit-width calculation would affect several lints at once. Target pointer width and unusual enum discriminants are the main edge cases. Overflow during enum range tracking must remain conservative.

## Test/build signals
Tests should indirectly cover this file through cast lint UI cases for integer widths, `usize/isize`, signedness conversions, and enum discriminants including explicit negative and large unsigned values.
