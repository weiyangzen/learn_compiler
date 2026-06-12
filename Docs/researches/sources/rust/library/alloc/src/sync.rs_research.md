# Research: sources/rust/library/alloc/src/sync.rs

## Purpose

`sync.rs` implements the `alloc::sync` shared-ownership primitives: `Arc<T, A>`, `Weak<T, A>`, and the unstable `UniqueArc<T, A>`. The file owns the allocation layout for atomically reference-counted values, the strong/weak reference-count protocols, raw-pointer conversion APIs, clone-on-write mutation support, slice/string conversions, and allocator-aware variants.

## Important APIs/Data Structures

- `Arc<T, A>` stores a non-null pointer to `ArcInner<T>`, a marker, and allocator `A`. It is `Send`/`Sync` only when `T: Send + Sync` and the allocator has the matching thread-safety bound.
- `Weak<T, A>` stores the same inner pointer plus allocator, but may hold a dangling sentinel from `Weak::new` instead of a real allocation.
- `ArcInner<T>` is `repr(C, align(2))` and contains `strong: Atomic<usize>`, `weak: Atomic<usize>`, and `data: T`. The weak count includes the implicit weak reference held collectively by strong references.
- `MAX_REFCOUNT` and `INTERNAL_OVERFLOW_ERROR` guard against counter overflow from forgotten references.
- The `acquire!` macro emits an acquire fence normally, or an acquire load under ThreadSanitizer.
- Main `Arc` APIs include `new`, `try_new`, allocator-aware `*_in` forms, `new_uninit`, `new_zeroed`, `new_cyclic`, raw APIs (`into_raw`, `from_raw`, `increment_strong_count`, `decrement_strong_count`), `downgrade`, `strong_count`, `weak_count`, `try_unwrap`, `into_inner`, `make_mut`, `get_mut`, `get_mut_unchecked`, and `is_unique`.
- Slice and dynamically sized support is handled through `allocate_for_layout`, `allocate_for_slice`, `from_iter_exact`, `ArcFromSlice`, `ToArcSlice`, and conversions from arrays, slices, strings, boxes, vectors, and `Cow`.
- `UniqueArc<T, A>` is an unstable uniquely owned `Arc` allocation with mutable access and pre-conversion weak references.

## Control Flow

New `Arc` allocations initialize both counters to one: one strong reference and one implicit weak reference. `Arc::clone` increments `strong` with relaxed ordering and aborts if the count exceeds the global maximum. `Drop for Arc` decrements `strong` with release ordering; the last strong reference performs acquire synchronization, drops `data` in `drop_slow`, and then drops the implicit weak reference so `Weak::drop` can eventually deallocate the allocation.

`Arc::downgrade` loops on the weak counter, spinning if `is_unique` has temporarily locked it with `usize::MAX`, and otherwise increments it with acquire ordering. `Weak::upgrade` uses a compare-update loop that refuses to increment from zero and uses acquire ordering on success so it observes initialization from `new_cyclic`.

Raw-pointer APIs convert between payload pointers and `ArcInner` by computing the data offset from the value layout. `into_raw`/`into_raw_with_allocator` suppress normal drop with `ManuallyDrop`; `from_raw`/`from_raw_in` recover ownership and must be paired exactly once with compatible allocation and type layout.

Mutation APIs first prove or create uniqueness. `get_mut` delegates to `is_unique`, which locks the weak count, checks the strong count, and releases the lock. `make_mut` either clones data when multiple strong references exist, moves data into a fresh allocation when only weak references remain, or restores the sole strong count when fully unique.

`UniqueArc` starts with strong count zero and weak count one, permits mutable dereference, allows weak downgrades that cannot upgrade yet, and publishes the allocation as a normal `Arc` by storing strong count one with release ordering.

## Dependencies

- Core atomics, pointer, allocation-layout, pinning, unsizing, formatting, ordering, hashing, and panic-safety traits.
- `crate::alloc::{Allocator, Global, Layout, AllocError, handle_alloc_error}` for allocation and allocator-aware APIs.
- `crate::boxed::Box`, `crate::vec::Vec`, `crate::string::String`, and `crate::borrow::{Cow, ToOwned}` for conversion paths.
- `crate::rc::is_dangling` and marker/equality helpers shared with non-atomic reference counting.
- Conditional compilation gates many allocating APIs behind `not(no_global_oom_handling)` and custom allocator APIs behind `allocator_api`.

## Integration Points

- Provides the public `alloc::sync` backing for `std::sync::Arc`, `Weak`, `Wake` integration, and collection/string conversion traits.
- Raw count manipulation is used by waker vtables and FFI-style ownership handoff patterns.
- `Arc<[T]>`, `Arc<str>`, `Arc<CStr>`, and `Arc<dyn Any + Send + Sync>` conversions integrate with dynamically sized type metadata.
- `Arc<T, A>` implements `Allocator` when `T` itself is an allocator, allowing shared allocator handles.
- `UniqueArc` integrates with `Weak` and normal `Arc` by sharing the same `ArcInner` layout and counter protocol.

## Risks

- Counter ordering is subtle. Dropping or upgrading with weaker synchronization could expose uninitialized data or run destructors before prior writes are visible.
- Raw APIs are memory-unsafe when called with the wrong allocator, wrong type layout, a pointer not returned by `into_raw`, or more than one ownership recovery.
- `usize::MAX` is both the weak-count lock sentinel and an overflow-adjacent value; all weak count increments must respect the lock and `MAX_REFCOUNT`.
- Clone-on-write paths copy potentially unsized values as bytes and rely on panic guards; mistakes can double-drop, leak, or leave weak pointers associated with moved-out data.
- Static empty slice/string backing must never be deallocated; debug assertions defend against over-decrementing raw counts.

## Test/Build Signals

- The file contains many doctest examples covering construction, raw pointer round trips, mutation, weak upgrade behavior, defaults, conversions, and `UniqueArc`.
- Debug assertions check `new_cyclic` strong initialization, allocation layout reconstruction, static slice deallocation, trusted-length size hints, and dangling-pointer assumptions.
- Overflow paths abort or panic (`Arc::clone`, `Weak::clone`, `Weak::upgrade`, `downgrade`, `UniqueArc::downgrade`); allocation failure paths call `handle_alloc_error`.
- The local snapshot should be compiled before relying on it: the listed file is large and unsafe-heavy, and the report should be validated with Rust library tests, doctests, Miri/provenance checks, and ThreadSanitizer-sensitive atomic paths where available.
