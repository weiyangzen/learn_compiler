# Research: sources/rust/library/alloc/src/raw_vec/mod.rs

## Purpose

This file implements `RawVec`, the low-level heap buffer owner used to build allocation-backed collections such as `Vec` and `VecDeque`. It handles allocation, reallocation, shrinking, deallocation, zero-sized types, capacity overflow checks, allocator parameterization, and fallible reservation.

`RawVec` does not initialize, inspect, or drop elements. It only owns and sizes the backing memory; callers are responsible for element lifetimes.

## Important APIs/Data Structures

- `RawVec<T, A = Global>` is the typed facade with a `RawVecInner<A>` and `PhantomData<T>`.
- `RawVecInner<A = Global>` stores `ptr: Unique<u8>`, `cap: Cap`, and `alloc: A`.
- `Cap` is `core::num::niche_types::UsizeNoHighBit`, preserving niche optimizations while enforcing the invariant that non-ZST capacities are at most `isize::MAX`.
- `AllocInit` distinguishes uninitialized allocation from zeroed allocation when global OOM handling is enabled.
- Constructors include `new`, `new_in`, `with_capacity`, `with_capacity_in`, `with_capacity_zeroed`, `try_with_capacity_in`, `from_raw_parts_in`, and `from_nonnull_in`.
- Capacity and pointer accessors include `ptr`, `non_null`, `capacity`, and `allocator`.
- Growth APIs include `reserve`, `try_reserve`, `reserve_exact`, `try_reserve_exact`, and specialized `grow_one`.
- Shrink APIs include `shrink_to_fit` and `try_shrink_to_fit`.
- Conversion API `into_box(self, len)` reconstitutes the allocation as `Box<[MaybeUninit<T>], A>`.

## Control Flow

Construction goes through `RawVecInner::try_allocate_in`, which computes an array layout with `layout_array`, skips allocation for zero-sized or zero-capacity layouts, calls the chosen allocator, and stores the returned pointer and capacity.

Reservation first checks `needs_to_grow(len, additional, elem_layout)`. If there is enough room, it returns without touching the allocator. Otherwise `reserve` routes to `grow_amortized`, while `reserve_exact` routes to `grow_exact`.

`grow_amortized` rejects ZST over-capacity, checks `len + additional`, chooses the max of doubled capacity, required capacity, and `min_non_zero_cap`, then calls `finish_grow`. `grow_exact` uses exactly `len + additional`. `finish_grow` computes the new layout and either calls allocator `grow` for existing memory or `allocate` for a fresh buffer.

Shrinking checks that the requested capacity is not larger than current capacity. `shrink_unchecked` deallocates entirely for `cap == 0`, otherwise calls allocator `shrink` and updates pointer/capacity.

Drop calls `deallocate`, which only frees if `current_memory` reports a real allocation. ZST and zero-capacity buffers use dangling aligned pointers and are not deallocated.

## Dependencies

- Core dependencies: `Destruct`, `PhantomData`, `Alignment`, `ManuallyDrop`, `MaybeUninit`, `SizedTypeProperties`, `ptr`, `NonNull`, `Unique`, `cmp`, and `hint`.
- Alloc dependencies: `Allocator`, `Global`, `Layout`, `handle_alloc_error`, `Box`, `TryReserveError`, and `TryReserveErrorKind`.
- Test-only module `tests` is included from `raw_vec/tests.rs`.
- Depends on `T::LAYOUT`, `T::IS_ZST`, and `Layout::repeat_packed` to compute allocation requirements.

## Integration Points

- Collection implementations use `RawVec` as their capacity-owning storage primitive.
- `Vec`-like callers pass their current initialized length to reservation methods; `RawVec` trusts the caller not to rely on successful allocation when `len > capacity`.
- Allocator API integration is explicit: all allocation, grow, shrink, and deallocate operations go through the stored allocator.
- `into_box` bridges raw buffer ownership into boxed slice ownership for `MaybeUninit<T>`.

## Risks

- The safety of most inner methods depends on passing the same `elem_layout` used to create the allocation and on the layout size being a multiple of alignment.
- ZST handling is special: `capacity()` returns `usize::MAX`, pointer is dangling, and growth paths signal `CapacityOverflow` only when the caller's `len + additional` implies an overfull buffer.
- `Cap::new_unchecked` requires capacity to stay within the valid range; `layout_array` and allocator failure paths are critical guards.
- Pointer provenance is deliberately managed with `NonNull::without_provenance`, `Unique`, and raw pointer operations. Casual pointer rewrites risk violating strict provenance assumptions.
- `current_memory` skips checks using unchecked multiplication because it assumes the allocation was already valid. That assumption depends on all constructors and capacity updates being correct.
- The comments note an allocator assumption: returned `NonNull<[u8]>` length currently matches requested size. If allocator excess capacity semantics change, capacity tracking must change.

## Test/Build Signals

- `raw_vec/tests.rs` validates custom allocator routing, non-overallocating reserve behavior, zero-sized type invariants, ZST reserve overflow panics, fallible reserve errors, and niche optimization for nested `Option<RawVec<u8>>`.
- Codegen sensitivity is called out for `reserve`, `shrink`, and `grow_one`; some functions are intentionally cold, inline, or out-of-line.
- Build coverage must include cfg combinations with and without `no_global_oom_handling`, plus test builds where some constructors are excluded.
