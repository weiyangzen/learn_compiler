# Research: sources/rust-clippy/clippy_lints/src/casts/utils.rs

## Purpose
This file provides small shared utilities for cast-related lints. Its focus is bit-width reasoning for integral types and enum discriminants, plus recognizing casts that only change signedness.

## Important APIs and Data Structures
- `int_ty_to_nbits(tcx, ty)` returns the bit width for Rust integer types, including pointer-width handling for `isize` and `usize`.
- `enum_value_nbits(value)` computes the number of bits required to represent an explicit enum discriminant value.
- `enum_ty_to_nbits(adt, tcx)` scans enum variants and estimates the maximum discriminant bit width across explicit and relative discriminants.
- `CastTo` is a two-variant enum identifying whether a signedness-only cast targets a signed or unsigned type.
- `is_signedness_cast(cast_from, cast_to)` recognizes same-width `Int`/`Uint` pairs.

## Control Flow
The type-width helpers pattern-match rustc `TyKind` values and enum discriminant metadata. `enum_ty_to_nbits` folds over variants while tracking the current explicit discriminant base and minimum/maximum observed values, then computes the maximum signed or unsigned bit width needed. `is_signedness_cast` compares the signed and unsigned families through rustc integer type conversion helpers.

## Dependencies
The file uses `clippy_utils::ty::{EnumValue, read_explicit_enum_value}` to interpret explicit enum values. It depends on rustc middle type structures such as `Ty`, `TyCtxt`, `AdtDef`, `VariantDiscr`, `IntTy`, and `UintTy`.

## Integration Points
These helpers are consumed by multiple files in the `casts` module to decide when casts are lossy, truncating, sign-changing, or redundant. They centralize width calculations so individual cast lint files do not duplicate layout and enum-discriminant logic.

## Risks
The enum bit-width computation is conservative around overflow and unreadable explicit values. Any change in rustc discriminant representation or enum layout assumptions could require updates. Signed negative values need careful two's-complement-style bit accounting, which is easy to regress with simplification.

## Test and Build Signals
Good test coverage would exercise signed and unsigned integer widths, pointer-width dependent `usize` and `isize`, enums with explicit negative values, large unsigned values, relative discriminants after explicit values, empty enums, and signedness-only casts. Build signals are tied to rustc type API changes and `clippy_utils::ty` helper signatures.
