# Research: sources/rust/library/core/src/alloc/mod.rs

## Purpose
This module is the public entry point for `core::alloc`. It re-exports layout/global allocator primitives and defines the unstable `Allocator` trait.

## Important APIs/Data Structures
Re-exports include `GlobalAlloc`, `Layout`, deprecated `LayoutErr`, and `LayoutError`. `AllocError` models allocation failure. `pub const unsafe trait Allocator` defines `allocate`, `allocate_zeroed`, `deallocate`, `grow`, `grow_zeroed`, `shrink`, and `by_ref`. Implementations for `&A` and `&mut A` forward calls to the underlying allocator.

## Control Flow
Default `allocate_zeroed` calls `allocate` and zeroes the returned slice. Default `grow`, `grow_zeroed`, and `shrink` allocate a new block, copy the preserved byte range, deallocate the old block, and return the new slice pointer. Forwarding impls delegate each method through references.

## Dependencies
It depends on sibling `global` and `layout`, plus `Error`, `fmt`, `ptr`, and `NonNull`.

## Integration Points
This module bridges low-level `GlobalAlloc` and the newer allocator API used by collections and smart pointers. It is unstable under `allocator_api` and const allocator gates.

## Risks
The unsafe trait requires currently allocated memory, layout fitting, allocator clone stability, and valid pointer ranges. Default grow/shrink behavior changes ownership on success and must not be used with incorrect layouts.

## Test/Build Signals
No local tests are defined. Signals come from allocator API tests, collection tests, const-heap experiments, and documentation examples.
