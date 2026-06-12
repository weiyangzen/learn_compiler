# Research: sources/rust/src/tools/miri/src/alloc/alloc_bytes.rs

## Purpose

This module implements `MiriAllocBytes`, Miri's allocation-byte storage type with explicit layout and allocator selection. It bridges rustc's `AllocBytes` trait with either the global allocator or Miri's isolated native-lib allocator.

## Important APIs/Data Structures

- `MiriAllocParams` selects `Global` or `Isolated(Rc<RefCell<IsolatedAlloc>>)`.
- `MiriAllocBytes` stores `Layout`, raw `*mut u8`, and allocation parameters.
- `Clone` allocates a fresh byte buffer and copies bytes.
- `Drop` deallocates with the original allocation mechanism.
- `Deref`/`DerefMut` expose the allocation contents as `[u8]`.
- `AllocBytes for MiriAllocBytes` provides `from_bytes`, `zeroed`, `as_ptr`, and `as_mut_ptr`.

## Control Flow

All allocation routes go through `alloc_with`, which validates size/alignment, creates a zero-size allocation as a one-byte physical allocation to preserve unique addresses, calls a supplied allocation function, and returns an error on null. `from_bytes` allocates then copies source bytes. `zeroed` allocates zeroed memory and returns `Option<Self>`. `Drop` reconstructs the physical layout and deallocates using either `std::alloc::dealloc` or `IsolatedAlloc::dealloc`.

## Dependencies

The module depends on `rustc_middle::mir::interpret::AllocBytes`, `rustc_abi::{Align, Size}`, `std::alloc`, and `crate::alloc::isolated_alloc::IsolatedAlloc`.

## Integration Points

`alloc/mod.rs` re-exports this type. `alloc_addresses/mod.rs` uses it for native-lib global preallocation, dummy function/vtable allocations, and normal global allocation bytes. It is the storage representation for interpreter allocation contents.

## Risks

Raw pointer and layout invariants are critical: the deallocation layout must match the physical allocation layout, including the special zero-size case. Cloning through `Cow` assumes deref exposes exactly logical bytes. Isolated allocations must use the same `IsolatedAlloc` instance for deallocation.

## Test/Build Signals

Signals come from Miri build/check and runtime allocation tests. Native-lib mode especially exercises the isolated allocation path. Any allocator bug will likely appear as crashes, leaks, invalid frees, or FFI memory visibility failures.
