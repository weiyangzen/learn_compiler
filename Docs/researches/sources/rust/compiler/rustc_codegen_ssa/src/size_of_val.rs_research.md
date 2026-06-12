# Research: sources/rust/compiler/rustc_codegen_ssa/src/size_of_val.rs

## Purpose
This file computes runtime size and alignment for dynamically sized values during codegen. It supports sized types, trait objects, slices, strings, extern types, and structs/tuples with unsized tail fields.

## Important APIs/data structures
The exported API is `size_and_align_of_dst`. It returns backend values for size and alignment. It relies on type layouts, vtable common entries, `WrappingRange` metadata, `Align`, lang item panic construction, and backend arithmetic/comparison operations.

## Control flow
Sized layouts immediately return constant size and alignment. Dynamic trait objects load size and alignment from the vtable and attach range metadata. Slices and strings multiply metadata length by element size and use element alignment. Foreign extern types build and call the nounwind panic lang item, then return dummy layout values. ADTs and tuples recurse into the last field, cap dynamic alignment for packed structs, compute max alignment, add the unsized size to the static tail offset, and round up to final alignment.

## Dependencies
Dependencies include `rustc_abi`, HIR lang items, MIR/type layout queries, vtable access through `meth::VirtualIndex`, backend `BuilderMethods`, `common::build_langcall`, panic support, and integer comparison predicates.

## Integration points
`place.rs` uses this logic when projecting dynamically sized fields. Other codegen paths use it for `size_of_val`/`align_of_val`-style runtime layout. Backend builders provide constants, calls, arithmetic, metadata, and range annotations.

## Risks
DST layout math assumes the unsized field is last and that unsized size is aligned to its own alignment. Packed structs require runtime min alignment. Extern type size requests must panic rather than compute bogus values. Incorrect range metadata for vtable size/alignment can mislead optimizers.

## Test/build signals
Signals include tests for `size_of_val` and `align_of_val` on slices, strings, trait objects, packed DST structs, extern types, vtable layout, and backend IR metadata for range constraints.
