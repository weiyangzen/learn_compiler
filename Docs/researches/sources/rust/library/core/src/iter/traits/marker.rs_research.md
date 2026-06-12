# Research: sources/rust/library/core/src/iter/traits/marker.rs

## Purpose

`marker.rs` defines iterator marker traits that communicate additional behavioral guarantees to generic code and optimizer-oriented specializations. These traits distinguish fused iteration, trusted length reporting, in-place collection eligibility, and trustworthy stepping for range-like types.

## Important APIs and Data Structures

- `unsafe trait TrustedFused` is an unstable hidden specialization trait equivalent in behavior to `FusedIterator`, with the extra requirement that implementations not be lifetime-dependent.
- `trait FusedIterator: Iterator` is the stable marker that promises repeated `next` calls return `None` after exhaustion.
- `unsafe trait TrustedLen: Iterator` marks iterators whose `size_hint` is exact or whose unbounded upper length is represented as `(usize::MAX, None)`.
- `unsafe trait InPlaceIterable` exposes `EXPAND_BY` and `MERGE_BY` constants as optional nonzero expansion and reduction factors for in-place iterator pipelines.
- `unsafe trait TrustedStep: Step + Copy` marks `Step` implementations that uphold all `Step` invariants.
- Blanket reference impls preserve `FusedIterator` and `TrustedLen` guarantees through `&mut I`.

## Control Flow

This file has no runtime traversal logic. Its control flow is type-level: implementors opt into marker traits, and downstream code selects optimized or unsafe paths based on those bounds. `InPlaceIterable` communicates pipeline layout effects through associated constants instead of methods.

## Dependencies

The marker traits depend on `crate::iter::Step` for `TrustedStep` and `crate::num::NonZero` for in-place expansion and merge constants. They also depend implicitly on `Iterator`, compiler specialization attributes, `#[lang = "fused_iterator"]`, and staged stability attributes.

## Integration Points

`FusedIterator`, `TrustedLen`, `TrustedFused`, `TrustedStep`, and `InPlaceIterable` are re-exported by `iter/traits/mod.rs`. `Iterator::fuse` can optimize for already-fused iterators; collection and comparison paths can specialize on `TrustedLen`; range iterators can rely on `TrustedStep`; allocation-backed collection can use `InPlaceIterable` metadata to collect in place.

## Risks

`TrustedLen`, `TrustedFused`, `InPlaceIterable`, and `TrustedStep` are unsafe or specialization-sensitive contracts. Incorrect implementations can create unsound assumptions in unsafe consumers, especially around exact lengths, exhaustion behavior, or in-place source consumption. `FusedIterator` is safe to implement but still exposes observable behavior: returning `Some` after exhaustion violates the documented contract and can invalidate optimizations.

## Test and Build Signals

Build signals include successful compilation with specialization and lang-item attributes. Behavioral signals include fused iterators staying exhausted, `TrustedLen` implementors producing exactly their reported length or diverging, range `Step` invariants matching trusted range lengths, and in-place collection tests validating `EXPAND_BY` and `MERGE_BY` through adapter pipelines.
