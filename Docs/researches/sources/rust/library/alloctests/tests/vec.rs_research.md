# Research: sources/rust/library/alloctests/tests/vec.rs

## Purpose

This file is a large regression and conformance suite for `Vec`, `Vec` iterators, vector-backed slices, fallible allocation, custom allocators, zero-sized types, in-place collection specialization, draining/splicing/extraction, deduplication, and newer vector helpers such as `pop_if` and `PeekMut`.

## Important APIs/data structures

- `DropCounter<'a>` increments a referenced counter on drop and is used to verify allocator drop paths.
- `struct_with_counted_drop!` from `crate::testing::macros` creates panic/drop-count helper types for leak and panic-safety tests.
- Core `Vec` APIs under test include construction, indexing, push, reserve, reserve_exact, extend, extend_from_slice, extend_from_within, clone, clone_from, retain, dedup variants, truncate, swap_remove, remove, drain, splice, append, split_off, into_boxed_slice, into_iter, from_iter, collect, extract_if, try_with_capacity, try_reserve, try_reserve_exact, from arrays, pop_if, and allocator-specific constructors.
- Iterator types and APIs include `Drain`, `IntoIter`, `PeekMut`, `as_slice`, `as_mut_slice`, `advance_by`, `next_chunk`, `nth_back`, clone, debug formatting, and leak/drop behavior.
- Custom allocator tests implement `Allocator` over `System` and custom ZST allocation tracking.

## Control flow

The suite starts with basic layout, double-drop, reserve, indexing, formatting, push, and extend checks. It then exercises retaining, deduplication, partitioning, comparison, truncation, bounds panics, moving items, draining, splicing, appending, splitting, and boxed-slice conversion. The middle section focuses on iterator behavior, allocator drop ordering, zero-sized values, collection specialization via `InPlaceIterable`, panic safety during iteration or drop, covariance, and over-aligned allocation. Later sections cover `extract_if`, fallible capacity growth, pointer stability through operations, raw fat-pointer null handling in `vec!`, growth strategy, partial equality with arrays/slices, cycle regressions, zero-sized capacity, dedup and extend-from-within regressions, flattened overflow, zero-sized custom allocator behavior, array reference conversions, `pop_if`, `PeekMut`, max-index panics, null pointer round trips, collection iterator `nth_back` regressions, and const heap/ZST construction.

## Dependencies

The file imports allocator traits and layouts, `NonZero`, `NonNull`, `System`, `Cow`, `Cell`, `TryReserveErrorKind`, `Debug`, `InPlaceIterable`, `swap`, `RangeBounds` variants, panic helpers, `Rc`, atomics, `Drain`, `IntoIter`, `PeekMut`, `assert_matches`, and `hint`. It depends on `crate::testing::macros::struct_with_counted_drop` through `testing/mod.rs`. Near the end it also uses `BTreeMap`, `BinaryHeap`, `HashMap`, `LinkedList`, and `VecDeque` for ZST iterator regressions.

## Integration points

This test file is one of the main integration consumers of allocation APIs in the `alloctests` crate. It checks `Vec` with the global allocator, allocator-parameterized vectors, boxed slices, iterators, slice APIs, `Cow`, collection conversions, and custom allocator behavior. It also validates internal optimization contracts exposed through `InPlaceIterable` and guards regression behavior tied to prior issues around `Peekable`, `Flatten`, fat pointers, high-aligned ZSTs, and raw vector growth.

## Risks

Many tests intentionally trigger panics and rely on unwind cleanup, so they are ignored when unwinding support is unavailable. Fallible allocation tests depend on platform-specific capacity and OOM classification and are ignored under Miri. Unsafe blocks create vectors from raw parts, transmute fat pointers, read through raw pointers, and inspect maybe-uninitialized values, so test correctness depends on carefully maintained invariants. Some tests assert exact debug strings or growth ranges that can change with intentional library implementation updates.

## Test/build signals

The file is composed of `#[test]` functions, with `#[should_panic]` on expected bounds and overflow failures. `#[cfg_attr(not(panic = "unwind"), ignore)]` guards panic-cleanup checks, and `#[cfg_attr(miri, ignore)]` guards OOM-signaling checks. Passing the suite indicates that `Vec` operations preserve length, capacity, allocator, drop, pointer, iterator, and panic-safety contracts across ordinary, over-aligned, and zero-sized element cases.
