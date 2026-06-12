# Research: sources/rust/library/core/src/cmp/bytewise.rs

## Purpose

`cmp/bytewise.rs` defines the internal unsafe marker trait used when semantic equality is equivalent to raw byte equality. It enables equality optimizations for selected primitive, niche, nonzero, option, and fixed-size array types.

## Important APIs and Data Structures

- `BytewiseEq<Rhs = Self>` is a `#[rustc_specialization_trait]` unsafe const trait requiring `PartialEq<Rhs> + Sized`.
- `is_bytewise_comparable!` implements `BytewiseEq` for listed scalar and niche types.
- Implemented scalar groups include all integer types, `bool`, `char`, and `cmp::Ordering`.
- Implemented niche groups include `NonZero<integer>` and `Option<NonZero<integer>>`.
- `is_bytewise_comparable_array_length!` implements `BytewiseEq<[U; N]> for [T; N]` for selected array lengths when elements are bytewise comparable.

## Control Flow

There is no runtime algorithm in this file. It supplies marker impls that other code can specialize on. If a type pair satisfies `BytewiseEq`, consumers may replace elementwise `PartialEq` checks with a byte comparison because this file asserts layout, padding, provenance, and semantic equality constraints.

## Dependencies

The file depends on `crate::num::NonZero`, `PartialEq`, `Sized`, and `super::Ordering`. It is included and re-exported internally by `cmp.rs`, so downstream core modules can use the trait without exposing it publicly.

## Integration Points

The trait is intended for internal standard-library specialization, especially equality comparisons over slices, arrays, or aggregate structures where byte comparison is faster. Array impls are listed by concrete lengths because a const-generic impl would hit a specialization parameter repetition limitation.

## Risks

An unsafe impl is only valid when both sides have no padding, identical layout, no provenance-bearing bytes, and `eq`/`ne` exactly match byte equality. Floating-point types are deliberately excluded because `-0.0` and `+0.0` compare equal despite different bytes, and `NaN` behavior is not byte equality. Pointer-like or padding-containing types would be unsound. The fixed array length list may miss optimization opportunities but avoids specialization coherence errors.

## Test/Build Signals

Build signals include successful specialization-trait use and no conflicting impls for arrays or `NonZero` options. Behavioral tests should confirm bytewise equality agrees with `PartialEq` for every marked type and that excluded categories such as floats and pointer/provenance types are not accidentally marked. Layout tests around `Option<NonZero<T>>` and `Ordering` are relevant because the marker relies on niche and representation guarantees.
