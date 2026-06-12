# Research: sources/rust/library/alloc/src/vec/spec_from_iter_nested.rs

## Purpose

`spec_from_iter_nested.rs` is the second specialization layer for `Vec::from_iter`. It manually prioritizes ordinary iterator collection versus `TrustedLen` collection after the outer `SpecFromIter` layer has handled vector `IntoIter`.

## Important APIs/Data Structures

- `SpecFromIterNested<T, I>` defines `from_iter(iter: I) -> Self`.
- The default iterator impl unrolls the first `next()` call, allocates based on the remaining lower size hint, writes the first element, then delegates the rest to `SpecExtend`.
- The `TrustedLen` impl allocates using the exact upper size hint and delegates to `spec_extend`.

## Control Flow

For ordinary iterators, an empty iterator returns `Vec::new()`. A nonempty iterator allocates at least one slot, writes the first element directly, sets length to one, and then extends. For `TrustedLen`, `size_hint().1` must be `Some(upper)`; missing an upper bound is treated as capacity overflow and panics.

## Dependencies

The module depends on `core::iter::TrustedLen`, `core::{cmp, ptr}`, `crate::raw_vec::RawVec`, and `super::{SpecExtend, Vec}`.

## Integration Points

It is called by `SpecFromIter` and feeds back into `SpecExtend`, so it is part of the central `collect::<Vec<_>>()` allocation and initialization path. It uses `RawVec::<T>::MIN_NON_ZERO_CAP` to avoid under-allocation for the first push-like write.

## Risks

The first-element unroll uses raw writes and `set_len`, so panic-safety depends on length being set only after initialization. The `TrustedLen` path trusts iterator contracts; an incorrect trusted iterator can lead to memory unsafety in downstream extension.

## Test/Build Signals

Signals include collecting empty and nonempty iterators, size-hint-sensitive allocation tests, `TrustedLen` iterators with exact lengths, and failure tests for capacity overflow. Miri/drop-count tests are useful for panic and initialization boundaries.
