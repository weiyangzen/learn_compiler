# Research: sources/rust/library/core/src/range/iter.rs

## Purpose

This file implements by-value iterators for the new `core::range` replacement types: `RangeIter`, `RangeInclusiveIter`, and `RangeFromIter`. It delegates finite range iteration to legacy `core::ops` range iterators while adding wrappers, remainder APIs, trait impls, exact-size/trusted-length markers, and a custom overflow-aware implementation for open-ended ranges.

## Important APIs/data structures

- `pub struct RangeIter<A>(legacy::Range<A>)` wraps a legacy half-open range iterator state.
- `pub struct RangeInclusiveIter<A>(legacy::RangeInclusive<A>)` wraps a legacy inclusive range iterator state.
- `pub struct RangeFromIter<A> { start: A, exhausted: bool }` stores the current start for an unbounded range and tracks whether the maximum value has been yielded under overflow checks.
- `remainder` methods expose the unconsumed range: `RangeIter::remainder` returns a `Range<A>`, `RangeInclusiveIter::remainder` returns `Option<RangeInclusive<A>>`, and `RangeFromIter::remainder` returns a `RangeFrom<A>`.
- Iterator impls for finite wrappers forward `next`, `size_hint`, `count`, `nth`, `last`, `min`, `max`, `advance_by`, and double-ended operations to legacy iterators, and report `is_sorted() == true`.
- `RangeFromIter` implements `Iterator` directly with `next`, `size_hint`, and `nth`, handling overflow according to `intrinsics::overflow_checks()`.
- Macro-generated impls provide `TrustedRandomAccess` for selected integer `RangeIter` types and `ExactSizeIterator` for selected finite range iterator types.
- `TrustedLen` and `FusedIterator` impls are provided under the relevant trait bounds, and `IntoIterator` is implemented for `Range`, `RangeInclusive`, and `RangeFrom`.

## Control flow

`RangeIter` and `RangeInclusiveIter` are mostly forwarding adapters. `IntoIterator` converts the new range into its legacy counterpart and stores it in the wrapper. Their `remainder` methods read the current legacy fields and rebuild the new range, with inclusive remainder returning `None` if the legacy inclusive iterator is empty/exhausted.

Trusted random access for `RangeIter` uses `Step::forward_unchecked(self.0.start.clone(), idx)` after relying on the `TrustedRandomAccessNoCoerce` contract for bounds and on macro-selected `Copy` integer types for repeated reads.

`RangeFromIter::next` has the main local state machine. If `exhausted` is set, it first advances once using `Step::forward` and clears the flag, supporting cases where an iterator exhausted under overflow checks crosses into code compiled without them. With overflow checks enabled, it calls `Step::forward_checked(start, 1)`; failure means the current maximum is yielded and `exhausted` is set. Without overflow checks, it advances with wrapping/unchecked `Step::forward`. `nth` performs the same logic for jumps by `n` and then advances one more step if possible.

Exact-size impls are intentionally limited: half-open ranges include integer types no wider than `usize`; inclusive ranges include only types strictly narrower than `usize` in this file (`u8`, `i8`) because inclusive full-domain length can exceed `usize::MAX`.

## Dependencies

- Uses `crate::iter::{Step, TrustedStep, FusedIterator, TrustedLen, TrustedRandomAccess, TrustedRandomAccessNoCoerce}` for iteration semantics and unsafe iterator marker traits.
- Uses `crate::range::{Range, RangeFrom, RangeInclusive, legacy}` for new public types and legacy backing iterators.
- Uses `crate::num::NonZero` for `advance_by`/`advance_back_by` residual errors.
- Uses `crate::{intrinsics, mem}` for overflow-check detection and state replacement.
- Conditional compilation on `target_pointer_width` selects which integer ranges can safely implement trusted random access.

## Integration points

- Completes the `core::range` API by making new range types usable in `for` loops and iterator chains.
- Keeps finite iteration behavior aligned with existing legacy `core::ops` ranges by delegating to them, reducing divergence during the migration period.
- Provides optimizer-facing unsafe iterator traits for selected primitive ranges, affecting collection specialization and unchecked iteration paths.
- `RangeFromIter` implements the documented overflow behavior for new `RangeFrom`: primitive integer overflow may panic or wrap depending on overflow-check settings, but checked builds yield the maximum value before panicking on a subsequent advance.
- Remainder APIs are feature-gated and allow consumers to recover unconsumed range state.

## Risks

- Unsafe `TrustedRandomAccess`, `TrustedRandomAccessNoCoerce`, and `TrustedLen` impls require exact `size_hint` and side-effect assumptions; adding types to macros incorrectly could cause optimizer unsoundness.
- `RangeFromIter` overflow behavior is subtle across crates compiled with different overflow-check settings; the `exhausted` flag logic exists specifically for that cross-crate case.
- Inclusive exact-size support must remain narrower than `usize` to avoid lengths larger than `usize::MAX`.
- Delegating finite iterators to legacy internals means field/invariant changes in legacy ranges can affect new range iterators.
- `RangeInclusiveIter::remainder` assumes legacy `is_empty()` accurately captures exhausted or empty state.

## Test/build signals

- Iterator conformance tests should cover `next`, `next_back`, `nth`, `nth_back`, `advance_by`, `advance_back_by`, `count`, `last`, `min`, `max`, `is_sorted`, and `FusedIterator` behavior.
- Remainder feature tests should verify initial, partially consumed, and exhausted states for all three iterator types.
- Overflow-profile tests are important for `RangeFromIter`, including maximum primitive values in debug and release-like configurations.
- Exact-size and trusted-random-access macro coverage should be checked per target pointer width.
- Unsafe iterator marker impls are build-sensitive because they affect specialization and optimizer assumptions beyond this file.
