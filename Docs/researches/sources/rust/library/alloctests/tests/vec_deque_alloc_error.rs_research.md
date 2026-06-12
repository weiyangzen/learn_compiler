# Research: sources/rust/library/alloctests/tests/vec_deque_alloc_error.rs

## Purpose

This file targets a narrow allocation-error regression for `VecDeque::shrink_to_fit`. It verifies that an allocation failure during shrink leaves a wrapped deque logically consistent and still usable after unwinding.

## Important APIs/Data Structures

The test uses nightly allocator APIs: `Allocator`, `AllocError`, `Layout`, `System`, `NonNull`, and `VecDeque::with_capacity_in`. A local `BadAlloc` forwards allocation and deallocation to `System`, but its `shrink` implementation always returns `Err(AllocError)`. `set_alloc_error_hook` turns the allocation error path into a panic that `catch_unwind` can observe.

## Control Flow

`test_shrink_to_unwind` installs an allocation-error hook, constructs a `VecDeque` with capacity 15 using `BadAlloc`, pushes one value at the back and one at the front to create a nontrivial deque state, then calls `shrink_to_fit` inside `catch_unwind`. After confirming an unwind occurred, it asserts that the deque still equals `[2, 1]`.

## Dependencies

The file depends on `#![feature(alloc_error_hook, allocator_api)]`, `std::alloc`, `std::collections::VecDeque`, `std::panic::{catch_unwind, AssertUnwindSafe}`, and `std::ptr::NonNull`. It relies on `System.allocate_zeroed` so every slot in the backing buffer is initialized, reducing the chance that a failing regression turns into immediate undefined behavior while the consistency assertion is running.

## Integration Points

This is part of `alloctests` and specifically protects the interaction between `VecDeque`, `RawVec::shrink_to_fit`, allocator failure handling, and panic unwinding. It complements the broad `vec_deque.rs` suite by forcing a custom allocator path that normal tests do not hit.

## Risks

The regression risk is that `VecDeque` mutates its internal layout before shrink success is known, leaving head, length, or buffer metadata inconsistent. Because allocation errors normally abort in many configurations, this test only works when unwinding support is available. The custom allocator must remain minimal and sound; if it deallocated with the wrong layout or returned uninitialized memory, failures could become allocator UB rather than a clean test failure.

## Test/Build Signals

The test is ignored when `panic = "unwind"` is not available. A passing run requires the shrink call to unwind and the post-unwind equality check to succeed. Build success also signals that unstable allocator APIs and the alloc-error hook remain available to this test configuration.
