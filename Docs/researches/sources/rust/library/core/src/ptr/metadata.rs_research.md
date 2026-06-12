# Research: sources/rust/library/core/src/ptr/metadata.rs

## Purpose

This file defines the unstable raw-pointer metadata API for `core::ptr`. It models the metadata half of Rust pointers and references, exposes compiler-recognized traits and constructors for thin and wide pointers, and provides the `DynMetadata` wrapper used as trait-object metadata.

The file connects public library APIs to compiler lang items and intrinsics. It is the bridge between Rust's type-level notion of sized, slice, string, extern, and trait-object pointees and the raw representation operations needed to split and rebuild pointers.

## Important APIs and Data Structures

- `Pointee`: a compiler lang-item trait implemented automatically for every pointee type. Its associated type `Metadata` describes the metadata in pointers to `Self`.
- `Pointee::Metadata`: constrained to `fmt::Debug + Copy + Send + Sync + Ord + Hash + Unpin + Freeze`.
- `Thin`: unstable trait alias for pointees whose metadata is `()`. This covers statically sized types and extern types.
- `metadata<T>(ptr: *const T)`: returns `<T as Pointee>::Metadata` via the `ptr_metadata` intrinsic.
- `from_raw_parts<T>(data_pointer, metadata)`: builds a const raw pointer from a thin data pointer plus metadata via `aggregate_raw_ptr`.
- `from_raw_parts_mut<T>(data_pointer, metadata)`: mutable counterpart of `from_raw_parts`.
- `DynMetadata<Dyn>`: lang-item metadata structure for `dyn Trait` pointers. It stores a non-null vtable pointer and a phantom marker.
- Opaque `VTable`: unsafe extern opaque type used only for vtable pointer access.
- `DynMetadata` methods:
  - `vtable_ptr`: transmutes `DynMetadata` into `*const VTable` because compiler layout for metadata fields is special.
  - `size_of`, `align_of`: query vtable layout data through intrinsics.
  - `layout`: combines size and alignment into `crate::alloc::Layout`.
- Manual trait impls for `DynMetadata`: `Send`, `Sync`, `Debug`, `Unpin`, `Copy`, `Clone`, `TrivialClone`, `Eq`, `PartialEq`, `Ord`, `PartialOrd`, and `Hash`.

## Control Flow

The functions in this file are intentionally minimal:

- `metadata` directly calls `ptr_metadata(ptr)`.
- `from_raw_parts` and `from_raw_parts_mut` directly call `aggregate_raw_ptr(data_pointer, metadata)`.
- `DynMetadata::vtable_ptr` avoids field projection and transmutes the whole value to a vtable pointer. This is a compiler layout workaround: the same logical type can have a primitive layout when used as a wide-pointer metadata field.
- `DynMetadata::size_of` and `align_of` call vtable intrinsics using the transmuted vtable pointer.
- `DynMetadata::layout` trusts compiler-emitted vtable size/alignment and uses `Layout::from_size_align_unchecked`.
- Equality, ordering, and hashing for `DynMetadata` reduce to the vtable pointer through `crate::ptr::eq`, raw pointer ordering, or `crate::ptr::hash`.

## Dependencies

- `crate::intrinsics::{aggregate_raw_ptr, ptr_metadata}` provide the core split/build pointer operations.
- `crate::intrinsics::vtable_size` and `vtable_align` are used through fully qualified calls in `DynMetadata`.
- `crate::ptr::NonNull` stores the vtable pointer non-null invariant.
- `crate::fmt`, `crate::hash::{Hash, Hasher}`, and marker traits such as `Freeze` and `PointeeSized` define bounds and impls.
- `crate::clone::TrivialClone` marks `DynMetadata` as trivially cloneable.
- `crate::alloc::Layout` is the result type for `DynMetadata::layout`.
- `crate::mem::transmute` is used for the compiler-dependent `DynMetadata` representation conversion.

## Integration Points

- `ptr/mod.rs` declares `mod metadata` and re-exports `DynMetadata`, `Pointee`, `Thin`, `from_raw_parts`, `from_raw_parts_mut`, and `metadata` under the unstable `ptr_metadata` feature.
- `const_ptr.rs` uses these APIs for `to_raw_parts`, `with_metadata_of`, raw slice length metadata, and byte arithmetic over wide pointers.
- Slice pointer constructors in `ptr/mod.rs` use `from_raw_parts` and `from_raw_parts_mut` with `usize` length metadata.
- `DynMetadata` is a compiler lang item, so rustc layout and trait-object lowering must agree with this type's shape and behavior.
- The metadata trait's associated type bounds are explicitly noted as needing synchronization with compiler/static assertions elsewhere.

## Risks

- This file depends on compiler magic. `Pointee`, `Metadata`, and `DynMetadata` are lang items, and `vtable_ptr` relies on a hard-coded layout assumption.
- The pointer metadata API is unstable. Changes can affect generic DST handling, raw slice construction, and trait-object code.
- `from_raw_parts` is safe to call but can create pointers that are not safe to dereference. Trait-object metadata must come from a compatible erased type.
- `DynMetadata` equality, ordering, and hashing operate on vtable pointers. The docs warn that vtable pointer comparison is unreliable as a type/trait identity test because vtables can be duplicated or deduplicated.
- `layout` uses unchecked layout construction and relies on compiler-emitted vtables being valid for real Rust types.
- Trait bounds on `Pointee::Metadata` are semantically important for generic code and must stay consistent with compiler expectations.

## Test and Build Signals

- Build success depends on lang-item recognition for `pointee_trait`, `metadata_type`, and `dyn_metadata`.
- Intrinsic availability and const-call support for `ptr_metadata` and `aggregate_raw_ptr` are key compile signals.
- Rustdoc examples exercise `metadata("foo")`, `Thin`, and pointer reconstruction under `#![feature(ptr_metadata)]`.
- Trait impl coherence is important: manual impls avoid requiring `Dyn: Trait` bounds and should be validated by type-checking generic uses.
- Any change to `DynMetadata` representation would need compiler/codegen validation because the implementation deliberately avoids field projection due to special layout behavior.
