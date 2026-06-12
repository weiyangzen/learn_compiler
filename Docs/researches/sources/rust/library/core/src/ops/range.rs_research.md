# Research: sources/rust/library/core/src/ops/range.rs

## Purpose

`range.rs` defines Rust's built-in range value types and bound traits. These types are produced by range syntax, used by slicing and collection APIs, and in some cases implement iteration elsewhere through `Step`-based machinery.

## Important APIs/Data Structures

- Range structs: `RangeFull`, `Range<Idx>`, `RangeFrom<Idx>`, `RangeTo<Idx>`, `RangeInclusive<Idx>`, and `RangeToInclusive<Idx>`.
- `RangeInclusive` stores private `start`, `end`, and `exhausted` fields, with `new`, `start`, `end`, `into_inner`, and crate-private `into_slice_range` for `usize`.
- `Bound<T>` enum with `Included(T)`, `Excluded(T)`, and `Unbounded`.
- `Bound` helpers: `as_ref`, `as_mut`, `map`, `copied`, and `cloned`.
- `RangeBounds<T>` with `start_bound`, `end_bound`, `contains`, and unstable `is_empty`.
- `IntoBounds<T>` with `into_bounds` and `intersect`.
- `OneSidedRangeBound` and `OneSidedRange<T>` for `a..`, `..b`, and `..=c`.

## Control Flow

Range structs provide formatting, equality/hash derivations, containment checks, and emptiness checks. Most `contains` methods delegate to the `RangeBounds` implementation, which compares the item against start and end `Bound`s. `RangeInclusive` treats `exhausted` specially: after iterator exhaustion, its end bound is reported as `Excluded(end)` so the range appears empty while retaining unspecified internal endpoint values.

`IntoBounds::intersect` consumes two ranges, converts each to `(Bound<T>, Bound<T>)`, and computes the maximum lower bound and minimum upper bound. Mixed inclusive/exclusive bounds are resolved by comparing values and choosing the stricter bound when endpoints coincide. The file also implements `RangeBounds` and `IntoBounds` for built-in range types and bound tuples, including reference-bound variants.

## Dependencies

The file depends on `crate::fmt`, `crate::hash::Hash`, and `crate::marker::Destruct`. Semantically it depends on compiler range syntax lang items, `PartialOrd`/`Ord` comparisons, const trait support, and collection/slice APIs that consume `RangeBounds`.

## Integration Points

`ops::mod.rs` reexports the range types and traits. Slice indexing uses range values as `SliceIndex` inputs. Collections such as maps consume `RangeBounds` for range queries. Iterator implementations for ranges live outside this file but depend on these data structures. One-sided ranges support split-style APIs that need to know which side is bounded.

## Risks

Floating-point and other partial-order types make emptiness and containment sensitive to incomparable values. `RangeInclusive`'s exhausted state is a compatibility hazard because endpoint access after exhaustion is explicitly unspecified but still observable. `into_slice_range` must handle inclusive end conversion carefully; the caller is responsible for `usize::MAX`. The tuple and reference `RangeBounds` impls must avoid unsized-type pitfalls called out in the file comments.

## Test/Build Signals

Signals include tests for all range syntaxes, debug formatting, containment and emptiness for normal and incomparable values, `RangeInclusive` exhaustion behavior, `Bound` mapping/reference helpers, `IntoBounds::intersect` edge cases with mixed bound kinds, and collection/slice range query behavior. Feature-gate tests should cover `range_into_bounds`, `range_bounds_is_empty`, `one_sided_range`, and unstable `bound_*` helpers.
