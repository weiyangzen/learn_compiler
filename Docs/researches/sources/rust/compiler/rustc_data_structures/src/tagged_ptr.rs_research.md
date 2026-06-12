# Research: sources/rust/compiler/rustc_data_structures/src/tagged_ptr.rs

## Purpose

`tagged_ptr.rs` implements compact tagged borrows by packing a small tag into unused pointer-alignment bits. It is intended for compiler data structures that need a reference plus a small enum-like discriminator without paying for two fields.

## Important APIs/Data Structures

The unsafe `Tag` trait defines `BITS`, `into_usize`, and `from_usize`. `bits_for<T>` reports usable tag bits from `Aligned` alignment, and `bits_for_tags` derives a bit width for numeric tag values. `TaggedRef<'a, Pointee, T>` stores a packed `NonNull<Pointee>` plus `PhantomData` and exposes `new`, `pointer`, `tag`, `set_tag`, and `pointer_raw`.

## Control Flow

`TaggedRef::new` converts a reference to `NonNull` and calls `pack`. `pack` triggers a const assertion that the tag fits in the pointee alignment, shifts the tag into the high bits, right-shifts the pointer address by `T::BITS`, and ORs the two values. `tag` shifts the packed address back down to recover the tag value. `pointer_raw` left-shifts the stored address to reconstruct the original pointer, and `Deref` delegates to `pointer`.

## Dependencies

The module depends on `crate::aligned::Aligned` and `align_of`, stable hashing traits from `crate::stable_hash`, `NonNull`, `NonZero`, and standard formatting/hash traits.

## Integration Points

`TaggedRef` behaves like `{ pointer: &'a P, tag: T }`: it implements `Copy`, `Clone`, `Deref`, `Debug`, `Eq`, `Hash`, `StableHash`, `Send`, and `Sync` with bounds matching that conceptual pair. It is exposed as a general utility under `rustc_data_structures`.

## Risks

The `Tag` trait is unsafe because callers must report the correct bit width and round-trip only valid tag values. The packing relies on pointer alignment and address manipulation through `NonNull::map_addr`; mistakes can produce invalid pointers. Equality and hashing use the packed representation, so the packing scheme is part of observable behavior.

## Test/Build Signals

The paired test module checks tag extraction, dereferencing, tag mutation, pointer identity, and stable hashing equivalence with a tuple. Compile-fail coverage is intended for insufficient alignment. Build success also exercises const assertions for tag bit compatibility.
