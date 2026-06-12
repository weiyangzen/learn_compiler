# Research: sources/rust/library/core/src/range.rs

## Purpose

This file defines replacement range types intended to supersede legacy `core::ops` range structs in a future edition. It provides `Range`, `RangeInclusive`, `RangeFrom`, and `RangeToInclusive`, their formatting, containment and emptiness helpers, range-bound conversions, legacy conversions, and iterator reexports.

## Important APIs/data structures

- `pub struct Range<Idx> { pub start: Idx, pub end: Idx }` represents `start <= x < end`. It derives copy/hash/const clone/default/partial equality/equality and has `Debug`, `iter`, `contains`, `is_empty`, `RangeBounds`, `IntoBounds`, and conversions to/from `legacy::Range`.
- `pub struct RangeInclusive<Idx> { pub start: Idx, pub last: Idx }` represents `start <= x <= last`. It derives clone/copy/equality/hash and has `Debug`, `contains`, `is_empty`, `iter`, `RangeBounds`, `IntoBounds`, and conversions to/from `legacy::RangeInclusive`.
- `pub struct RangeFrom<Idx> { pub start: Idx }` represents `x >= start`. It derives copy/hash/const clone/equality and has `Debug`, `iter`, `contains`, `RangeBounds`, `IntoBounds`, `OneSidedRange`, and conversions to/from `legacy::RangeFrom`.
- `pub struct RangeToInclusive<Idx> { pub last: Idx }` represents `x <= last`. It derives copy/clone/equality/hash and has `Debug`, `contains`, `RangeBounds`, `IntoBounds`, `OneSidedRange`, and conversions to/from `legacy::RangeToInclusive`.
- `mod iter` and public reexports expose `RangeIter`, `RangeInclusiveIter`, and `RangeFromIter`.
- `pub mod legacy` reexports legacy `core::ops` range types under an unstable transitional module.

## Control flow

The range structs are plain data carriers. `Debug` impls print range syntax manually (`start..end`, `start..=last`, `start..`, `..=last`). `iter` clones the range and calls `into_iter`, which is implemented in `range/iter.rs`.

Containment delegates to each type's `RangeBounds` implementation, keeping logic centralized in the `RangeBounds::contains` default behavior. Emptiness uses partial ordering directly: `Range` is empty unless `start < end`; `RangeInclusive` is empty unless `start <= last`, so incomparable endpoints such as NaN make ranges empty.

`RangeBounds` impls return the appropriate `Bound<&T>` pair. Special `Range<&T>` variants intentionally avoid `T: ?Sized` and return already-borrowed endpoints. `IntoBounds` consumes the range and returns owned `Bound<T>` pairs. `OneSidedRange` impls encode one-sided ranges as a bound kind plus endpoint.

Conversions to legacy types copy fields directly, except `RangeInclusive::from(legacy::RangeInclusive<T>)` asserts the legacy value is not exhausted before extracting `into_inner`.

## Dependencies

- Uses `crate::fmt` for `Debug` output and `crate::hash::Hash` for derives.
- Uses `crate::iter::Step` to constrain iterator-producing methods.
- Uses `crate::ops::Bound::{Included, Excluded, Unbounded}` and traits `RangeBounds`, `IntoBounds`, `OneSidedRange`, and `OneSidedRangeBound`.
- Depends on sibling module `range::iter` for iterator types and sibling module `range::legacy` for transitional conversions to `core::ops` range types.
- Uses lang items such as `RangeCopy`, `RangeInclusiveCopy`, `RangeFromCopy`, and `RangeToInclusiveCopy` to integrate with compiler range handling.

## Integration points

- Provides the public `core::range` replacement API and bridges it to current `core::ops` legacy types.
- Iterator integration is split into `range/iter.rs`, so any field or invariant change must be reflected in iterator wrappers and legacy conversions.
- `RangeBounds` and `IntoBounds` implementations connect these types to slicing, indexing, and generic bound-consuming APIs.
- `OneSidedRange` implementations integrate `RangeFrom` and `RangeToInclusive` with APIs that accept a single start/end endpoint.
- Stability attributes indicate an edition-transition plan: syntax still constructs legacy types today, and these new types are reachable through `core::range` and `From` conversions.

## Risks

- `RangeInclusive` conversion from legacy panics on exhausted legacy ranges because the new struct has no exhausted state; callers must avoid converting consumed inclusive iterators.
- NaN/incomparable endpoint behavior is deliberate; changing emptiness or containment would affect floating-point range semantics.
- The special reference `RangeBounds` impls avoid unsized endpoints; generic users may need tuple bounds for unsized data.
- Lang item and stability annotations are compiler-facing contracts; mistakes can affect range syntax migration and library stabilization.
- `RangeToInclusive` cannot be converted from `RangeTo` because underflow would be possible for endpoints such as `..0`; adding such conversions would need type-specific checked logic.

## Test/build signals

- Rustdoc examples cover conversion from syntax-created legacy ranges, iteration, containment, emptiness, slicing, and compile-fail for non-iterable `RangeToInclusive`.
- Library tests should validate `RangeBounds` start/end bound outputs, `IntoBounds`, `OneSidedRange`, and legacy round trips.
- Floating-point tests should assert NaN containment/emptiness behavior.
- Stability and lang-item attributes are key build signals for compiler integration and future-edition work.
