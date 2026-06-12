# Research: sources/rust/library/alloc/src/raw_vec/tests.rs

## Purpose

This file contains focused unit tests for `raw_vec/mod.rs`. It validates allocator integration, reservation growth behavior, zero-sized type handling, overflow behavior, and layout niche optimization for `RawVec`.

## Important APIs/Data Structures

- `allocator_param` defines a local `BoundedAlloc` allocator backed by `Cell<usize>` fuel.
- `reserve_does_not_overallocate` exercises `RawVec::<u32>::reserve`.
- `ZST` is a zero-sized test type.
- `zst_sanity<T>` centralizes the expected invariants for `RawVec<T>` when `T` is zero-sized.
- `zst`, `zst_reserve_panic`, and `zst_reserve_exact_panic` check ZST behavior across infallible and fallible growth paths.
- `niches` checks `Option<RawVec<u8>>` layout size.

## Control Flow

`allocator_param` creates a `BoundedAlloc` with finite fuel, constructs a `RawVec<u8, _>` with capacity 50, checks that allocation consumed 50 units, reserves more space, and checks that allocator calls consumed additional fuel.

`reserve_does_not_overallocate` runs three scenarios: first allocation should match requested capacity, large additional reserve should allocate exactly the required capacity, and small additional reserve should grow at least by an amortized factor.

The ZST tests build `RawVec<ZST>` through multiple constructors, then call reserve, reserve_exact, try_reserve, try_reserve_exact, and inner growth functions. They assert that sane ZST buffers keep `capacity() == usize::MAX`, use the dangling pointer, and report no current memory.

The panic tests isolate the infallible reserve and reserve_exact overflow paths for ZSTs.

`niches` compares sizes of `RawVec<u8>` and nested `Option` wrappers to ensure the `Cap`/pointer representation preserves niche layout.

## Dependencies

- Imports `std::cell::Cell` for the bounded allocator.
- Imports all items from the parent module with `use super::*`, intentionally testing private internals as part of the module.
- Uses `crate::alloc::AllocError`, `Allocator`, `Global`, `Layout`, `NonNull`, and `TryReserveErrorKind::CapacityOverflow`.

## Integration Points

- These tests are included by `raw_vec/mod.rs` under `#[cfg(test)]`.
- The file comment in `raw_vec/mod.rs` notes that the module is also included in the `alloctests` crate using `#[path]`, so these tests can validate behavior in a context where normal crate-private access is preserved.
- The allocator test checks that `RawVec` honors the allocator parameter rather than accidentally routing through `Global`.

## Risks

- Tests depend on current growth policy details. They deliberately allow some flexibility in amortized growth but still assert exact capacity in cases that should behave like `reserve_exact`.
- ZST tests reach into private `RawVecInner` methods. Internal refactors can require test updates even when public collection behavior is unchanged.
- The custom allocator only implements `allocate` and `deallocate`, so tests avoid shrink/grow-specific allocator behavior beyond what `Global` supplies through default trait methods.
- Niche layout assertions are representation-sensitive and can fail after legitimate representation changes.

## Test/Build Signals

- Passing tests confirm that `RawVec` uses custom allocators, respects reserve sizing rules, treats ZSTs as allocation-free infinite-capacity buffers, reports fallible overflow correctly, panics through infallible overflow paths, and preserves option niche size.
- `#[should_panic(expected = "capacity overflow")]` ties panic text to `capacity_overflow`.
- Successful compilation also signals that parent-private internals remain accessible under the test inclusion model.
