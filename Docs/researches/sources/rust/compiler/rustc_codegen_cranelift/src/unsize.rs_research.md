# Research: sources/rust/compiler/rustc_codegen_cranelift/src/unsize.rs

## Purpose
This file lowers Rust unsizing coercions and dynamically sized type size/alignment queries.

## Important APIs/Data Structures
`unsized_info` computes slice lengths, trait object vtables, or upcast vtable entries. `coerce_unsized_into` stores coerced values into a destination place. `size_and_align_of` computes runtime size/alignment for DST layouts. Internal `unsize_ptr` handles pointer and ADT wrapper coercions.

## Control Flow
Unsize paths first lockstep source and target tails. Array-to-slice returns a length. Trait object upcasts reuse or load adjusted vtable entries. Concrete-to-dyn obtains a vtable. ADT coercions recursively find and coerce the non-ZST field. Runtime size/alignment recurses through DST tails and emits vtable loads, slice length multiplication, or extern-type panic code.

## Dependencies
It depends on rustc's layout/type APIs, `validate_trivial_unsize`, vtable helpers, `Pointer`, `CValue`, `CPlace`, and `codegen_panic_nounwind`.

## Integration Points
Pointer casts, `CoerceUnsized`, field projection for unsized fields, and layout queries call into this file. It is tightly coupled with `value_and_place.rs` for metadata-carrying places.

## Risks
Trait upcasting relies on rustc vtable slot computation. Packed DST layout requires dynamic alignment capping. Extern type size queries intentionally emit a panic path. ADT unsizing assumes the coercion shape has one non-1-ZST field.

## Test/Build Signals
Tests should include array-to-slice, concrete-to-dyn, dyn upcasting, newtype unsizing, packed structs with DST tails, and extern type size/alignment errors.
