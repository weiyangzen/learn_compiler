# Research: sources/rust/library/alloc/src/boxed/thin.rs

## Purpose

This file implements unstable `ThinBox<T: ?Sized>`, an owning heap pointer that remains pointer-sized even for dynamically sized pointees by storing pointee metadata inside the allocation immediately before the value. It supports sized values, unsized coercion construction, dereferencing, dropping, formatting, error forwarding, and fallible allocation.

## Important APIs/data structures

- `ThinBox<T: ?Sized>` stores a `WithOpaqueHeader` and `PhantomData<T>` to keep covariance without directly storing `<T as Pointee>::Metadata`.
- `ThinBox::new`, `ThinBox::try_new`, and `ThinBox::<Dyn>::new_unsize` allocate and write metadata plus value.
- `Deref` and `DerefMut` reconstruct fat pointers with `ptr::from_raw_parts` or `ptr::from_raw_parts_mut` using stored metadata.
- `Drop` calls `WithHeader::drop`, which drops the pointee and deallocates with a guard.
- `WithHeader<H>` is a transparent pointer to the value address, with the header located at `value_ptr - size_of::<H>()`.
- `WithOpaqueHeader` erases the header type to avoid metadata projection invariance.
- `WithHeader::alloc_layout` uses `Layout::new::<H>().extend(value_layout)` to compute allocation layout and value offset.
- `new_unsize_zst` handles unsizing zero-sized values with const allocation for metadata.

## Control flow

Construction computes metadata from the input value, computes a combined layout for header and value, allocates or uses a dangling pointer for all-ZST cases, then writes the header followed by the value. Unsized construction takes a special path for ZST unsizing because there may be no runtime allocation for value bytes. Deref reads metadata from the header and combines it with the value address. Drop reconstructs a `*mut T`, installs a deallocation guard, drops only the value, and relies on the `Pointee` metadata being trivially droppable.

## Dependencies

The file depends on `core::ptr::{self, NonNull, Pointee}`, `core::alloc`-style layout types from `crate::alloc`, `SizedTypeProperties`, `PhantomData`, formatting traits, and unstable features such as `Unsize`, `const_allocate`, and `const_make_global` when global OOM handling is enabled. It also implements `core::error::Error` forwarding for error pointees.

## Integration points

`ThinBox` is exposed from boxed allocation APIs as an unstable alternative to `Box` for DST-heavy use cases where pointer size matters. It integrates with normal `Deref`, `DerefMut`, `Debug`, `Display`, `Error`, `Send`, `Sync`, and `From<T>` conventions, so consumers can treat it much like an owning smart pointer while retaining thin-pointer storage.

## Risks

This file is unsafe-layout-heavy. Soundness depends on exact header/value layout arithmetic, correct alignment after `Layout::extend`, valid metadata for reconstructed fat pointers, and deallocating from the original allocation base. ZST paths are subtle because no ordinary allocation may exist. `DropGuard` must deallocate even if `drop_in_place` unwinds. Any change to `Pointee` metadata assumptions, header placement, or allocator behavior could cause UB.

## Test/build signals

The examples assert pointer-sized storage and construction of slices. Strong validation should include Miri tests for sized values, trait objects, slices, ZST and unsized-ZST cases, fallible allocation errors, panic during drop, and Send/Sync behavior. Build signals include the unstable `thin_box` feature gate and conditional compilation around global OOM handling.
