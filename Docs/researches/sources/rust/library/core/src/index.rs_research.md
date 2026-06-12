# Research: sources/rust/library/core/src/index.rs

## Purpose

`index.rs` defines unstable helper index wrappers for slices: `Clamp`, which clamps out-of-range indexes/ranges into valid slice bounds, and `Last`, which indexes the final element.

## Important APIs and Data Structures

- `Clamp<Idx>(Idx)` wraps scalar and range indexes.
- `Last` indexes the last element.
- Unsafe `SliceIndex<[T]>` impls cover `Clamp<usize>`, `Clamp<Range>`, `Clamp<RangeInclusive>`, `Clamp<RangeFrom>`, `Clamp<RangeTo>`, `Clamp<RangeToInclusive>`, `Clamp<RangeFull>`, and `Last`.

## Control Flow

Each `Clamp` impl computes clamped `start` and/or `end` using `cmp::min` and delegates to the corresponding built-in range `SliceIndex` implementation. `Last` delegates safe access to `last`/`last_mut` and unchecked/indexing access to `len() - 1`.

## Dependencies

The file depends on `crate::slice::SliceIndex`, `crate::intrinsics::slice_get_unchecked`, `crate::{cmp, ops, range}`, and both legacy `range` and `ops` range types.

## Integration Points

These wrappers integrate with slice indexing syntax and `SliceIndex` methods when the unstable `sliceindex_wrappers` feature is enabled. They provide reusable clamped indexing semantics to callers without changing the base slice API.

## Risks

Several implementations compute `slice.len() - 1`; safe calls on empty slices can underflow before returning `None` for inclusive scalar-like cases. The unchecked methods rely on callers ensuring non-empty slices where documented. Clamped ranges can still produce empty slices when clamped start exceeds clamped end.

## Test and Build Signals

Signals include feature-gated slice indexing tests for empty and non-empty slices, inclusive/exclusive range edge cases, `get` versus indexing panic behavior, and Miri checks for unsafe `get_unchecked` preconditions.
