# Research: sources/rust/compiler/rustc_codegen_cranelift/src/vtable.rs

## Purpose
This file generates and reads vtable-related data for trait objects.

## Important APIs/Data Structures
`vtable_memflags` returns trusted readonly memory flags. `drop_fn_of_obj`, `size_of_obj`, and `align_of_obj` load common vtable entries. `get_ptr_and_method_ref` extracts the data pointer and method function pointer for dynamic dispatch. `get_vtable` declares a vtable data object in the current function.

## Control Flow
Common entry loads compute offsets from `ty::COMMON_VTABLE_ENTRIES_*` and pointer size. Dynamic dispatch unwraps DispatchFromDyn-like wrappers until it reaches a pointer, extracts pointer and vtable from scalar pair or by-ref metadata, then loads the selected method slot. Vtable creation delegates to constant data generation.

## Dependencies
It depends on `constant::data_id_for_vtable`, `Pointer`, `CValue`, rustc vtable entry constants, and Cranelift module data declarations.

## Integration Points
Trait object calls, unsizing to dyn, DST size/alignment, and drop glue use this module. It also annotates vtable symbol values in CLIF comments.

## Risks
Vtable slot indexes and pointer-size scaling must match rustc's vtable layout. Dispatch wrapper peeling assumes exactly one non-1-ZST field until a pointer is reached. Incorrect metadata handling causes dynamic dispatch or DST layout bugs.

## Test/Build Signals
Trait object calls, dyn upcasting, drop glue through trait objects, size/align queries on dyn values, and object file data symbol tests exercise this file.
