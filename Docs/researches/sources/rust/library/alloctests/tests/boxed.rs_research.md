# Research: sources/rust/library/alloctests/tests/boxed.rs

## Purpose
Tests `Box` behavior for zero-sized allocation, clone and clone_from semantics, pointer stability, deref assignment, panic cleanup, custom allocator use, and pin unsizing.

## Important APIs/Data Structures
Important items include `MaybeUninit`, `Box`, local `Dummy`, `ConstAllocator`, allocator traits `Allocator`, `AllocError`, `Layout`, `NonNull`, `Cell`, and nested `pin_coerce_unsized` tests. Several tests use unsafe allocation contracts.

## Control Flow
Tests construct boxes in specialized states, clone or clone_from values while checking pointer and value behavior, mutate through deref, trigger panics to ensure drops occur, and exercise custom allocator paths. Pin tests compile and run coercions for boxed pinned values.

## Dependencies
Imports `core::alloc`, `core::cell::Cell`, `core::mem::MaybeUninit`, and `core::ptr::NonNull`. It relies on root crate features for allocator API, thin/unsized behavior, and unwinding where applicable.

## Integration Points
Covers the owned heap pointer primitive that many alloc collections build on. Custom allocator tests integrate with allocator API guarantees rather than only the global allocator.

## Risks
Unsafe custom allocator code must uphold layout and pointer validity. Panic cleanup tests require unwinding. Pointer-stability assumptions are intentionally narrow and should not be generalized to all `clone_from` cases.

## Test/Build Signals
Assertions verify values, pointer identity where promised, and drop counts after panic. Build success also signals allocator API and pin coercion compatibility.
