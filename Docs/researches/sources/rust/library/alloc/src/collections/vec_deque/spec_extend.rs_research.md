# Research: sources/rust/library/alloc/src/collections/vec_deque/spec_extend.rs

## Purpose

This file contains specialization traits used by `VecDeque::extend` and the unstable front-extension APIs. It provides optimized append/prepend paths for generic iterators, `TrustedLen` iterators, `Vec` iterators, slice iterators, copied slice iterators, reversed iterators, and `VecDeque::Drain`.

## Important APIs/Data Structures

- `SpecExtend<T, I>` has `spec_extend(&mut self, iter: I)` and backs `Extend<T>` plus `Extend<&T>` in `mod.rs`.
- `SpecExtendFront<T, I>` has `spec_extend_front(&mut self, iter: I)` and backs unstable `VecDeque::extend_front`.
- Generic `Iterator<Item = T>` implementations reserve in batches and write with `push_unchecked`/`push_front_unchecked`.
- `TrustedLen` append implementation reserves the exact upper bound and writes through `write_iter_wrapping`.
- Non-test specializations for `vec::IntoIter` copy the remaining iterator slice directly and then call `forget_remaining_elements_and_dealloc`.
- Slice and copied-slice specializations use `copy_slice`, `copy_slice_reversed`, `prepend`, and `prepend_reversed`.
- Drain specializations prepend drained elements from one `VecDeque` into another and then mark the drain as consumed.

## Control Flow

Generic append/front-append loops pull the first element, reserve at least the iterator lower bound plus one, push that element, then keep pushing until capacity is exhausted or the iterator ends. This reduces repeated reservation while preserving iterator order semantics.

The `TrustedLen` append path reads the exact size hint, eagerly reserves it, writes the iterator into the circular buffer starting at the current tail, and debug-checks that the number of written elements equals the trusted length. A `None` upper bound panics with capacity overflow because `TrustedLen` defines that case as exceeding `usize::MAX`.

Front-extension specializations must preserve the semantics of repeated `push_front`, meaning incoming order is reversed unless the caller already passed a reversed iterator. Helpers `prepend` and `prepend_reversed` adjust `head`, copy into the newly opened front range, and update `len`.

## Dependencies

The file depends on `core::iter::{Copied, Rev, TrustedLen}`, `core::slice`, local `VecDeque` and `Drain`, the `Allocator` trait, and, outside tests, `crate::vec`. It calls private `VecDeque` helpers from `mod.rs`, including reservation, wrapped index calculation, unchecked push, bulk copy, and wrapping iterator writes.

## Integration Points

`mod.rs` invokes `SpecExtend` from `Extend<T>` and `Extend<&T>`, and invokes `SpecExtendFront` from unstable `extend_front` and `prepend`. The specializations interact with `Vec` internals by stealing/deallocating `vec::IntoIter` buffers after copying live elements. Drain-based front extension integrates with `drain.rs` state by consuming `remaining` and advancing `idx`.

## Risks

The unsafe optimized paths must ensure capacity is reserved before copying and that ownership is transferred exactly once. `vec::IntoIter` and `Drain` paths are particularly sensitive: after raw copying non-`Copy` elements, the source iterator must forget those elements or it will double-drop them. Front-extension ordering is easy to reverse incorrectly. `TrustedLen` correctness relies on the iterator contract; if the hint lies, debug assertions catch it but release behavior depends on unsafe iterator assumptions.

## Test/Build Signals

`tests.rs` includes `test_extend_basic` and `test_extend_trusted_len`, which exercise generic and `TrustedLen` extension across growth, wrapping, draining, clearing, and restart scenarios. Front-extension specializations are unstable and require `deque_extend_front` coverage in feature-enabled builds. Non-test `vec::IntoIter` specializations are cfg-disabled under `test`, so normal library builds are needed to compile those exact impls.
